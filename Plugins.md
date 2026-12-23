# Plugins

On the LCD, open **Management → Plugins**, select a plugin, choose its action and select **Run plugin**. In [WebUI](WebUI), open **Plugins**. Both interfaces share the same manager. Results are snapshots. Run the action again for a new reading.

| Plugin | Action | What to expect |
|---|---|---|
| Temperature | Read temperature | Up to eight Linux thermal zones in °C. **No sensor** means no readable zone. |
| Memory | Read memory | Total and available RAM, percentage in use and used swap from `/proc/meminfo`. |
| Uptime | Read uptime | Uptime and average load over 1, 5 and 15 minutes. |
| [PiSugar](PiSugar) | Battery level | Percentage and model from the local Power Manager. |
| WiGLE | Lookup nearby APs | Optional external lookup of up to five observed BSSIDs. |
| Example plugin | Run example | A minimal action in `template/` to copy for development. |

## Installation and updates

The bundled scripts use Python 3 and its standard library. Use Python 3.9 or later for PiSugar. The service uses `/var/lib/trufflerr/plugins/`. A manual run uses `plugins/` relative to the working directory unless `-plugins` specifies another path.

The service installer copies missing plugin directories. To review a plugin that was preserved during an upgrade, run this from the source root. The command excludes credentials and only lists differing files.

```sh
sudo diff -qr -x .env plugins/pisugar /var/lib/trufflerr/plugins/pisugar
```

Back up local changes before merging updates. Reopen the LCD plugin list or refresh Plugins in the browser to reload manifests. A folder needs a readable `manifest.json` and the referenced program. The service starts plugin children as `nobody` when running as root. Keep directories traversable and scripts readable by that account. Restrict write access to administrators. Plugins can make network requests, so review their code first.

## Optional WiGLE credentials

Running this action sends observed identifiers to WiGLE. Only use it when permitted to share those observations. The local health readings work without an account.

```sh
cd /var/lib/trufflerr/plugins/wigle
sudo test -e .env || sudo install -m 600 .env.example .env
sudo chmod 600 .env
sudoedit .env
```

Set `WIGLE_API_NAME` and `WIGLE_API_TOKEN`. The manager reads the private file and passes only declared variables to the child. Keep credentials out of Git, logs and deployment archives. A symlink or excessively permissive `.env` can prevent execution.

## Troubleshooting

- **No plugins found** — check the service working directory, `-plugins` and the [cross-build transfer](Build-for-Raspberry-Pi-ARMv6). Copying the binary alone omits plugin files.
- **Action fails** — run the example first. Check Python availability, script permissions and the service journal. For battery errors follow [PiSugar](PiSugar).
- **Old result** — run the action again. Refreshing the list discovers plugins without polling sensors.

See [Testing and Extension Guide](Testing-and-Extension-Guide) for the action protocol and limits.
