# Configuration and Runtime

Trufflerr is configured by command-line flags, by a small JSON settings file, and by the controller at run time. Explicit command-line flags take precedence over saved values.

## How a run starts

`Run()` in `monitor_capture.go` parses flags, loads `trufflerr.json`, discovers interfaces, selects one (flag, saved choice or selector), sets Wi-Fi monitor mode when needed, creates data directories and opens SQLite, builds the controller, opens and binds the packet socket, starts the LCD if enabled, starts maintenance goroutines and enters the receive loop. A missing settings file is normal.

## Flags

| Flag | Default | Meaning |
|---|---:|---|
| `-iface` | empty | Capture interface; empty uses the saved one or the selector |
| `-mode` | `auto` | Only offer `wifi`, `ethernet` or both |
| `-channels` | `1,6,11` | Wi-Fi hop list |
| `-dwell` | `300ms` | Time on each channel |
| `-out` | empty | Initial PCAPNG path; empty means generated name in `pcapng/` |
| `-config` | `trufflerr.json` | Settings file |
| `-db` | `trufflerr.db` | SQLite index |
| `-drop` | `ack,rts,cts,blockack,null` | Wi-Fi frame classes the kernel filter rejects |
| `-minlen` | `24` | Minimum 802.11 length for the kernel filter; `0` disables |
| `-lcd` | `true` | Drive the LCD HAT when enabled; `false` runs headless |
| `-ring` | `true` | TPACKET_V3 ring instead of `recvfrom` |
| `-max-file-mib` | `128` | PCAPNG segment size; `0` disables splitting |
| `-min-free-mib` | `256` | Pause recording below this free space; `0` disables |
| `-verbose` | on if stdout is a terminal | One console line per beacon |
| `-plugins` | `plugins` | Plugin root relative to the working directory or an absolute path |
| `-version` | `false` | Print version and exit |

`-drop` tokens: `ack`, `rts`, `cts`, `blockack` (or `ba`), `null` (or `nulldata`), `all`, `none`. `-minlen` must be zero or more. The filter is Wi-Fi only.

## Saved settings

`AppSettings` (`settings.go`) stores the selected interface and its kind, channels and dwell, the drop filter, brightness, theme, monochrome, color inversion, rotation, startup-splash state, `live_monitor_disabled`, GPS and geotagging preferences, and a one-shot flag that skips the interface selector after a restart.

- Available palettes are Teal, Green, Amber and Blue.
- Brightness is normalized to the supported 10–100% range.
- Rotation is normalized to 0°, 90°, 180° or 270°.
- Saved channels and dwell apply only when the corresponding flags were not provided.
- The settings file is written atomically through a temporary file.

Older settings files remain usable: missing keys take their defaults (Live monitor enabled, splash enabled, full brightness, normal color mode).

GPS enablement and geotagging preferences are saved with the other application settings. The WebUI server state, selected WebUI address and Access PIN are runtime-only. The server starts **OFF** after application startup and must be enabled from **Management → WebUI** on the LCD.

## Choosing the interface

`-iface` bypasses the chooser and must match a candidate after `-mode` filtering. Otherwise the LCD chooser confirms the highlighted entry after 10 seconds, or 5 seconds with one candidate. A terminal can provide an interactive fallback.

For automatic startup, the saved Wi-Fi interface takes priority, followed by USB Wi-Fi, other Wi-Fi and finally Ethernet. A saved Ethernet selection alone does not force Ethernet when Wi-Fi is present. Use `-mode=ethernet` or a fixed `-iface` for predictable unattended operation. An interface-change restart can bypass the selector once using the saved choice.

## Environment and defaults

| Setting | Scope |
|---|---|
| `TRUFFLERR_GPS_DEVICE`, `TRUFFLERR_GPS_BAUD` | Runtime serial port and speed. See [GPS](GPS-and-Geotagging). |
| `gps_enabled`, `gps_geotagging_enabled` | JSON settings. Both default to true when absent. |
| `TRUFFLERR_INSTALL_PISUGAR=0` | Installation only. Skips battery manager setup. |
| `TRUFFLERR_REF`, `TRUFFLERR_REPO_URL` | Installer clone only. |
| Plugin `.env` | Per-plugin variables declared in its manifest. See [Plugins](Plugins). |

For a persistent flag change, save open recordings and use `sudo systemctl edit trufflerr.service`. This example restricts selection to Ethernet. Keep both `ExecStart` lines to replace the packaged command.

```ini
[Service]
ExecStart=
ExecStart=/opt/trufflerr/trufflerr -lcd=1 -mode=ethernet
```

Run `sudo systemctl restart trufflerr.service`. A headless run has no LCD control for enabling WebUI or reading its PIN.

## Restarts

`restart.go` detects whether the process runs under the systemd unit. Changing the capture interface writes the selector-skip marker and restarts the application or service so the new interface is opened cleanly; the marker is consumed once on the next start. **Management → System → Restart** and KEY3 (double press) request a service restart. The WebUI can also request an interface or service restart.

## Runtime behaviour

- Trufflerr starts idle and records only after the operator starts a capture.
- With the LCD disabled, the same process runs headless and logs to stdout/journal.
- Filters, Wi-Fi channels and dwell can be changed live; the capture interface itself requires a restart.
- Live monitor can analyze traffic while idle without writing a PCAPNG file or persistent Network Intelligence records.
- WebUI is an optional local HTTP server enabled from **Management → WebUI** on the LCD; it does not start automatically. GPS is optional and its status is available from the LCD root-level **GPS** page. See [WebUI](WebUI) and [GPS and Geotagging](GPS-and-Geotagging).
