# Architecture

Trufflerr is a single Linux binary. `cmd/trufflerr/main.go` calls `app.Run()`, and the application is split across three internal packages. Optional plugin actions run as separate processes.

| Package | Role |
|---|---|
| `internal/app` | Startup, capture, decoding, analysis, controller state, LCD/GPIO/SPI/PWM, menu UI, WebUI, diagnostics, PCAPNG reading and writing |
| `internal/plugin` | Manifest discovery and validation, limited subprocess execution, environment and results |
| `internal/storage` | Data directories, SQLite index, OUI vendor lookup and per-vendor capture indexes |

## Design principles

1. **Raw first.** While recording, the PCAPNG writer receives the original frame before decoding. An undecodable frame is still recorded.
2. **Derived data is best-effort.** `PacketInfo`, statistics and network records are summaries. A missing field means the decoder did not observe it, not necessarily that it was absent from the capture.
3. **One owner for operator state.** The `Controller` holds interface, filters, channels, appearance and running state. The LCD UI and WebUI change settings through the controller.
4. **Bounded memory.** Each live structure has a cap and an eviction rule.
5. **Hardware is optional.** The capture backend does not depend on the LCD; `-lcd=0` runs headless.

## File map

| Area | Files |
|---|---|
| Startup, flags, receive loop | `monitor_capture.go`, `restart.go`, `settings.go` |
| Interfaces and sockets | `iface_setup.go`, `ring.go`, `bpf_filter.go` |
| Recording | `capture_file.go`, `pcapng.go`, `capture_tools.go`, `diagnostics.go` |
| Decoding | `packet_info.go`, `protocol_decode.go`, `eapol.go` |
| Live monitor | `live_monitor.go` |
| Analysis engine | `analysis.go`, `wifi_inventory.go`, `pcapng_reader.go`, `capture_report.go`, `report_format.go` |
| Live Wi-Fi review | `wifi_security.go`, `wifi_inventory.go`, `insight_ui.go` |
| Receiver and tracks | `gps.go`, `gps_serial.go`, `gps_nmea.go`, `gps_track.go` |
| Clock and plugin UI | `clock.go`, `plugins.go`, `plugin_ui.go` |
| Network intelligence | `network_intel.go`, `network_ui.go` |
| LCD controller and UI | `control.go`, `ui.go`, `insight_ui.go`, `buttons.go`, `theme.go` |
| WebUI | `webui.go`, `webui/index.html` (embedded single-page browser application) |
| Display hardware | `lcd.go`, `gfx.go`, `gpio.go`, `backlight_pwm.go`, `icons.go`, `font_unifont.go` |
| Storage | `internal/storage/{storage,dbindex,network_records,oui}.go` |

## Life of a frame

`Run()` opens the packet socket, then reads frames from the ring (or `recvfrom` with `-ring=0`) and passes each frame to the Wi-Fi or Ethernet handler.

**While recording**, the handler:

1. writes the original bytes to the current PCAPNG segment, rotating it at `-max-file-mib` when necessary;
2. decodes the frame into `PacketInfo`;
3. feeds the packet ledger and session statistics;
4. updates the Wi-Fi access-point inventory and protocol observations;
5. records Network Intelligence observations in SQLite and updates any matching OUI vendor capture indexes.

**While idle or paused**, the lock is released and, if Live monitor is enabled, frames are decoded into the packet ledger, session statistics and Wi-Fi AP inventory. The Wi-Fi path also feeds [Security](Security). Nothing is written to PCAPNG, SQLite or the vendor index.

The WebUI does not implement a second capture engine. It serves a browser interface over the same controller, live analysis state, storage and report jobs used by the LCD interface.

## Controller and callbacks

`Controller` (`control.go`) carries the selected interface and kind, running state, filter configuration, channel presets and dwell, appearance settings, and Live monitor state. It exposes getters and setters and calls back into the runtime through `SetOnChange` (persist settings), `SetOnInterfaceRestart` and `SetOnServiceRestart`. The socket is attached with `attachSocket`, which also records whether the Wi-Fi kernel filter can be replaced live.

## Pages and plugin execution

`ui.go` keeps navigation in a page stack. The Clock page draws its own body inside the common navigation. The LCD and WebUI share a plugin manager. `internal/app/plugins.go` prepares inputs from application state. `internal/plugin` manages discovery, timeouts, process credentials and results without depending on the display or HTTP server. See [Plugins](Plugins).

## WebUI server

`webui.go` starts a local HTTP server on the selected IPv4 address and TCP port 8080. It prefers the interface used by the default route, falling back to the first suitable active IPv4 interface. The browser application is embedded from `webui/index.html`; it does not require a separate static-file deployment. The user starts and stops the server from **Management → WebUI** in the LCD menu. See [WebUI](WebUI) for login and network-safety details.

## GPS metadata

GPS is an optional metadata source alongside the packet-capture path. When the receiver provides a usable fix and geotagging is enabled, Trufflerr can associate location information with Wi-Fi observations collected during recording. The location data is persisted separately in a `.gps.jsonl` sidecar and linked to its capture context in the local index; the original PCAPNG frames remain unchanged. If a valid fix is unavailable, Trufflerr does not infer a position. See [GPS and Geotagging](GPS-and-Geotagging).

## Concurrency

Long-lived goroutines include the channel hopper, a maintenance ticker (PCAPNG flush and Network Intelligence flush), packet-socket statistics polling, storage-space monitoring, the LCD input/render loop, the WebUI HTTP server and the file-analysis job. Shared state uses its own mutex or atomics: `frameMu` for the capture file, the controller mutex for operator state, atomics for diagnostics counters, and mutexes inside analysis structures.

The hot path stays light: it holds `frameMu` only while recording, and the analysis structures are designed to avoid per-packet allocations in steady state.

## Memory bounds at a glance

| Structure | Bound | When full |
|---|---|---|
| Packet ledger history | 32 packets | Oldest dropped |
| Live devices, DHCP, ARP, conversations | Fixed caps | Oldest evicted; accumulated data persisted |
| Session/report tables | 512 rows each | Lower-traffic half dropped; report marked truncated |
| Wi-Fi inventory | 256 APs, 128 stations per AP | Stalest AP evicted |
| Security recent events | 64 events | Oldest events expire from the list |
| SQLite network record history | 5,000 rows per category | Pruned periodically |
| File-analysis cache | 4 reports | Oldest evicted |

## Package boundary

`internal/app` imports `internal/storage` and `internal/plugin`. Neither imports the application. Platform-specific code (packet sockets, TPACKET rings, sysfs discovery, GPIO ioctls, SPI and PWM sysfs) lives in `app`; Wi-Fi mode changes use `ip` and `iw` rather than speaking nl80211 directly.
