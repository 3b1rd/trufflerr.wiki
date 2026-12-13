# Architecture

Trufflerr is a single Linux binary. `cmd/trufflerr/main.go` calls `app.Run()`, and everything else lives in two packages.

| Package | Role |
|---|---|
| `internal/app` | Startup, capture, decoding, analysis, controller state, LCD/GPIO/SPI/PWM, menu UI, diagnostics, PCAPNG reading and writing |
| `internal/storage` | Data directories, SQLite index, OUI vendor lookup, per-vendor capture indexes |

## Design principles

1. **Raw first.** The PCAPNG writer receives the untouched frame. Nothing downstream can drop, alter or delay what is recorded, and an undecodable frame is still saved.
2. **Derived data is best-effort.** `PacketInfo`, statistics and network records are summaries. A missing field means the decoder did not see it, not that it was absent from the file.
3. **One owner for operator state.** The `Controller` holds interface, filters, channels, appearance and the running flag. The UI asks it to change things; it never reaches into the socket itself.
4. **Bounded memory.** Each live structure has a cap and an eviction rule (see below).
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
| Network intelligence | `network_intel.go`, `network_ui.go` |
| Controller and UI | `control.go`, `ui.go`, `insight_ui.go`, `buttons.go`, `theme.go` |
| Display hardware | `lcd.go`, `gfx.go`, `gpio.go`, `backlight_pwm.go`, `icons.go`, `font_unifont.go` |
| Storage | `internal/storage/{storage,dbindex,network_records,oui}.go` |

## Life of a frame

`Run()` opens the packet socket, then loops reading frames from the ring (or `recvfrom` with `-ring=0`) and passes each to `handleFrame` (Wi-Fi) or `handleEthernetFrame`.

**While recording**, the handler holds the capture lock and
1. writes the raw bytes to the current PCAPNG segment (rotating it at `-max-file-mib`);
2. decodes the frame into a `PacketInfo`, feeding the packet ledger, the session statistics and the persistent network-intelligence records;
3. updates the Wi-Fi access point inventory and the protocol trackers (beacon log, handshake observations).

**While idle**, the lock is released and, if *live monitor* is on, the frame is decoded into the ledger, session statistics and Wi-Fi inventory only. Nothing is written to PCAPNG, SQLite or the vendor index.

Start and stop only flip whether step 1 happens; the receive loop never stops.

## Controller and callbacks

`Controller` (`control.go`) carries the selected interface and kind, running state, filter configuration, channel presets and dwell time, appearance settings, and live-monitor state. It exposes getters and setters and calls back into the runtime through `SetOnChange` (persist settings), `SetOnInterfaceRestart` and `SetOnServiceRestart`. The socket is attached with `attachSocket`, which also records whether the Wi-Fi kernel filter can be replaced live.

## Concurrency

Long-lived goroutines: the channel hopper, a one-second maintenance ticker (flush PCAPNG, flush network intelligence), packet-socket statistics polling, the storage-space monitor, the LCD input/render loop, and the file-analysis job. Shared state uses its own mutex or atomics: `frameMu` for the capture file, the controller mutex for operator state, atomics for diagnostics counters, and a mutex inside each analysis structure.

The hot path stays light: it holds `frameMu` only while recording, and the analysis structures are allocation-free per packet in the steady state.

## Memory bounds at a glance

| Structure | Bound | When full |
|---|---|---|
| Packet ledger history | 32 packets | oldest dropped |
| Live devices, DHCP, ARP, conversations | fixed caps | oldest evicted, accumulated data persisted |
| Session/report tables | 512 rows each | lower-traffic half dropped, report marked truncated |
| Wi-Fi inventory | 256 APs, 128 stations per AP | stalest AP evicted |
| SQLite history | 5,000 rows per category | pruned periodically |
| File analysis cache | 4 reports | oldest evicted |

## Package boundary

`internal/app` depends on `internal/storage`, never the reverse. Anything platform-specific (packet sockets, TPACKET rings, sysfs discovery, GPIO ioctls, SPI, PWM sysfs) lives in `app`; Wi-Fi mode changes shell out to `ip` and `iw` instead of speaking nl80211.
