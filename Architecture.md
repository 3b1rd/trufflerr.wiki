# Architecture

## System overview

Trufflerr is a Linux application written in Go. It captures link-layer traffic from either:

- a Wi-Fi interface operating in monitor mode, where frames arrive with a radiotap header; or
- an Ethernet interface, where ordinary Ethernet frames are received.

The application uses Linux packet sockets (`AF_PACKET`, `SOCK_RAW`) and supports two receive paths:

1. a memory-mapped `TPACKET_V3` packet ring, enabled by default;
2. a `recvfrom`-based fallback path, selected with `-ring=0`.

The application is organized into two principal Go packages:

| Package | Responsibility |
|---|---|
| `internal/app` | Runtime orchestration, capture, decoding, controller state, LCD/GPIO/SPI, UI, diagnostics, and PCAPNG writing |
| `internal/storage` | Directory management, SQLite persistence, vendor/OUI lookup, and per-vendor capture indexes |

`cmd/trufflerr/main.go` is the executable entry point and delegates to `app.Run()`.

## Main runtime components

### Startup and orchestration

`internal/app/monitor_capture.go` contains `Run()`, which coordinates startup and the long-running capture process. Startup includes:

1. parsing command-line flags;
2. loading persistent JSON settings;
3. discovering Wi-Fi and Ethernet interfaces;
4. selecting an interface, unless `-iface` was supplied or a one-time selector skip is active;
5. configuring monitor mode for Wi-Fi;
6. creating storage directories and opening the SQLite index;
7. creating the controller and wiring settings/restart callbacks;
8. opening and binding the packet socket;
9. optionally initializing the LCD;
10. starting maintenance goroutines and the selected receive loop.

The socket is created with protocol zero. The BPF program is attached before `bind()`, so packets are not queued on the socket before the filter is installed.

### Capture and control

`Controller` in `internal/app/control.go` owns operator-facing state and operations. It tracks the selected interface and interface kind, capture-running state, filter configuration, channel presets and dwell time, appearance settings, and callbacks for interface or service restarts.

The controller is distinct from the packet receive loop. The receive loop can continuously receive frames while recording remains stopped. Capture start/stop determines whether frames are written to the active PCAPNG file.

### Packet analysis

The capture handlers in `monitor_capture.go` branch by interface kind:

- Wi-Fi frames are passed through radiotap and 802.11 handling.
- Ethernet frames are passed to the Ethernet decoder.

`packet_info.go` creates compact `PacketInfo` records for the live analyzer. `protocol_decode.go` contains DNS and DHCP decoding helpers. `network_intel.go` builds higher-level observations such as devices, leases, DNS activity, ARP state, IPv6 observations, and transport conversations.

These decoded records support the LCD and local history. The PCAPNG writer receives raw captured frame bytes and preserves the capture link type.

### Persistence

Persistent state is split by purpose:

- `trufflerr.json` stores user preferences and capture configuration.
- `trufflerr.db` stores indexed network observations and historical records.
- `pcapng/` stores raw capture files.
- `by-vendor/` stores vendor-oriented indexes associated with capture files.

The SQLite implementation is in `internal/storage`. The capture writer and file lifecycle are in `internal/app/capture_file.go` and `internal/app/pcapng.go`.

## Data flow

```text
Linux network interface
        |
        v
AF_PACKET raw socket
        |
        +---- Wi-Fi socket BPF (when applicable)
        |
        v
TPACKET_V3 ring or recvfrom
        |
        v
Wi-Fi / Ethernet frame handler
        |
        +----> packet ledger and live analyzer
        |
        +----> network-intelligence observations
        |          |
        |          +----> SQLite history
        |
        +----> capture writer (only while recording)
                   |
                   v
                 PCAPNG
```

The BPF filter is Wi-Fi/radiotap-specific. Ethernet capture is deliberately unfiltered by that 802.11 filter.

## Concurrency model

The runtime uses goroutines for independent periodic or asynchronous work, including:

- Wi-Fi channel hopping;
- packet-socket statistics polling;
- storage-space monitoring;
- periodic PCAPNG flushing and network-intelligence persistence;
- LCD input/UI processing.

Shared state is protected with mutexes or atomics where required. For example, capture-file operations use `frameMu`, controller state uses its own mutex, and diagnostics counters use atomic values.

The capture path should remain lightweight: packet reception and bounded decoding occur continuously, while persistence and maintenance are coordinated separately.

## Important boundaries

- The application is Linux-specific because packet sockets, TPACKET rings, sysfs interface discovery, GPIO character-device ioctls, SPI, and PWM sysfs are Linux interfaces.
- Wi-Fi monitor-mode setup shells out to `ip` and `iw`; it does not implement nl80211 directly.
- The LCD is optional. If LCD setup fails or is disabled, the application can continue headless.
- The PCAPNG file is the raw capture artifact. UI summaries and SQLite rows are derived metadata, not substitutes for the original frames.
