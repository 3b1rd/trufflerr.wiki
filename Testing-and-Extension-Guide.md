# Testing and Extension Guide

## How Trufflerr is tested

Tests sit next to the code in each package and use the standard `testing` package. Most build synthetic frames (Ethernet, 802.11 beacons with radiotap, PCAPNG files) so parsers, state machines and storage can be verified without radio hardware.

| Area | Tests |
|---|---|
| Capture file lifecycle, rotation, write failure recovery | `capture_file_test.go` |
| Exports and summaries | `capture_tools_test.go` |
| Kernel filter (includes a tiny BPF interpreter) | `bpf_filter_test.go` |
| TPACKET ring parsing and validation | `ring_test.go` |
| Packet and protocol decoding | `packet_info_test.go`, `protocol_decode_test.go` |
| Network intelligence | `network_intel_test.go` |
| SQLite and records | `storage_test.go`, `network_records_test.go` |
| Settings | `settings_test.go` |
| Controller and menus | `ui_test.go` |
| GPIO, LCD rotation, backlight, restarts | `gpio_test.go`, `lcd_rotation_test.go`, `backlight_pwm_test.go`, `restart_test.go` |
| Diagnostics | `diagnostics_test.go` |
| PCAPNG reader (byte orders, timestamps, corruption) | `pcapng_reader_test.go` |
| Analysis engine and memory bounds | `analysis_test.go` |
| Wi-Fi inventory, RSN/IE parsing | `wifi_inventory_test.go` |
| File analysis, job manager, report export | `capture_report_test.go` |
| Live monitor, allocation-free writer | `live_monitor_test.go` |
| Fuzzing of decoders and reader | `decode_fuzz_test.go`, `pcapng_reader_test.go` |

Frame builders for the Wi-Fi tests (`testRadiotap`, `testBeacon`, `testRSN`, `testDataToAP`) are in `testframes_test.go`; reuse them rather than hand-assembling bytes.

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

Frames are untrusted input, so every decoder has a Go fuzz target asserting *no panic and no out-of-bounds read*: `FuzzPcapngReader`, `FuzzDecodeEthernet`, `FuzzDecodeWiFi`, `FuzzBeaconIEs`, `FuzzRadiotap`. When you add a parser, add a target and seed it with a valid example.

## Recipes

### Add a protocol decoder
Put it at the narrowest layer: framing and `PacketInfo` fields in `packet_info.go`; DNS/DHCP payloads in `protocol_decode.go`; state that spans packets in `network_intel.go`; schema and SQL in `internal/storage/network_records.go`. Check every length explicitly. Never make recording depend on decoding succeeding.

### Add a statistic to the analysis engine
Extend `trafficAnalyzer.Add` and `Report` in `analysis.go`, then add rows in `report_format.go`; the LCD, text export and JSON all pick it up. Keep it allocation-free (`BenchmarkAnalyzerAdd` should stay at 0 allocs/op), keep it free of package-level state, and bound any table that grows with traffic using `boundedTable`. Add a test that floods it with distinct keys.

### Add a persistent network record
1. record type plus persist/list methods in `internal/storage`;
2. live structure and observe logic in `network_intel.go`;
3. a periodic flush path;
4. UI in `network_ui.go`, if user-facing;
5. tests for parsing, correlation, bounds, persistence and filtering.

Decide memory bounds and retention up front.

### Add a controller setting
Add a field to `AppSettings` (name it so the zero value is the default, like `LiveMonitorDisabled`), include it in `Controller.Settings()`, normalize on load, add getter/setter with change notification, wire a menu row, and test the default, round trip and invalid values.

### Add a menu view
Build rows from `reportSection`s where possible, use `childrenFn` for lists that depend on live data, and keep slow work in a background job so drawing stays fast. Update `TestMenuLayoutGroupsEachFeatureOnce` for the new row.

### Change the capture path
Count CPU and allocations first; the target is an ARMv6 core. Document the link-layer assumptions of any kernel filter. Keep strict validation of ring offsets, lengths, block status and packet counts; malformed metadata must never produce an out-of-range slice.

## Conventions

Run `gofmt`, `go vet` and the tests before a pull request; keep user-facing text and comments in English; update the matching wiki page together with the behaviour it describes (see `CONTRIBUTING.md`).
