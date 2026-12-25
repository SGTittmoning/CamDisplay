# CamDisplay Ansible

Install and maintenance playbooks for Setup A (systemd + KMS/DRM) from the [top-level README](../README.md). Fresh Raspberry Pi OS Lite (64-bit), Pi 4 or newer.

## Setup

```bash
cp inventory.yml.dist inventory.yml
```

Edit `inventory.yml` (gitignored — holds real hostnames/credentials) with your host(s):

```yaml
camdisplay:
  vars:
    ansible_python_interpreter: /usr/bin/python3
  hosts:
    camdisplay1.example.lan:
      ansible_host: 192.0.2.10
      ansible_user: pi
      stream_url: "rtsp://user:pass@camera-host:554/stream"
      # optional: sets the Pi's hostname, useful if your DHCP server creates
      # a DNS record from it (e.g. "camdisplay1.your-domain.lan")
      # camdisplay_hostname: camdisplay1
      # optional: extra ffplay options, e.g. for an RTSP source
      # camdisplay_stream_opts: "-rtsp_transport tcp"
```

`ansible_user` needs passwordless `sudo` on the target. It's only used for the Ansible connection/deployment — `camdisplay.service` itself runs as a separate, unprivileged system user (`camdisplay_service_user`, default `camdisplay`; override via `-e` or an inventory var), created automatically with no login shell and no sudo. Keeping these separate matters: `ansible_user` typically has broad sudo access, and `ffplay` is the one component here that continuously parses network-supplied video — it shouldn't run as an account that could escalate to root if it were ever compromised.

`stream_url` and `camdisplay_stream_opts` must not contain `"` or `\`: `stream.env` is read by systemd, where they would change the value, so `install.yml` stops with an error instead of deploying a corrupted URL.

`camdisplay_stream_opts` (optional) is written to `stream.env` as `STREAM_OPTS` and appended to the `ffplay` command line. It is not set by default because `ffplay` aborts on options the input doesn't know — `-rtsp_transport tcp` breaks an RTMP URL (`Option rtsp_transport not found`). See the [top-level README](../README.md#files) for the flags the wrapper uses and why.

`camdisplay_hostname` (optional) sets the OS hostname via the `hostname` module and reboots if it changed. It does **not** configure DHCP reservations or DNS itself — that's your router/DHCP server's job, keyed by MAC address — but many setups create a DNS record from the hostname a device reports over DHCP, so this is what makes e.g. `camdisplay1.your-domain.lan` resolve. Chicken-and-egg note: on a completely fresh install, that DNS name won't resolve yet (the Pi hasn't reported its new hostname over DHCP), so use the reserved IP directly for `ansible_host` on the very first run; once the hostname is set and the Pi has rebooted, the DNS name should work for subsequent runs (e.g. `maintain.yml`).

## Install

```bash
ansible-playbook -i inventory.yml install.yml --limit <host>
```

Installs `ffmpeg` + `libegl1`/`libegl-mesa0`, creates the unprivileged service user, deploys the `ffplay` start wrapper (`/usr/local/bin/camdisplay-run`, which also masks credentials in `ffplay`'s error output), `camdisplay.service` and the reboot-guard units, and copies the maintenance scripts to `/root/bin/`. The service is restarted whenever its unit file, the wrapper or `stream.env` changed.

The reboot guard is camera-aware: while the camera is unreachable it first retries every 2 minutes without rebooting, and reboots anyway after 3 failed attempts in a row (a reboot rebuilds DHCP/network on the Pi); with the camera reachable it reboots right away. At most 5 reboots in total, after that only slow retries. Details in the [top-level README](../README.md#files).

### Hardware watchdog

On by default (`tasks/watchdog.yml`): `RuntimeWatchdogSec=10` via a systemd drop-in, applied with `daemon-reexec` (no reboot). `camdisplay_watchdog_sec` accepts 2–15 seconds (the Pi's watchdog maxes out at about 15 s); nothing is set if `/dev/watchdog` is missing; disable with `-e camdisplay_enable_watchdog=false`. A warning is printed if `systemctl show` reports a different effective value. See the [top-level README](../README.md#hardware-watchdog).

### OS hardening (optional)

```bash
ansible-playbook -i inventory.yml install.yml --limit <host> -e camdisplay_enable_hardening=true
```

Applies `tasks/hardening.yml`: a default-deny-inbound `nftables` firewall (SSH stays open), avahi and Bluetooth off, SSH hardening including key-only login. Details, and how it avoids locking you out, are in the [top-level README](../README.md#os-hardening-optional). The password-login part refuses to run unless the Ansible user has an `authorized_keys` entry (override the path with `camdisplay_ssh_authorized_keys_path`); keep password login with `-e camdisplay_ssh_disable_password_auth=false`.

### Read-only root filesystem

Once you've confirmed the display works, harden it against unclean power-offs:

```bash
ansible-playbook -i inventory.yml install.yml --limit <host> -e camdisplay_enable_overlay=true
```

Enables `bootro` (read-only boot partition) and the root overlay together, in the order `raspi-config` requires (`bootro` first — it refuses to touch `/etc/fstab` once the overlay is already live). Triggers one reboot.

If you lifted the read-only state with `camdisplay-writable.sh rw` and want it back via Ansible, re-running with `-e camdisplay_enable_overlay=true` works: the overlay is (re-)enabled whenever it is not active in the current boot, not only when the `overlayroot` package is missing.

If a host already has the overlay active and you need to add `bootro` afterwards, `raspi-config` can no longer do it in one step — run `camdisplay-writable.sh rw` (reboot), then `camdisplay-writable.sh ro` (reboot) on the host directly instead (see `tasks/overlay.yml` for why).

## Maintain

```bash
ansible-playbook -i inventory.yml maintain.yml --limit <host>
```

Applies OS updates. Safe with a read-only root filesystem active — drives the same overlay/bootro-aware sequence as `camdisplay-update.sh` (temporarily lift read-only, `apt full-upgrade`, restore, reboot) rather than a plain `apt upgrade`, which would silently do nothing useful under an active overlay. If a step fails, the script re-arms the read-only protection (boot partition immediately, overlay from the next boot) and ends the update cycle, so the play fails with a loud message. The overlay only takes effect after a reboot, which the play does not trigger on failure: until someone reboots the host, its root filesystem stays writable. Reboot it, then re-run `maintain.yml` to start over.

At the end the play checks the result and fails if the root filesystem is not really an overlay (mount type, not just the kernel command line), if a previously read-only boot partition is writable, or if `apt-get update` could not read all package sources (the readable ones are still applied; `camdisplay-update.sh apply` then exits with 3).

## Verifying the display headlessly (screenshot)

Since there's no X server, ordinary screenshot tools don't work — but `ffmpeg`'s `kmsgrab` input reads the composited framebuffer directly from the kernel, so you can grab exactly what's on screen over SSH. `install.yml` deploys [`camdisplay-screenshot.sh`](files/camdisplay-screenshot.sh) to `/root/bin/` for this:

```bash
sudo /root/bin/camdisplay-screenshot.sh              # writes to /tmp/camdisplay-screenshot-<timestamp>.png, prints the path
sudo /root/bin/camdisplay-screenshot.sh /tmp/out.png  # or pick the path yourself
```

Useful for an automated sanity check: grab a frame this way and diff/compare it against a frame pulled directly from the camera at roughly the same time, without needing a physical monitor or human eyes on the device.

The script auto-detects both things that are easy to get wrong doing this by hand:

- **Which `/dev/dri/cardN`** — scans `/sys/class/drm/card*-*/status` for a `connected` connector rather than assuming `card0`. Works the same regardless of which of the Pi 4's two HDMI ports the monitor is actually plugged into (both are exposed as connectors on the same card).
- **The pixel format for `hwdownload`** — must match the framebuffer's *real* format, not just any RGBA-ish guess; a mismatch fails immediately and clearly (`Invalid output format ... for hwframe download`), so this is auto-probed via `ffmpeg -v verbose ... | grep 'Format is'` rather than hardcoded (it was `bgra` on the test hardware, but that isn't guaranteed elsewhere). A second `format=rgba` conversion follows, since the PNG encoder doesn't accept `bgra` directly.

Note that `camdisplay.service` itself picks its output connector the same way, but only *at startup* — moving the monitor cable to the other HDMI port while it's already running doesn't retarget the running `ffplay`; `systemctl restart camdisplay.service` (or a reboot) is needed to pick up the change.

## Verifying the result

On the device, after `install.yml`: `sudo tools/verify-install.sh` (add `--expect-hardening` / `--expect-overlay` if you enabled those). It is read-only and reports `PASS`/`FAIL`/`WARN` per check; see the [top-level README](../README.md#verifying-an-installation). To check the camera itself from a machine that can reach it, use `tools/check-camera.sh`.

## Layout

| Path | Purpose |
|---|---|
| `install.yml` / `maintain.yml` | Entry-point playbooks |
| `group_vars/all.yml` | Defaults of all `camdisplay_*` options. Deliberately not `vars:` in the play: play variables would override inventory values |
| `tasks/base.yml` | Locale, time zone, hostname, service user, packages, saved Wi-Fi profiles removed |
| `tasks/maintenance_scripts.yml` | Deploys the `/root/bin/` scripts |
| `tasks/watchdog.yml` | Hardware watchdog via systemd (on by default) |
| `tasks/hardening.yml` | Optional OS hardening: firewall, avahi/Bluetooth off, SSH (see above) |
| `tasks/overlay.yml` | Read-only root FS + boot partition (see above) |
| `tasks/kiosk_service.yml` | Start wrapper, `stream.env`, systemd units, service (re)start |
| `templates/` | Jinja2 templates for the systemd units and `stream.env` |
| `files/` | Static files copied as-is: the maintenance scripts (`/root/bin/`) and the start wrapper `camdisplay-run.sh` (`/usr/local/bin/`) |

## Notes

- `stream_url` holds camera credentials — keep `inventory.yml` out of version control (already gitignored). Ideally use a read-only viewer account on the camera; see [Credentials](../README.md#credentials) for what can and cannot be hidden.
- The maintenance scripts (`camdisplay-update.sh`, `camdisplay-writable.sh`) implement the overlay/bootro reboot dance described above; `tasks/overlay.yml` covers the same mechanism during install.
- Task ordering in `install.yml` matters: anything that can trigger a reboot runs *before* `kiosk_service.yml` starts the service, so it never starts into a stale environment and runs into the reboot-guard's failure counter needlessly.
