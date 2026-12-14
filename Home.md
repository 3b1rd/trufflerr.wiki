# Trufflerr Wiki

![Trufflerr artwork banner](artwork.png)

Trufflerr is a compact, passive Wi-Fi and Ethernet packet-capture appliance written in Go. A Linux device—typically a Raspberry Pi with a small LCD, joystick and three buttons—can capture through a compatible Wi-Fi adapter in monitor mode or from an Ethernet interface, inspect traffic locally, and save recordings as standard PCAPNG files.

Trufflerr can be operated from two interfaces:

- **LCD menu:** standalone controls for capture, live analysis, network history, files, diagnostics and device settings.
- **WebUI:** an authenticated browser workspace served by the device on a selected local IPv4 interface. It provides remote access to the main capture, analysis, file and display controls.

Three design principles shape the code base:

- **The raw frame comes first.** While recording, Trufflerr writes the original frame to PCAPNG before decoding it. Analysis and UI data are derived from the frame and do not replace the recording.
- **Everything is bounded.** Live tables, histories, the SQLite index and the analysis engine have explicit limits, which matters on a single-core Raspberry Pi Zero.
- **Passive by design.** Trufflerr listens to frames delivered by the selected interface. It does not transmit, inject or actively scan for networks.

## How a frame travels through Trufflerr

```text
Wi-Fi / Ethernet interface
        |
   packet socket (Wi-Fi BPF) -> TPACKET_V3 ring
        |
   frame handler
        |
        +-- recording? yes -> PCAPNG writer (original frame)
        |
        '-- decode -> PacketInfo
                      |-- packet ledger       -> Analyzer / Live packets
                      |-- session statistics  -> Analyzer / Session stats
                      |-- Wi-Fi AP inventory  -> Analyzer / Wi-Fi APs
                      '-- network intelligence -> SQLite
                           (recording only)      Devices, DHCP, DNS, ARP,
                                                IPv6, Connections
```

When recording is idle, **Live monitor** can continue feeding the in-memory packet ledger, session statistics and Wi-Fi AP inventory. It does not write PCAPNG, SQLite history or vendor capture indexes.

## Main LCD menu

```text
Capture       Start / pause · save · packet count · source · drop filters
Analyzer      Live monitor · protocol filter · Live packets · Wi-Fi APs · Session stats
Network       Interface filter · Devices · IP Protocols · Connections
Files         PCAP files · By vendor · Last capture · storage usage
Diagnostics   Capture, packet-socket, ring and storage health
WebUI         Local browser server · interface · address · Access PIN
Display       Brightness · color · monochrome · inversion · rotation · splash
System        Restart · exit · power off
```

See [Controller, UI and Hardware](Controller-UI-and-Hardware) for the full menu map and navigation behaviour.

## Pages

**Setup**
- [Installation](Installation)
- [Build for Raspberry Pi ARMv6](Build-for-Raspberry-Pi-ARMv6)

**Capture and analysis**
- [Capture Pipeline](Capture-Pipeline): interfaces, monitor mode, receive ring, channel hopping and kernel filter.
- [Packet Processing](Packet-Processing): `PacketInfo`, protocol decoders and the packet ledger.
- [Capture Analysis](Capture-Analysis): live session statistics, Wi-Fi access-point survey and offline file reports.
- [Network Intelligence](Network-Intelligence): devices, DHCP, DNS, ARP, IPv6 and TCP/UDP conversations.

**Files and internals**
- [Storage and Data Model](Storage-and-Data-Model): PCAPNG, SQLite, OUI lookup and per-vendor indexes.
- [Architecture](Architecture): packages, frame lifecycle, concurrency and memory bounds.
- [Configuration and Runtime](Configuration-and-Runtime): flags, saved preferences and restarts.

**Interfaces and maintenance**
- [Controller, UI and Hardware](Controller-UI-and-Hardware): LCD menu, icons, rendering, buttons and hardware.
- [WebUI](WebUI): enabling the browser interface, login, pages and security notes.
- [Diagnostics and Failure Handling](Diagnostics-and-Failure-Handling): counters, guards and troubleshooting.
- [Testing and Extension Guide](Testing-and-Extension-Guide): automated tests, fuzzing and development recipes.

## Project links

- [Source repository](https://github.com/3b1rd/trufflerr)
- [README](https://github.com/3b1rd/trufflerr#readme)
- [MIT License](https://github.com/3b1rd/trufflerr/blob/main/LICENSE)

Use Trufflerr only on networks and devices you own or are authorized to monitor.
