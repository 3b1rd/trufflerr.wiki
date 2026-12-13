# Configuration and Runtime

Trufflerr is configured by command-line flags, by a small JSON settings file that the device edits for you, and by the controller at run time. Flags always win over saved values.

## How a run starts

`Run()` in `monitor_capture.go`: parse flags → load `trufflerr.json` → discover interfaces → pick one (flag, saved choice, or selector) → set Wi-Fi monitor mode → create data directories and open SQLite → build the controller and wire its callbacks → open and bind the socket (filter first) → start the LCD if enabled → start maintenance goroutines → enter the receive loop. A missing settings file is normal.

## Flags

| Flag | Default | Meaning |
|---|---:|---|
| `-iface` | empty | Capture interface; empty uses the saved one or the selector |
| `-mode` | `auto` | Only offer `wifi`, `ethernet`, or both |
| `-channels` | `1,6,11` | Wi-Fi hop list |
| `-dwell` | `300ms` | Time on each channel |
| `-out` | empty | Initial PCAPNG path; empty means generated name in `pcapng/` |
| `-config` | `trufflerr.json` | Settings file |
| `-db` | `trufflerr.db` | SQLite index |
| `-drop` | `ack,rts,cts,blockack,null` | Wi-Fi frame classes the kernel filter rejects |
| `-minlen` | `24` | Minimum 802.11 length for the kernel filter; `0` disables |
| `-lcd` | `true` | Drive the LCD HAT when present, otherwise run headless |
| `-ring` | `true` | TPACKET_V3 ring instead of `recvfrom` |
| `-max-file-mib` | `128` | PCAPNG segment size; `0` disables splitting |
| `-min-free-mib` | `256` | Pause recording below this free space; `0` disables |
| `-verbose` | on if stdout is a terminal | One console line per beacon |
| `-version` | `false` | Print version and exit |

`-drop` tokens: `ack`, `rts`, `cts`, `blockack` (or `ba`), `null` (or `nulldata`), `all`, `none`. `-minlen` must be zero or more. The filter is Wi-Fi only.

## Saved settings

`AppSettings` (`settings.go`) stores the interface and its kind, channels and dwell, the drop filter, brightness, theme, invert, rotation, the splash toggle, `live_monitor_disabled`, and a one-shot "skip the interface selector" marker used by restarts. Saved channels and dwell apply only if their flags were not given. Values are normalized on load (brightness is clamped to steps, rotation to 0/90/180/270, interface kind to a known value). The file is written atomically through a temporary file, and every change made from the LCD is saved through the controller's change callback.

Old settings files keep working: absent keys take their defaults (live monitor on, splash on, full brightness).

## Choosing the interface

An explicit `-iface` skips selection. Otherwise a saved interface is used or the selector appears on the LCD (or in the terminal when the LCD is off). A USB Wi-Fi adapter is the suggested default but not required. If the chosen name is missing from the filtered list, startup stops and prints the names that exist.

## Restarts

`restart.go` knows whether the process runs under the systemd unit. Changing the interface from the menu writes the selector-skip marker and restarts the application (or service) so the new interface is opened cleanly; the marker is consumed once on the next start. **System → Restart** and KEY3 (double press) request a service restart.

## Runtime behaviour worth knowing

- Trufflerr starts idle and records only after the operator confirms.
- With the LCD disabled the same process runs headless and logs to stdout/journal.
- Filters, channels and dwell can be changed live; the interface cannot, which is why it restarts.
