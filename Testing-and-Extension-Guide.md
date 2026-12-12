# Testing and Extension Guide

## Test organization

Tests live beside the implementation they exercise, using Go's standard `testing` package.

The current test suite covers several layers:

| Area | Representative tests |
|---|---|
| Capture file lifecycle | `capture_file_test.go` |
| Capture export and summaries | `capture_tools_test.go` |
| Classic BPF behavior | `bpf_filter_test.go` |
| Packet ring parsing and validation | `ring_test.go` |
| Packet and protocol decoding | `packet_info_test.go`, `protocol_decode_test.go` |
| Network intelligence | `network_intel_test.go` |
| SQLite and storage | `storage_test.go`, `network_records_test.go` |
| Settings and persistence | `settings_test.go` |
| Controller/UI behavior | `ui_test.go` |
| GPIO ioctl constants | `gpio_test.go` |
| LCD rotation and framebuffer | `lcd_rotation_test.go` |
| Restart handoff | `restart_test.go` |
| Capture diagnostics | `diagnostics_test.go` |

Many tests construct synthetic Ethernet or 802.11 frames. This allows protocol parsing, bounds checking, state transitions, and storage behavior to be tested without physical radio hardware.

The BPF tests include a small interpreter for the generated instruction sequence and synthetic radiotap frames.

## Recommended validation sequence

After changing packet parsing or capture behavior:

1. run the focused package tests for the changed subsystem;
2. run the full Go test suite;
3. inspect the generated PCAPNG with an independent analyzer when changing block serialization or link-type handling;
4. test on Linux hardware for behavior that depends on packet sockets, monitor mode, GPIO, SPI, or PWM.

Hardware-dependent behavior cannot be fully validated by synthetic unit tests.

## Adding a protocol decoder

A protocol decoder should be added at the narrowest appropriate layer:

- link/network/transport framing and `PacketInfo` classification belong in `packet_info.go`;
- DNS/DHCP-specific payload decoding belongs in `protocol_decode.go`;
- cross-packet correlation and derived state belong in `network_intel.go`;
- persistent record schemas and SQL operations belong in `internal/storage/network_records.go`.

Keep bounds checks explicit. Network frames are untrusted input and may be truncated, malformed, fragmented, or intentionally constructed to exercise parser edge cases.

Do not make the raw capture dependent on successful decoding. Unknown or unsupported frames should remain available in PCAPNG.

## Adding a network-intelligence record

A new derived record generally requires:

1. a record type and persistence/list methods in `internal/storage`;
2. a live in-memory representation and observation/update logic in `internal/app/network_intel.go`;
3. a periodic flush path;
4. UI presentation/filtering in `network_ui.go` and `ui.go`, if the record is user-facing;
5. tests for parsing, correlation, bounds, persistence, and filtering.

Consider memory bounds and retention from the beginning. Live histories are intentionally capped, and persistent history is pruned.

## Adding a controller setting

For a persistent setting:

1. add the field to `AppSettings`;
2. include it in snapshot/load/save behavior;
3. normalize or validate it when loaded;
4. expose controller getters/setters and change notification;
5. wire the setting into the UI;
6. add round-trip, default, invalid-value, and behavior tests.

Avoid having UI code mutate global capture state directly when the behavior belongs in the controller.

## Adding a capture feature

Capture-path changes should be evaluated for CPU and allocation cost, especially on ARMv6-class devices. Avoid unnecessary per-packet allocations and blocking filesystem operations in the hot receive path.

When adding a kernel filter, document the link-layer assumptions explicitly. The current classic BPF filter assumes radiotap followed by 802.11; it must not be reused unchanged for Ethernet.

When changing the receive ring, preserve strict validation of offsets, lengths, block status, and packet counts. Malformed metadata must not lead to out-of-bounds slices.

## Documentation maintenance

When implementation behavior changes, update the corresponding technical page and its tests together. Keep installation/build instructions in their existing pages rather than duplicating them here.
