# Upgrading from 0.0.1.0 to 0.0.1.3

This guide compares the older wiki with the 0.0.1.3 source tree including the PiSugar installer. Check for `deploy/install-pisugar.sh` in your copy. The binary version alone cannot identify installer changes.

## Before replacing the service

1. Save any open capture. A paused capture is still open. Record the current interface and check free space for backups.
2. Stop the service before copying the working directory so the database, tracks and indexes are consistent. The following example makes a private local backup in your home directory. Allow space for all recordings or use a private external volume.

```sh
sudo systemctl stop trufflerr.service
backup=$(mktemp -d "$HOME/trufflerr-backup.XXXXXX")
sudo cp -a /var/lib/trufflerr "$backup/data"
sudo cp -a /opt/trufflerr/trufflerr "$backup/binary"
sudo cp -a /etc/systemd/system/trufflerr.service "$backup/"
printf 'Backup in %s\n' "$backup"
```

3. Use a fresh project directory or update a clean Git checkout with `git pull --ff-only`. An installer launched from a checkout builds the local files. A ZIP extraction has no Git history.
4. Choose the [on-device](Installation) or [cross-build](Build-for-Raspberry-Pi-ARMv6) route. The on-device script replaces `/usr/local/go`. Both routes install the systemd unit and run the GPIO24 backlight check. Without a PiSugar board, use `sudo env TRUFFLERR_INSTALL_PISUGAR=0 sh deploy/install-on-device.sh` from the project root.

## What survives

| Component | Upgrade behaviour |
|---|---|
| Application | Binary and unit are replaced. Keep local systemd overrides in a drop-in. |
| Working directory | Captures, exports, SQLite history, vendor indexes and settings stay under `/var/lib/trufflerr`. |
| Plugins | New folders are copied once. Existing folders, including old scripts and credentials, are left intact. Compare local files before merging upstream changes. |
| PiSugar | The helper runs even if the plugin folder already exists. Skipping setup leaves a previously installed service in place. |
| Live state | Recording starts idle. Live counters clear. Re-enable WebUI on the LCD and use the new PIN. |

## Verify the update

```sh
/opt/trufflerr/trufflerr -version
sudo systemctl is-active trufflerr.service
sudo journalctl -u trufflerr.service -b -n 40 --no-pager
sudo ls /var/lib/trufflerr/plugins
```

Check **Clock**, open **Management → Plugins → Uptime** and run **Read uptime**. Open an existing report under **Files**. If fitted, check [PiSugar](PiSugar) and [GPS](GPS-and-Geotagging). An empty [Security](Security) view is expected on Ethernet.

If setup stops before the old service is replaced, start it again with `sudo systemctl start trufflerr.service`. If a replacement has already happened, inspect [Diagnostics](Diagnostics-and-Failure-Handling) before restoring anything. Keep new recordings separate from the backup.
