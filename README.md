# Pwnagotchi — Install & Usage Guide

Full setup for a **Raspberry Pi Zero 2 W** running the jayofelony
`pwnagotchi-64bit` image, accessed from **macOS** over a single USB cable:
flash → connect (SSH + Web UI) → configure → use.

Pwnagotchi is an A2C-driven Wi-Fi tool that passively (and, if enabled,
actively) captures WPA handshakes into `/home/pi/handshakes` for later cracking.

> ⚠️ **Authorized use only.** This config has `deauth = true` — it actively
> deauthenticates clients to force handshakes. Only run it on networks you own
> or are explicitly permitted to test.

## Requirements

| Component | This build |
|---|---|
| Board | [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) |
| Display | [Waveshare 2.13″ e-Paper HAT](https://www.waveshare.com/2.13inch-e-Paper-HAT.htm) |
| SD card | 32 GB microSD (Class 10 / A1) |
| Case | [3D-printed pwnagotchi case](https://www.printables.com/model/210056-pwnagotchi-case) |
| Image | `pwnagotchi-64bit-2.9.5.5` ([jayofelony](https://github.com/jayofelony/pwnagotchi/releases)) |
| Radio | Onboard Wi-Fi (monitor mode) |
| Host | macOS (connects over USB) |

<!-- Build photo: drop build.jpg in this folder and uncomment -->
<!-- ![Completed build](build.jpg) -->
_📷 Completed build photo: add `build.jpg` to this folder._

## 1. Flash

1. Download the latest `pwnagotchi-64bit-*.img.xz` from
   [jayofelony releases](https://github.com/jayofelony/pwnagotchi/releases).
2. Flash it to the SD card with
   [Raspberry Pi Imager](https://www.raspberrypi.com/software/) — pick *Use
   custom* and select the `.img.xz`. **No OS customization needed**; the image
   ships the `pi` / `raspberry` account.
3. *(Optional)* Copy your [`config.toml`](config.toml) onto the **boot**
   partition before first boot — the image moves it to `/etc/pwnagotchi/` and
   deletes it from boot.
4. Insert into the Pi and power on. **First boot** expands the filesystem and
   reboots once — allow a few minutes until the e-ink face appears.

## 2. Connect (the USB gotcha)

Most guides say SSH to `10.0.0.2` with the Mac on `10.0.0.1`. **That fails on
this image** — the Bookworm base uses the
[`rpi-usb-gadget`](https://github.com/raspberrypi/rpi-usb-gadget) scheme: the Pi
runs a **DHCP server** and sits at a fixed **`10.12.194.1`**.

> The official [wiki](https://github.com/jayofelony/pwnagotchi/wiki/Step-2-Connecting)
> does show `pi@10.12.194.1` — but only inside the *Linux* section, so nobody
> reading the *MacOS* section ever sees it.

1. Plug the Pi's **data** micro-USB port (`USB`, not `PWR IN`) **straight into
   the Mac** — no hub/dock.
2. Set the Mac's gadget interface to **DHCP** (one time):
   ```bash
   networksetup -setdhcp "Raspberry Pi USB Gadget"
   ```
3. Access:

| Service | Address | User | Password |
|---|---|---|---|
| SSH | `10.12.194.1` : 22 | `pi` | `raspberry` |
| Web UI | `http://10.12.194.1:8080` | `admin` | your `[ui.web]` password |

```bash
ssh pi@10.12.194.1
```

`10.12.194.1` is stable across reboots. Lost it? It's always the gadget gateway:
`ipconfig getoption en9 router`.

## 3. Configuration

Live config: `/etc/pwnagotchi/config.toml`. A sanitized starter is here:
[`config.toml`](config.toml) — set your own `[ui.web]` password and `whitelist`
SSIDs first.

```bash
sudo nano /etc/pwnagotchi/config.toml
pwnkill        # restart pwnagotchi to apply
```

- Full option list: [`defaults.toml`](https://github.com/jayofelony/pwnagotchi/blob/master/pwnagotchi/defaults.toml)
- Per-field reference: [pwnstore config reference](https://pwnstore.org/pwnconfig.html)
- Everything else: [jayofelony wiki](https://github.com/jayofelony/pwnagotchi/wiki)

### Plugins enabled in this config

| Plugin | What it does |
|---|---|
| `auto_backup` | Periodically backs up config/data to `backup_location`. |
| `auto-update` | Auto-updates pwnagotchi (needs internet — see note below). |
| `fix_services` | Restarts bettercap/pwngrid if they get stuck. |
| `grid` | Reports handshakes/stats to [opwngrid.xyz](https://opwngrid.xyz). |
| `logtail` | View the live log from the Web UI. |
| `memtemp` | Shows RAM usage + CPU temp on the display. |
| `session-stats` | Records per-session stats (viewable in the Web UI). |
| `webcfg` | Edit `config.toml` from the Web UI. |
| `pwnstore_ui` | [PwnStore](https://pwnstore.org) plugin browser in the Web UI. |

Extra plugin repos are pulled from `custom_plugin_repos` in the config. Browse
more: [pwnagotchi plugins wiki](https://github.com/jayofelony/pwnagotchi/wiki).

> `auto-update` can't reach the internet over a USB-only link, so it just errors
> in the logs. Disable it (`enabled = false`) unless the Pi has real internet.

## 4. Usage

- **Modes** — pwnagotchi boots in **AUTO** (hunts handshakes on its own). Toggle
  **MANUAL** to stop and review. Set `[ai] enabled` for AI mode.
- **Handshakes** land in `/home/pi/handshakes/` (`.pcapng` files as of 2.9.5.5 —
  bettercap now exports pcapng). Pull them to the Mac:
  ```bash
  scp 'pi@10.12.194.1:/home/pi/handshakes/*' ./handshakes/
  ```
- **Web UI** shows the live face, uptime, channel, handshake count, plus the
  plugin pages above.
- **Handy commands** (over SSH):

| Command | Purpose |
|---|---|
| `pwnlog` | Tail the pwnagotchi log |
| `pwnkill` | Restart the pwnagotchi process |
| `sudo systemctl status pwnagotchi` | Service status |
| `sudo pwnagotchi --version` | Version check |
| `sudo pwnagotchi --wizard` | Interactive config builder |

## 5. Post-setup (optional)

```bash
# Change the default password (recommended), then update your SSH client
passwd

# Silence the stale "no valid user" pre-login SSH banner
sudo sed -i 's|^Banner|#Banner|' $(sudo grep -rIl -i '^Banner' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/ 2>/dev/null) 2>/dev/null; sudo rm -f /run/sshwarn; sudo systemctl reload ssh
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| Timeout right after plugging in | Normal during boot. Wait for the face + ~60 s (first boot reboots once — the gadget briefly vanishes). |
| No *"Raspberry Pi USB Gadget"* interface | Cable is in `PWR IN`, is power-only, or goes through a hub. Use a **data** cable in `USB`, direct to the Mac. |
| Gadget "active" but `10.0.0.2` never answers | This image doesn't use `10.0.0.2`. Set the Mac to **DHCP**, connect to `10.12.194.1`. |
| Pre-login banner: *"…valid user has been set up"* | Cosmetic/stale — the `pi` user exists; just log in. |
| `Host key verification failed` after a reflash | New keys: `ssh-keygen -R 10.12.194.1`, reconnect. |

## References

- [jayofelony/pwnagotchi](https://github.com/jayofelony/pwnagotchi) — image source · [releases](https://github.com/jayofelony/pwnagotchi/releases) · [wiki](https://github.com/jayofelony/pwnagotchi/wiki)
- [rpi-usb-gadget](https://github.com/raspberrypi/rpi-usb-gadget) — USB gadget mechanism
- [pwnstore.org](https://pwnstore.org/pwnconfig.html) — config reference & plugin store
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/) — flashing tool
- [pwnagotchi.org](https://pwnagotchi.org/) · [opwngrid.xyz](https://opwngrid.xyz)
