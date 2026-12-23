# Packet Processing

`PacketInfo` carries a compact decode for the analyzer and protocol views. The Wi-Fi inventory and security monitor also inspect 802.11 frames directly.

## PacketInfo

Defined in `packet_info.go`. Besides timestamp, length, RSSI and channel it carries:

- **Link layer:** frame description (`MGMT BEACON`, `DATA/ENC`, `ETH VLAN`...), source/destination MAC and VLAN ID.
- **Network and transport:** IP addresses, ports, transport protocol and TCP flags.
- **Protocol fields:** DNS (ID, domain, type, response code, answers), DHCPv4 (message, client MAC/IP, requested IP, server, hostname, lease), DHCPv6 (message, DUIDs, client MAC, hostname, address, transaction), ICMPv6 and neighbor-discovery targets, and ARP operation and addresses.
- **Preview:** the first bytes in hex and ASCII for packet-detail views.

`protocol` is the single label used by filters and statistics (`TCP`, `DNS`, `ARP`, `EAPOL`, `ENCRYPTED`...). Frames that cannot be decoded keep a generic label; they are not discarded from the raw recording.

## Where decoding lives

| Layer | File |
|---|---|
| Radiotap, 802.11 management/data, Ethernet, IP, transport, ARP, ICMPv6, DHCPv6 | `packet_info.go` |
| DNS and DHCPv4 payloads | `protocol_decode.go` |
| EAPOL key-message observation | `eapol.go` |
| Beacon and probe parsing, RSN/WPA elements, AP table | `wifi_inventory.go` |

Every decoder checks lengths before reading. Wi-Fi data frames whose protected bit is set are labelled `ENCRYPTED`; Trufflerr does not decrypt traffic.

## The packet ledger

`livePacketLedger` feeds **Analyzer → Live packets** and the WebUI Analyzer. It keeps counters and the latest packet for each protocol filter (`ALL`, `TCP`, `UDP`, `DNS`, `HTTP`, `ICMP`, `ICMPv6`, `ARP`, `EAPOL`, `LLDP`, `DHCP`, `DHCPv6`, `NTP`) plus a recent history of up to 32 packets. The LCD shows the latest packet and up to eight recent matches for the selected filter. It is reset when a new capture starts or when the browser resets the session. The LCD reset leaves the ledger intact. See [Capture Analysis](Capture-Analysis).

## Fan-out

The frame handler distributes decoded information and management-frame observations to these views.

| Consumer | Feeds | Persistent? |
|---|---|---|
| Packet ledger | Analyzer → Live packets; WebUI Analyzer | No |
| Session statistics | Analyzer → Session stats; WebUI Analyzer | No |
| Wi-Fi inventory | Analyzer → Wi-Fi APs; WebUI Analyzer | No |
| Wi-Fi management frames and AP profiles | [Security](Security) | No |
| GPS-tagged beacon and probe response sightings | GPS map | SQLite during recording with a usable fix and geotagging enabled |
| Network intelligence | Network → Devices, DHCP, DNS, ARP, IPv6, Connections | Yes (SQLite), recording only |
| Vendor capture index | Files → By vendor | Yes (`by-vendor/*.conf`), recording only |

The AP inventory and session analysis can also be updated while idle when Live monitor is enabled. Network Intelligence and per-vendor capture indexes are updated only during recording.

## EAPOL observation

`eapol.go` parses EAPOL-Key frames and tracks the four-way handshake sequence for each access-point and station pair: message number, replay counter, nonce, and whether a MIC is present. The SSID is attached when a beacon for that BSSID has been seen. This is observational; Trufflerr does not transmit or authenticate.

## Extending the decoders

Add protocol labels at the narrowest layer that can decode them: framing and `PacketInfo` fields in `packet_info.go`, DNS/DHCP payloads in `protocol_decode.go`, cross-packet state in `network_intel.go`, and persistence in `internal/storage`. See the [Testing and Extension Guide](Testing-and-Extension-Guide).
