# Capture Analysis

Trufflerr's analysis layer answers "what is on this network?" both **during a live session** and **from any saved capture file**. Live and offline reports are built from the same analysis engine, so the main statistics and report sections use the same definitions.

## Where to find it

| View | LCD menu path | Data lifetime |
|---|---|---|
| Live monitor toggle | Analyzer → Live monitor | Saved preference |
| Live packets | Analyzer → Live packets | In memory; latest plus recent matching packets |
| Session statistics | Analyzer → Session stats | In memory |
| Wi-Fi access points | Analyzer → Wi-Fi APs | In memory |
| [Security](Security) | Home → Security | In-memory Wi-Fi counters, events and AP profile review |
| Per-file report | Files → PCAP files → *file* → Report | Background analysis, cached by file metadata |
| Export report | Files → PCAP files → *file* → Export report | Writes text and JSON files to `pcapng/exports/` |

The AP survey is part of **Analyzer**, not Network. There is no separate Network → Overview page. The WebUI provides the live analyzer and offline file reports in the corresponding browser sections; see [WebUI](WebUI).

## Live monitor

While idle or paused, **Live monitor** (Analyzer → Live monitor) can continue decoding incoming frames:

- Nothing is written to PCAPNG.
- Network Intelligence is not persisted to SQLite and vendor capture indexes are not updated while idle.
- The packet ledger, session statistics, Security state and Wi-Fi AP inventory stay in memory and disappear on restart.

Turn Live monitor off to stop idle analysis. The saved setting is `live_monitor_disabled` in `trufflerr.json`; older settings files default to Live monitor enabled. While recording, decoded frames feed the session statistics and packet views, and recording-time network observations are persisted.

## Live packet analyzer

The Analyzer provides a protocol filter, a packet count for the selected filter, a latest-packet detail view and a short recent list of matching packets. Packet details include the fields decoded into `PacketInfo`, plus a bounded HEX/ASCII preview. Opening a new recording resets the packet ledger. Pausing and resuming keeps the current file.

### Reset scope

| Action | Cleared in 0.0.1.3 |
|---|---|
| LCD → Analyzer → Session stats → Reset session | Session statistics, AP inventory and Security. The recent packet ledger remains. |
| WebUI → Analyzer → Reset session | The same three areas plus the packet ledger. |

Neither action deletes recordings or SQLite history. To measure a single saved file independently of live counters, use its report.

## Session and file reports

A report contains, depending on the traffic:

- **Summary:** packets, bytes, duration, average and peak packet rate, throughput, first/last timestamp, distinct source MACs/IPs and VLANs.
- **Protocols** and **Frame types** with packet share.
- **Frame sizes** histogram.
- **Top talkers** (sent/received bytes) and **Top conversations**. Broadcast and multicast destinations are not treated as counterparties.
- **Top DNS queries** with query/response totals.
- **TCP flags:** SYN, SYN-ACK, FIN and RST frame counts.
- **Radio:** RSSI average/min/max and per-channel packet share. Channels come from the radiotap header, not from the channel hopper's guess.
- **Wi-Fi survey:** access points, security mix and access points per channel.

Counts are frames observed by Trufflerr, not a complete account of all traffic on the network.

## Wi-Fi access-point inventory

`internal/app/wifi_inventory.go` builds a passive survey from beacons, probe responses, association requests and data frames. For each BSSID it records SSID, vendor, channel and band, advertised security, current and best RSSI, beacon count, first/last seen, and the number of distinct stations seen exchanging data.

The LCD **Analyzer → Wi-Fi APs** view and WebUI Analyzer show the AP survey. The LCD list includes a **Sort** row; the browser has a matching sort selector. Available orders are:

- **Signal:** strongest current RSSI first; entries without a signal value sort last.
- **Name:** SSID alphabetically, then BSSID.
- **Clients:** most observed stations first.

The list also includes security and channel summaries. AP vendor names use the embedded OUI lookup; see [Storage and Data Model](Storage-and-Data-Model).

Security is derived from capability fields and RSN/WPA information elements. Labels include `OPEN`, `WEP`, `WPA`, `WPA2-PSK`, `WPA2-EAP`, `WPA3-SAE`, `WPA2/WPA3`, `WPA3-EAP-192` and `OWE`, with protected-management-frame status (`capable` / `required`). SSIDs are sanitized (control characters replaced, 32-byte limit) before reaching the LCD or an export.

The table holds at most 256 access points (stalest evicted) and 128 stations per access point. This is a receive-only view; Trufflerr does not transmit to discover APs. When GPS and geotagging are enabled, location metadata can be associated with Wi-Fi observations during recording; it is stored separately from the raw PCAPNG frames. See [GPS and Geotagging](GPS-and-Geotagging).

## File analysis

`analyzeCapture()` in `capture_report.go` streams a PCAPNG file once with bounded memory:

- **One reader.** `pcapng_reader.go` is the PCAPNG parser used for reading. It handles both byte orders, several sections and interfaces, and the `if_tsresol` option. Timestamp conversion uses integer arithmetic. Length fields are validated.
- **Background job.** LCD rendering does not block on a scan. One analysis runs at a time; starting another cancels the previous job. Finished results are cached by path, size and modification time, so reopening an unchanged file is fast and a changed file is rescanned.
- **Damaged files.** A capture cut short by power loss reports everything readable before the damage, with a warning and `PARTIAL` status, instead of failing entirely.
- **Timestamps.** Rates and durations use timestamps stored in the file.

Open a file's folder and watch **Analysis** move from a percentage to `READY`; then open **Report**.

## Exported reports

**Export report** writes two files next to other exports: `<capture>.report.txt` (readable) and `<capture>.report.json` (stable field names for scripts). They are written atomically. The text file and LCD use the same section list in `report_format.go`.

## Bounded memory

Every table whose size depends on traffic (talkers, conversations, domains, address sets) is bounded. When full, it drops the lower-traffic half so a flood of random MAC addresses cannot exhaust RAM. Heavy hitters stay exact. If rows were dropped, the report's `truncated` flag is set and unique-address counts are shown as `N+`.

## Limits

- Analysis reads PCAPNG only. Link types other than Ethernet and 802.11 radiotap are counted as skipped.
- Encrypted payloads are not decrypted; DNS-over-HTTPS/TLS is not visible.
- Station counts depend on seeing data frames on the AP's channel while hopping.
- A live survey only includes frames received by the selected interface; channel hopping is time-sliced.
