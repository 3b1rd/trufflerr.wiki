# Storage and Data Model

## Storage layout

The storage package defines the application data directories and ensures they exist during startup.

| Location | Purpose |
|---|---|
| `pcapng/` | Raw PCAPNG capture files |
| `by-vendor/` | Vendor-oriented indexes referencing capture files |
| `trufflerr.db` | SQLite database for indexed network history |
| `trufflerr.json` | User preferences and capture configuration |

The actual paths are defined in `internal/storage`. Command-line flags can override the JSON settings and SQLite database paths.

## PCAPNG writer

`internal/app/pcapng.go` implements a focused PCAPNG writer without requiring a packet-capture library.

The writer emits:

- a Section Header Block (SHB);
- an Interface Description Block (IDB);
- Enhanced Packet Blocks for captured packets.

The IDB carries the link type selected for the capture source. The writer supports Ethernet and IEEE 802.11 with radiotap.

The writer wraps the file in a buffered writer and tracks the output size. `Flush()` makes buffered bytes visible to the operating system, while `Close()` flushes and closes the underlying file.

The file is created exclusively rather than overwritten. Capture filename generation sanitizes the interface name and uses a compact timestamp plus suffix handling to avoid collisions.

## Capture file lifecycle

`internal/app/capture_file.go` serializes access to the active writer with `frameMu`.

The lifecycle includes:

1. selecting a new output path;
2. opening a writer with the appropriate link type;
3. writing packets while capture is running;
4. periodically flushing buffered output;
5. rotating the file when its configured maximum size is reached;
6. closing the current file when capture is saved/stopped or the application exits.

The maximum file size is configured with `-max-file-mib`. A value of `0` disables size-based splitting. When the current segment reaches the configured limit, the writer closes it and creates a new segment in the same directory.

The capture filename includes the active interface. Interface names are sanitized before being used as filename components.

## Disk-space guard

The minimum free-space threshold is configured with `-min-free-mib`. A value of `0` disables the guard.

`internal/app/diagnostics.go` periodically checks available bytes with `statfs`. When free space drops below the configured threshold, capture is paused. The packet receiver can continue operating for live analysis, but the application prevents additional capture writes until storage is available again.

This condition is distinct from a PCAPNG write failure. The diagnostics state records low storage separately from write errors.

## SQLite index

`internal/storage/dbindex.go` opens the SQLite database using `modernc.org/sqlite`. The connection pool is constrained to one connection because SQLite permits only one writer at a time and the application does not configure a multi-connection busy-retry strategy.

The database schema is migrated by `migrateIndexDB()`. Existing tables receive missing columns through explicit column checks and `ALTER TABLE` operations.

The index database stores summarized sightings and historical indexes. It is not the packet archive: raw frames belong in PCAPNG files.

## Network history records

`internal/storage/network_records.go` defines record types and persistence methods for:

- `DeviceRecord`;
- `DHCPLeaseRecord`;
- `DNSRecord`;
- `ARPRecord`;
- `IPv6ObservationRecord`;
- `ConversationRecord`.

The records carry interface attribution and timestamps where applicable. List methods expose bounded query results to the application UI.

The storage layer also provides pruning and sampling controls. Device/RSSI sampling avoids writing every repeated observation to SQLite, while history pruning bounds the amount of retained data.

## Vendor index

`internal/storage/oui.go` provides MAC-address vendor lookup using the embedded OUI data. The helper also identifies locally administered MAC addresses and sanitizes vendor names for safe filesystem use.

`internal/storage/storage.go` maintains per-vendor indexes associated with capture files. Vendor bookkeeping is reset when a new capture file begins. The index is flushed after the capture file is closed so the final file size can be recorded accurately.

## Durability and shutdown

The runtime periodically flushes the PCAPNG writer and network-intelligence state. On SIGINT or SIGTERM, the shutdown handler stops maintenance, stops capture, closes the active PCAPNG file, flushes vendor indexes, closes SQLite, and then exits.

A clean shutdown is important because buffered capture data and per-vendor file metadata are finalized during close/flush operations.
