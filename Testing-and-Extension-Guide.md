# Testing and Extension Guide

## How Trufflerr is tested

Tests sit next to the code in each package and use the standard `testing` package. Most tests build synthetic frames (Ethernet, 802.11 beacons with radiotap, PCAPNG files) so parsers, state machines, UI handlers and storage can be checked without radio hardware.

| Area | Tests |
|---|---|
| Capture file lifecycle, rotation, write failure recovery | `capture_file_test.go` |
| Exports and summaries | `capture_tools_test.go` |
| Kernel filter (includes a small BPF interpreter) | `bpf_filter_test.go` |
| TPACKET ring parsing and validation | `ring_test.go` |
| Packet and protocol decoding | `packet_info_test.go`, `protocol_decode_test.go` |
| Network Intelligence | `network_intel_test.go` |
| SQLite and network records | `storage_test.go`, `network_records_test.go` |
| OUI vendor indexes, flat-file migration and cleanup | `internal/storage/storage_test.go` |
| Settings and appearance persistence | `settings_test.go` |
| Controller, menu layout and vendor browser | `ui_test.go`, `ui_layout_test.go` |
| WebUI server, PIN login, session cookie, endpoints and theme behaviour | `webui_test.go` |
| GPIO, LCD rotation, backlight, restarts | `gpio_test.go`, `lcd_rotation_test.go`, `backlight_pwm_test.go`, `restart_test.go` |
| Diagnostics | `diagnostics_test.go` |
| PCAPNG reader (byte orders, timestamps, corruption) | `pcapng_reader_test.go` |
| Analysis engine and memory bounds | `analysis_test.go` |
| Wi-Fi inventory, RSN/IE parsing and sort order | `wifi_inventory_test.go` |
| File analysis, job manager and report export | `capture_report_test.go` |
| Live monitor and allocation-free writer | `live_monitor_test.go` |
| Fuzzing of decoders and reader | `decode_fuzz_test.go`, `pcapng_reader_test.go` |

Frame builders for Wi-Fi tests (`testRadiotap`, `testBeacon`, `testRSN`, `testDataToAP`) are in `testframes_test.go`; reuse them rather than hand-assembling bytes.

## Running things

```sh
make test        # go test ./...
make race        # with the race detector
make check       # gofmt + vet + race tests + ARMv6 cross-build (what CI runs)
make bench       # benchmarks with allocation counts
make fuzz        # every fuzz target, FUZZTIME=60s make fuzz for longer
make cover       # coverage summary
```

CI (`.github/workflows/ci.yml`) runs formatting, vet, race tests, a short fuzz pass and the ARMv6 build on every push. Hardware paths (monitor mode, GPIO, SPI, PWM) still need a real device.

## Fuzzing

Frames are untrusted input, so decoder fuzz targets assert no panic and no out-of-bounds read: `FuzzPcapngReader`, `FuzzDecodeEthernet`, `FuzzDecodeWiFi`, `FuzzBeaconIEs` and `FuzzRadiotap`. When adding a parser, add a fuzz target and seed it with a valid example.

## Recipes

### Add a protocol decoder

Put it at the narrowest layer: framing and `PacketInfo` fields in `packet_info.go`; DNS/DHCP payloads in `protocol_decode.go`; state that spans packets in `network_intel.go`; schema and SQL in `internal/storage/network_records.go`. Check every length explicitly. Never make recording depend on decoding succeeding.

### Add a statistic to the analysis engine

Extend `trafficAnalyzer.Add` and `Report` in `analysis.go`, then add rows in `report_format.go`; the LCD, text export and JSON all pick them up. Keep it allocation-free (`BenchmarkAnalyzerAdd` should stay at 0 allocs/op), keep it free of package-level state, and bound any table that grows with traffic using `boundedTable`. Add a test that floods it with distinct keys.

### Add a persistent network record

1. Add the record type plus persist/list methods in `internal/storage`.
2. Add the live structure and observe logic in `network_intel.go`.
3. Add a periodic flush path.
4. Add the LCD UI in `network_ui.go` and the WebUI view/API where appropriate.
5. Test parsing, correlation, bounds, persistence and interface filtering.

Decide memory bounds and retention up front.

### Add a controller setting

Add a field to `AppSettings` (name it so the zero value is the default where practical), include it in `Controller.Settings()`, normalize on load, add getter/setter with change notification, wire a menu row, and test the default, round trip and invalid values. If the setting belongs in WebUI, update the matching API and browser control too.

### Add a menu view

Build rows from `reportSection`s where possible, use `childrenFn` for lists that depend on live data, and keep slow work in a background job so drawing stays fast. Update menu-layout tests so every feature appears in exactly one place.

### Change the capture path

Measure CPU and allocations first; the target includes an ARMv6 core. Document the link-layer assumptions of any kernel filter. Keep strict validation of ring offsets, lengths, block status and packet counts; malformed metadata must never produce an out-of-range slice.

## Conventions

Run `gofmt`, `go vet` and the tests before a pull request. Keep user-facing text and comments in English. Update the matching wiki page together with the behaviour it describes (see `CONTRIBUTING.md`).
