# Install on Raspberry Pi (one command)

This page describes a direct on-device installation for a **Raspberry Pi Zero / Zero W running 32-bit Raspberry Pi OS on ARMv6**. It builds Trufflerr on the Pi, installs the application, installs the systemd unit, enables it at boot, and starts the service.

The installer pins Go **1.27.5** and verifies the official ARMv6 archive SHA-256 before extracting it. The module requires Go 1.27.4 or newer. The installer replaces any existing `/usr/local/go` tree. See [Go downloads](https://go.dev/dl/) and [Go release history](https://go.dev/doc/devel/release).

## Before installing

1. Use 32-bit Raspberry Pi OS on an ARMv6 board. Run `uname -m`; the result must be `armv6l` for the one-command installer below.
2. Connect the LCD HAT and enable SPI. Run `sudo raspi-config`, open **Interface Options → SPI**, enable it, then reboot if SPI was just enabled.
3. Check internet access and install `curl` before using the remote command. The service installer requires the Raspberry Pi OS `pwm-gpio` overlay and kernel support for `CONFIG_PWM_GPIO`.
4. Decide whether to install [PiSugar](PiSugar). The default includes a separate battery manager with its own network services. Without a board, use the local command below with the opt-out variable. Review [GPS defaults](GPS-and-Geotagging) before recording.

The included systemd unit starts Trufflerr with `-lcd=1`, so this installation expects the supported LCD HAT to be connected and SPI to be enabled. Trufflerr starts in an idle state; it does not begin packet recording automatically. Keep at least 1 GB of free storage for the Go toolchain, module cache, temporary source checkout, and build output. On a Pi Zero, close memory-heavy programs before starting the build; the installer limits the Go build to one worker.

## Install from an extracted project

From the directory containing `go.mod` and `deploy/`, run `sudo sh deploy/install-on-device.sh`. To skip Power Manager instead, run `sudo env TRUFFLERR_INSTALL_PISUGAR=0 sh deploy/install-on-device.sh`. The plugin files are still copied.

## One-command installation

Run this from outside any checkout to install the published main branch. For unpublished local changes, use the extracted project above.

```sh
bash -o pipefail -c 'curl -fsSL https://raw.githubusercontent.com/3b1rd/trufflerr/main/deploy/install-on-device.sh | sudo sh'
```

The script is part of the Trufflerr repository at [`deploy/install-on-device.sh`](https://github.com/3b1rd/trufflerr/blob/main/deploy/install-on-device.sh). Review it before running a privileged installer. The command above assumes the repository is publicly readable and its default branch is `main`.

If the repository is private, or you prefer to review and clone the source first, use your existing SSH-authenticated checkout instead:

```sh
git clone git@github.com:3b1rd/trufflerr.git
cd trufflerr
sudo sh deploy/install-on-device.sh
```

When run from a Trufflerr checkout, the script builds that local checkout and does not try to clone the repository a second time.

## What the installer does

- Installs `ca-certificates`, `curl`, `git`, `iproute2`, `iw` and `python3` through APT.
- Downloads the official `go1.27.5.linux-armv6l.tar.gz` archive from `go.dev`.
- Verifies the archive against the published SHA-256 checksum before installing Go under `/usr/local/go`.
- Adds `/usr/local/go/bin` to the login-shell PATH through `/etc/profile.d/go.sh`.
- Uses the current checkout when available. Otherwise it clones the selected Trufflerr branch (default: `main`) into a temporary directory.
- Builds a pure-Go ARMv6 Linux binary with `CGO_ENABLED=0` and a single build worker to reduce memory pressure on small boards.
- Runs optional [PiSugar setup](PiSugar) and checks the GPIO24 backlight overlay. The latter is required by the service installer. It adds `dtoverlay=pwm-gpio,gpio=24` to the boot configuration if missing.
- Seeds missing [plugin directories](Plugins) without replacing existing ones.
- Installs the binary to `/opt/trufflerr/trufflerr`.
- Creates `/var/lib/trufflerr` for configuration, capture files, indexes, and the SQLite database.
- Installs `trufflerr.service`, enables it at boot, and restarts it.
- Removes its temporary source checkout after installation.

For a branch or tag, first check out that revision and run its local installer. When cloning outside a checkout, the script accepts `TRUFFLERR_REPO_URL` and `TRUFFLERR_REF` for its temporary source clone. These variables do not update a local checkout.

## Check the service

```sh
sudo systemctl status trufflerr.service
```

Follow the live logs:

```sh
sudo journalctl -u trufflerr.service -f
```

Restart the application:

```sh
sudo systemctl restart trufflerr.service
```

The systemd service runs as root because Wi-Fi monitor-mode setup, raw packet sockets, and LCD GPIO/SPI access require elevated privileges on the supported configuration.

## Data and configuration locations

The service uses `/var/lib/trufflerr` as its working directory:

```text
/var/lib/trufflerr/
├── plugins/               # Plugin folders and private .env files
├── pcapng/                 # Captures and optional .pcapng.gps.jsonl tracks
├── pcapng/exports/         # Exported capture files
├── by-vendor/              # Flat per-vendor .conf indexes
├── trufflerr.db            # SQLite device metadata
└── trufflerr.json          # Saved interface and appearance settings
```

The executable is installed at `/opt/trufflerr/trufflerr`. The systemd unit is installed at `/etc/systemd/system/trufflerr.service`.

## Upgrade

Follow the [upgrade checklist](Upgrade-Guide). Save the current capture, back up data and update your source tree first. The installer preserves existing plugin directories, including their code and secrets. After restart, verify the interface and re-enable WebUI if needed.

## Optional GPS receiver

GPS is optional and is not required for packet capture. To record location metadata, connect a compatible USB GPS receiver that exposes an NMEA stream through a Linux serial device. The VK-172 (u-blox 7) is a supported reference receiver. After connecting it, use the LCD **GPS** menu to check receiver status and configure GPS/geotagging. Position data depends on satellite reception; a usable fix may not be available indoors. See [GPS and Geotagging](GPS-and-Geotagging).

## Use the WebUI

After installation, enable the browser interface from **Management → WebUI** on the LCD. For address, PIN login and security notes, see [WebUI](WebUI).

## Uninstall the service

From a Trufflerr source checkout:

```sh
sudo sh ./deploy/uninstall-service.sh
```

The PiSugar service and the boot overlay remain configured. The uninstall script removes and disables the systemd unit but deliberately keeps `/opt/trufflerr` and `/var/lib/trufflerr` so the binary and captured data are not deleted. Remove those directories manually only when you are certain you no longer need them.

## Troubleshooting

### `uname -m` is not `armv6l`

The one-command installer is intentionally limited to the ARMv6 Raspberry Pi OS target. Use [Build for Raspberry Pi ARMv6](Build-for-Raspberry-Pi-ARMv6) to build the binary on another Linux computer and transfer it to the device. If the device is ARMv7 or ARM64, use a matching Go target rather than the ARMv6 installer.

### The service fails to start

Check the journal:

```sh
sudo journalctl -u trufflerr.service -b --no-pager
```

Confirm that the LCD HAT is connected and SPI is enabled. Also check the selected network adapter and its Linux driver. Wi-Fi monitor mode depends on adapter and driver support; Ethernet visibility depends on the selected interface and network topology.

### No other hosts' Ethernet unicast traffic appears

Promiscuous mode does not bypass a switch's forwarding decisions. Use a configured SPAN/mirror port or an authorized network TAP when other hosts' unicast frames must be visible.
