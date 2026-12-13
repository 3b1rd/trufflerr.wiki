# Capture Analysis

Trufflerr's analysis layer answers "what is on this network?" both **right now** and **from any saved capture file**. Live and file reports are built from the same engine, so what the device shows and what an exported report says always agree.

## Where to find it on the device

| View | Menu path | Source |
|---|---|---|
| Session stats | Analyzer → Session stats | Live, in memory |
| Wi-Fi access points | Network → Wi-Fi APs | Live, in memory |
| Wi-Fi overview | Network → Overview | Live access point table |
| File report | Files → PCAP files → *file* → Report | Background analysis of the file |
| Export report | Files → PCAP files → *file* → Export report | Writes `.report.txt` and `.report.json` to `pcapng/exports/` |

Folder rows show a count. Live views are rebuilt when opened: go back and re-enter to refresh them.

## Live monitor

Previously an idle device decoded nothing, so every view was empty until recording started. **Live monitor** (Capture → Live monitor, on by default) analyses frames while no file is being recorded:

- Nothing is written to PCAPNG.
- Nothing is written to SQLite or the vendor indexes, so idle observation creates no persistent history.
- All state is bounded, lives in memory and disappears on restart or *Reset session*.

Turn it off to restore the old behaviour (idle device decodes nothing). The choice is saved as `live_monitor_disabled` in `trufflerr.json`; older settings files keep it on. Frames seen while recording feed the same session statistics in addition to the persistent network-intelligence records.

## Session and file reports

A report contains, depending on the traffic:

- **Summary**: packets, bytes, duration, average and peak packet rate, throughput, first/last timestamp, distinct source MACs/IPs, VLANs.
- **Protocols** and **Frame types** with packet share.
- **Frame sizes** histogram.
- **Top talkers** (sent/received bytes) and **Top conversations**. Broadcast and multicast destinations are not treated as counterparties.
- **Top DNS queries** with query/response totals.
- **TCP flags**: SYN, SYN-ACK, FIN, RST frame counts.
- **Radio**: RSSI average/min/max and per-channel packet share. Channels come from the radiotap header, not from the channel hopper's guess.
- **Wi-Fi survey** (file reports and the Wi-Fi view): access points, security mix, access points per channel.

Counts are *frames observed by Trufflerr*, not a complete account of what was on the wire.

## Wi-Fi access point inventory

`internal/app/wifi_inventory.go` builds a passive survey from beacons, probe responses, association requests and data frames. For each BSSID it records SSID (hidden networks are labelled; a name learned from a probe response is not erased by a later empty beacon), vendor, channel and band, advertised security, current and best RSSI, beacon count, first/last seen and the number of distinct stations seen exchanging data.

Security is derived from the capability field and the RSN/WPA information elements: `OPEN`, `WEP`, `WPA`, `WPA2-PSK`, `WPA2-EAP`, `WPA3-SAE`, `WPA2/WPA3`, `WPA3-EAP-192`, `OWE`, with protected-management-frame status (`capable`/`required`). SSIDs are sanitized (control characters replaced, 32-byte limit) before reaching the LCD or an export.

The table holds at most 256 access points (stalest evicted) and 128 stations per access point. This is a receive-only view; no frames are transmitted.

## File analysis

`analyzeCapture()` in `capture_report.go` streams a PCAPNG file once with constant memory:

- **One reader.** `pcapng_reader.go` is the only PCAPNG parser used for reading. It handles both byte orders, several sections and interfaces, and the `if_tsresol` option (timestamps use integer arithmetic, so nanosecond captures from other tools are exact). Every length field is validated.
- **Background job.** The LCD never blocks on a scan. One analysis runs at a time (a Pi Zero has one slow core); starting another cancels the first. Finished results are cached by path, size and modification time, so re-opening a file is instant and a changed file is rescanned.
- **Damaged files.** A capture cut short by a power loss reports everything readable before the damage, with a warning and the status `PARTIAL`, instead of failing entirely.
- **Timestamps.** Rates and durations use the timestamps stored in the file.

Open a file's folder and watch **Analysis** go from a percentage to `READY`; then open **Report**.

## Exported reports

*Export report* writes two files next to other exports: `<capture>.report.txt` (readable) and `<capture>.report.json` (stable field names for scripts). They are written atomically. The text file and the LCD are rendered from the same section list in `report_format.go`.

## Bounded memory

Every table whose size depends on traffic (talkers, conversations, domains, address sets) is a `boundedTable`. When full it drops the lower-traffic half, so a flood of random MAC addresses cannot exhaust RAM. Heavy hitters stay exact. If anything was dropped the report's `truncated` flag is set and unique-address counts are shown as `N+`. `BenchmarkAnalyzerAdd` shows 0 allocations per packet.

## Limits

- Analysis reads PCAPNG only. Link types other than Ethernet and 802.11 radiotap are counted as skipped.
- Encrypted payloads are not decrypted; DNS-over-HTTPS/TLS is invisible.
- Station counts depend on seeing data frames on the AP's channel while hopping.
