# Storage and Data Model

Trufflerr keeps several kinds of data, each with a different job:

| Kind | Where | Purpose |
|---|---|---|
| Raw frames | `pcapng/*.pcapng` | Original captured frames in a standard PCAPNG file |
| Exported files | `pcapng/exports/` | Capture copies and text/JSON reports |
| Derived history | `trufflerr.db` (SQLite) | Devices, DHCP, DNS, ARP, IPv6, conversations and capture/observation associations |
| GPS metadata | JSON Lines sidecar associated with a capture | Timestamped GPS/location metadata for geotagged observations; separate from raw frames |
| Plugin files | `plugins/<id>/` | Manifests, scripts and optional private `.env` files |
| Preferences | `trufflerr.json` | Interface, channels, filters, GPS/geotagging and display preferences |
| Vendor capture indexes | `by-vendor/*.conf` | Per-vendor references to PCAPNG files |

Paths are defined in `internal/storage`; `-config` and `-db` override the settings and database file locations.

## The PCAPNG writer

`pcapng.go` is a small hand-written writer with no packet-capture dependency. It emits a Section Header Block, one Interface Description Block carrying the link type, and an Enhanced Packet Block per frame, with microsecond timestamps. Writing a packet uses a scratch buffer for the block header and padding. Files are created exclusively (never overwritten), `Flush()` also syncs to disk, and `Close()` flushes and closes.

`pcapng_reader.go` is the matching reader used for file summaries and reports; it also reads foreign files with big-endian byte order, nanosecond timestamps and several sections.

## Capture file lifecycle

`capture_file.go` serializes the active writer behind `frameMu`:

1. choose a name from the sanitized interface and compact timestamp, adding a collision suffix if needed;
2. open the writer with the correct link type;
3. append original frames while recording;
4. flush every second from the maintenance ticker;
5. rotate to a new segment when `-max-file-mib` would be exceeded (`0` disables splitting);
6. close on Save, rotation or shutdown, then flush vendor indexes so their final file sizes are recorded.

Generated names skip both existing recordings and names with a surviving `.pcapng.gps.jsonl` track. Each segment has its own track path. A failed PCAPNG flush or sync stops recording. A GPS sample append failure is logged separately.

The currently open recording is intentionally excluded from the finalized PCAPNG file browser and offline analysis until it is closed.

## Disk-space guard

`diagnostics.go` samples free space with `statfs` every two seconds. If it drops below `-min-free-mib` (`0` disables the guard), recording pauses and `StorageLow` is set; listening continues. The operator can start recording again once space is available. This is tracked separately from write errors.

## SQLite index

`dbindex.go` uses the pure-Go `modernc.org/sqlite` driver with a single connection, since SQLite allows one writer and Trufflerr has no busy-retry strategy. `migrateIndexDB()` adds missing columns with explicit checks, so upgrades keep existing databases. RSSI/device samples are throttled so repeated sightings do not hammer the disk.

`network_records.go` defines `DeviceRecord`, `DHCPLeaseRecord`, `DNSRecord`, `ARPRecord`, `IPv6ObservationRecord` and `ConversationRecord`, each with interface attribution and timestamps, plus bounded list queries and pruning (5,000 rows per category).

## OUI lookup and vendor capture indexes

`internal/storage/oui.go` embeds `oui_data.tsv`, generated from Wireshark's `manuf` database. The current lookup covers **MA-L (/24)** assignments and matches the first three bytes of a MAC address. The smaller MA-M (/28) and MA-S (/36) allocations are not included. Locally administered and randomized MAC addresses deliberately do not resolve to a vendor; unknown prefixes are not guessed.

During recording, a MAC address that resolves to a vendor can add the active PCAPNG file to that vendor's index. This creates a flat file such as:

```text
by-vendor/
├── Example_Networks_Inc.conf
└── Another_Vendor.conf
```

Each `.conf` file references capture filenames and their recorded sizes. The index is updated when a vendor is first observed in a capture and flushed again when the capture closes, so the final file size is stored. Multiple vendors can reference the same capture. Names are sanitized before being used as filenames.

On the LCD, browse these indexes through **Files → By vendor → vendor → capture**. A capture entry opens the same analysis/report browser as a regular PCAPNG file. The WebUI Files page provides a vendor selector and the corresponding capture list. Deleting a capture removes its references from the vendor indexes.

The storage setup migrates the older nested `by-vendor/<Vendor>/index.txt` layout to flat `by-vendor/<Vendor>.conf` files.

## GPS metadata and geotagging

The original PCAPNG stream remains unchanged: GPS coordinates are stored as associated metadata rather than inserted into or used to rewrite captured packet frames. When GPS and geotagging are enabled and a usable receiver fix is available, location information can be associated with Wi-Fi observations recorded during the capture.

A receiver track is stored as `<file>.pcapng.gps.jsonl`. SQLite stores sampled AP observations in `network_gps_observations`. Vendor indexes may contain `# GPS` records. All three can reveal location. See [GPS and Geotagging](GPS-and-Geotagging) for timestamps and sampling.

| Operation | Effect |
|---|---|
| Browse finalized files | The displayed footprint includes a regular track sidecar when present. |
| Download PCAPNG in WebUI | Downloads the raw recording. Use **GPS track** separately if needed. |
| Export Last | Copies the recording and any matching track to the exports directory. |
| Delete Last | Removes the recording and attempts to remove the track, associated GPS observations and vendor references. Check the journal for cleanup errors. Independent exports and backups remain. |

Save the current capture before exporting or deleting the last recording. Treat the entire working directory as private. It can also contain plugin credentials.

## Shutdown

On SIGINT or SIGTERM the runtime stops maintenance, stops recording, closes the PCAPNG file, flushes vendor indexes and closes SQLite. A forced kill can lose the last second of buffered frames and final index sizes, so prefer `systemctl stop` or Ctrl+C.

## What is not stored

Live monitor is a saved preference. Its in-memory packet history, session statistics, AP inventory and Security state disappear on restart. [Reset scope](Capture-Analysis) differs between the LCD and browser. Network Intelligence records, vendor capture indexes and enabled GPS observation metadata are written during recording. Reports are written only when you choose **Export report** (see [Capture Analysis](Capture-Analysis)).
