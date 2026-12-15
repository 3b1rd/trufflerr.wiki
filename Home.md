# Trufflerr Wiki

![Trufflerr artwork banner](artwork.png)

Trufflerr is a compact, passive Wi-Fi and Ethernet packet-capture appliance written in Go. A Linux device—typically a Raspberry Pi with a small LCD, joystick and three buttons—can capture through a compatible Wi-Fi adapter in monitor mode or from an Ethernet interface, inspect traffic locally, and save recordings as standard PCAPNG files. With a compatible USB GPS receiver, Trufflerr can also associate location information with recorded Wi-Fi observations.

Trufflerr can be operated from two interfaces:

- **LCD menu:** standalone controls for capture, live analysis, network history, GPS, files and device management.
- **WebUI:** an authenticated browser workspace served by the device on a selected local IPv4 interface. It provides remote access to capture, analysis, network intelligence, GPS observations, files, display settings and system controls.

Three design principles shape the code base:

- **The raw frame comes first.** While recording, Trufflerr writes the original frame to PCAPNG before decoding it. GPS coordinates are associated metadata; they do not modify captured frames.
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

USB GPS receiver -> NMEA parser -> position/status
                                |-- LCD / WebUI GPS views
                                '-- optional geotag metadata for observations
```

When recording is idle, **Live monitor** can continue feeding the in-memory packet ledger, session statistics and Wi-Fi AP inventory. It does not write PCAPNG, SQLite history or vendor capture indexes. GPS status can still be viewed independently; location metadata is associated with observations when GPS and geotagging are enabled and a usable fix is available.

## Main LCD menu

```text
Capture       Start / pause · save · packet count · source · drop filters
Analyzer      Live monitor · protocol filter · Live packets · Wi-Fi APs · Session stats
Network       Interface filter · Devices · IP Protocols · Connections
GPS           Receiver status · coordinates · altitude · speed · geotagging
Files         PCAP files · By vendor · Last capture · storage usage
Management    WebUI · Diagnostics · Display · System
```

See [Controller, UI and Hardware](Controller-UI-and-Hardware) for the full menu map and navigation behaviour, and [GPS and Geotagging](GPS-and-Geotagging) for receiver setup and location data.

## Pages

**Setup**
- [Installation](Installation)
- [Build for Raspberry Pi ARMv6](Build-for-Raspberry-Pi-ARMv6)

**Capture and analysis**
- [Capture Pipeline](Capture-Pipeline): interfaces, monitor mode, receive ring, channel hopping and kernel filter.
- [Packet Processing](Packet-Processing): `PacketInfo`, protocol decoders and the packet ledger.
- [Capture Analysis](Capture-Analysis): live session statistics, Wi-Fi access-point survey and offline file reports.
- [Network Intelligence](Network-Intelligence): devices, DHCP, DNS, ARP, IPv6 and TCP/UDP conversations.
- [GPS and Geotagging](GPS-and-Geotagging): USB GPS receivers, position status, observation metadata and map view.

**Files and internals**
- [Storage and Data Model](Storage-and-Data-Model): PCAPNG, SQLite, GPS metadata, OUI lookup and per-vendor indexes.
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

Use Trufflerr only on networks and devices you own or are authorized to monitor. Treat recorded location data as sensitive information and store or share it accordingly.
