# PiSugar battery readings

Open **Management → Plugins → PiSugar → Battery level → Run plugin** or use **Plugins** in WebUI. Run the action again to refresh the percentage and board model.

## What the installer changes

The shared service installer checks for `plugins/pisugar` in the source tree. Unless disabled, it invokes `deploy/install-pisugar.sh` before stopping Trufflerr.

- An active `pisugar-server.service` is left alone. An existing stopped unit is enabled and started.
- On a fresh supported Debian ARM installation (`armhf`, `arm64` or `armel`), the helper downloads `pisugar-server` 2.4.1-1 from the PiSugar release server, installs dependencies and enables I²C through `raspi-config` when available. It installs the server only. Power-off hooks and firmware tools are outside this setup.
- A failure prints a warning and Trufflerr setup continues. Existing server packages are not automatically upgraded.

To skip setup on a Pi without this board, run one of these commands from the source root, depending on how you built the project.

```sh
# On-device build
sudo env TRUFFLERR_INSTALL_PISUGAR=0 sh deploy/install-on-device.sh
# Or with build/trufflerr already present
sudo env TRUFFLERR_INSTALL_PISUGAR=0 sh deploy/install-service.sh
```

Skipping leaves the plugin installed. Removing the Trufflerr unit also leaves Power Manager in place.

## Board and access settings

The unattended package default is PiSugar 3. For a different board or to configure web authentication, run `sudo dpkg-reconfigure pisugar-server` and follow the package prompts. If the install log says authentication setup was skipped, review access before connecting to a shared network. The manager's web interface on port **8421** is separate from Trufflerr on **8080**. The Trufflerr PIN does not protect it.

The plugin tries `/tmp/pisugar-server.sock` first and then `127.0.0.1:8423`. It requests only `get battery` and `get model`. It does not access I²C directly.

Both PiSugar 2 LED variants display as **PiSugar 2** and 2 Pro displays as **2+**. When the manager reports the shared PiSugar 3 model, the plugin shows **3 / 3+**. If you know the board, set `PISUGAR_3_VARIANT=3` or `PISUGAR_3_VARIANT=3+` in `/var/lib/trufflerr/plugins/pisugar/.env` with mode `0600`. This changes the displayed label only.

## Diagnose “PiSugar offline”

```sh
sudo systemctl status pisugar-server.service --no-pager
sudo journalctl -u pisugar-server.service -b -n 40 --no-pager
ls -l /dev/i2c-1 /tmp/pisugar-server.sock
cd /var/lib/trufflerr/plugins/pisugar
printf '%s\n' '{"action":"read","input":{}}' | sudo -u nobody python3 main.py
```

The last command checks the plugin as the service child user without loading optional label overrides. A successful response contains `"ok": true`. If it fails, check the board selection, I²C and local socket access. A running service alone cannot confirm a battery reading.

If package installation failed, retry from the source root with `sudo sh deploy/install-pisugar.sh`. An earlier installer could print an APT notice about `_apt` being unable to read the temporary package. If setup completed and readings work, that notice alone requires no reinstall.

[Power Manager documentation](https://docs.pisugar.com/docs/product-wiki/battery/pisugar-power-manager) · [Plugins](Plugins) · [Installation](Installation)
