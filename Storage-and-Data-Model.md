# Storage and Data Model

Trufflerr keeps three kinds of data, each with a different job:

| Kind | Where | Purpose |
|---|---|---|
| Raw frames | `pcapng/*.pcapng` | The record. Opened in any PCAPNG tool. |
| Derived history | `trufflerr.db` (SQLite) | Devices, leases, DNS, ARP, IPv6, conversations, AP sightings |
| Preferences | `trufflerr.json` | Interface, channels, filters, appearance, live monitor |

Also: `pcapng/exports/` (exported captures and reports) and `by-vendor/` (per-vendor `.conf` indexes pointing at capture files). Paths are defined in `internal/storage`; `-config` and `-db` override the last two.

## The PCAPNG writer

`pcapng.go` is a small hand-written writer with no packet-capture dependency. It emits a Section Header Block, one Interface Description Block carrying the link type, and an Enhanced Packet Block per frame, with microsecond timestamps. Writing a packet does not allocate: the header and padding use a scratch buffer inside the writer. Files are created exclusively (never overwritten), `Flush()` also syncs to disk, and `Close()` flushes and closes.

`pcapng_reader.go` is the matching reader used for file summaries and reports; it also reads foreign files (big-endian, nanosecond timestamps, several sections).

## Capture file lifecycle

`capture_file.go` serializes the active writer behind `frameMu`:

1. choose a name: interface (sanitized), compact timestamp, collision suffix;
2. open the writer with the right link type;
3. append frames while recording;
4. flush every second from the maintenance ticker;
5. rotate to a new segment when `-max-file-mib` would be exceeded (`0` disables splitting);
6. close on Save, on rotation, or on shutdown, after which vendor indexes are flushed so final sizes are recorded.

## Disk-space guard

`diagnostics.go` samples free space with `statfs` every two seconds. If it drops below `-min-free-mib` (`0` disables), recording pauses and `StorageLow` is set; listening continues. The operator restarts recording once space is back. This is tracked separately from write errors.

## SQLite index

`dbindex.go` uses the pure-Go `modernc.org/sqlite` driver with a single connection, since SQLite allows one writer and Trufflerr has no busy-retry strategy. `migrateIndexDB()` adds missing columns with explicit checks, so upgrades keep old databases. RSSI/device samples are throttled so repeated sightings do not hammer the disk.

`network_records.go` defines `DeviceRecord`, `DHCPLeaseRecord`, `DNSRecord`, `ARPRecord`, `IPv6ObservationRecord` and `ConversationRecord`, each with interface attribution and timestamps, plus bounded list queries and pruning (5,000 rows per category).

## Vendor lookup and index

`oui.go` embeds the OUI table and resolves a MAC to a vendor, detecting locally administered addresses and sanitizing names for use as file names. `storage.go` keeps, per vendor, the list of capture files where that vendor was sighted; bookkeeping resets when a new file begins, and deleting a capture removes it from those indexes.

## Shutdown

On SIGINT or SIGTERM the runtime stops maintenance, stops recording, closes the PCAPNG file, flushes vendor indexes and closes SQLite. A forced kill can lose the last second of buffered frames and final index sizes, so prefer `systemctl stop` or Ctrl+C.

## What is *not* stored

Live monitor and the Session/Wi-Fi views are memory-only. Reports are written only when you choose **Export report** (see [Capture Analysis](Capture-Analysis)).
