# Trufflerr Wiki

Trufflerr is a pocket packet-capture appliance written in Go. A Raspberry Pi with a small LCD, a joystick and three buttons becomes a self-contained tool: it listens on a Wi-Fi adapter in monitor mode or on an Ethernet port, shows what it hears while you watch, and saves what you choose to keep as standard PCAPNG files.

Three ideas shape the whole code base:

- **The raw frame comes first.** Every captured frame is written to PCAPNG exactly as received. Decoding, statistics and the LCD views are derived from it and can never change or block the recording.
- **Everything is bounded.** Live tables, histories, the SQLite index and the analysis engine all have hard limits, because the target is a single-core Pi Zero.
- **The device is the interface.** Capture, analysis, files and settings are all reachable from the LCD menu; the LCD itself is optional.

## How a frame travels through Trufflerr

```text
Wi-Fi / Ethernet interface
        |
   packet socket (BPF for Wi-Fi) -> TPACKET_V3 ring
        |
   frame handler
        |-- recording?  yes -> PCAPNG writer  (raw bytes, always first)
        |-- decode      -> PacketInfo
                            |-- packet ledger        (Analyzer views)
                            |-- session statistics   (Session stats)
                            |-- Wi-Fi AP inventory   (Wi-Fi APs)
                            '-- network intelligence (Devices, DHCP, DNS, ARP, IPv6, Connections) -> SQLite
```

## Pages

**Start here**
- [Architecture](Architecture): packages, files, the lifecycle of a frame, concurrency.
- [Capture Pipeline](Capture-Pipeline): interfaces, monitor mode, the receive ring, channel hopping, the kernel filter.

**What Trufflerr understands**
- [Packet Processing](Packet-Processing): `PacketInfo`, the live ledger and the protocol decoders.
- [Network Intelligence](Network-Intelligence): devices, DHCP, DNS, ARP, IPv6 and connections.
- [Capture Analysis](Capture-Analysis): session statistics, the Wi-Fi access point survey and per-file reports.

**Data and state**
- [Storage and Data Model](Storage-and-Data-Model): PCAPNG files, the SQLite index, retention.
- [Configuration and Runtime](Configuration-and-Runtime): flags, saved settings, restarts.

**The device**
- [Controller, UI and Hardware](Controller-UI-and-Hardware): the menu tree, rendering, LCD, buttons, backlight.

**Keeping it healthy**
- [Diagnostics and Failure Handling](Diagnostics-and-Failure-Handling): counters, guards and what to check.
- [Testing and Extension Guide](Testing-and-Extension-Guide): tests, fuzzing, and recipes for adding features.

**Setup**
- [Installation](Installation) and [Build for Raspberry Pi ARMv6](Build-for-Raspberry-Pi-ARMv6)

## Project links

- [Source repository](https://github.com/3b1rd/trufflerr) · [README](https://github.com/3b1rd/trufflerr#readme) · [MIT License](https://github.com/3b1rd/trufflerr/blob/main/LICENSE)

Trufflerr is passive: it never transmits, scans or injects. Use it on networks you own or are authorized to monitor.
