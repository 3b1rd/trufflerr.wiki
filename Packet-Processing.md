# Packet Processing

Between the raw frame and anything you see on screen sits `PacketInfo`, a compact best-effort decode produced once per frame.

## PacketInfo

Defined in `packet_info.go`. Besides timestamp, length, RSSI and channel it carries:

- **Link layer**: frame description (`MGMT BEACON`, `DATA/ENC`, `ETH VLAN`...), source/destination MAC, VLAN ID.
- **Network and transport**: IPs, ports, transport protocol, TCP flags.
- **Protocol fields**: DNS (ID, domain, type, response code, answers), DHCPv4 (message, client MAC/IP, requested IP, server, hostname, lease), DHCPv6 (message, DUIDs, client MAC, hostname, address, transaction), ICMPv6 and neighbor-discovery targets, ARP operation and addresses.
- **Preview**: the first bytes in hex and ASCII for the packet-detail screen.

`protocol` is the single label used by filters and statistics (`TCP`, `DNS`, `ARP`, `EAPOL`, `ENCRYPTED`...). Frames that cannot be decoded keep a generic label; they are never discarded.

## Where decoding lives

| Layer | File |
|---|---|
| Radiotap, 802.11 management/data, Ethernet, IP, transport, ARP, ICMPv6, DHCPv6 | `packet_info.go` |
| DNS and DHCPv4 payloads | `protocol_decode.go` |
| EAPOL key-message observation | `eapol.go` |
| Beacon and probe parsing, RSN/WPA elements, AP table | `wifi_inventory.go` |

Every decoder checks lengths before reading. Wi-Fi data frames whose protected bit is set are labelled `ENCRYPTED`; Trufflerr never decrypts traffic.

## The packet ledger

`livePacketLedger` feeds the **Analyzer** menu. It keeps a counter and a latest packet for each protocol filter (`ALL`, `TCP`, `UDP`, `DNS`, `HTTP`, `ICMP`, `ICMPv6`, `ARP`, `EAPOL`, `LLDP`, `DHCP`, `DHCPv6`, `NTP`) and a history of the last 32 packets. It is reset when a new capture starts, so the Analyzer always describes the current session of recording or listening.

## Fan-out

After decoding, one `PacketInfo` is offered to several consumers, each with its own purpose and bounds:

| Consumer | Feeds | Persistent? |
|---|---|---|
| Packet ledger | Analyzer: protocol filter, latest packet, packet list | No |
| Session statistics | Analyzer → Session stats | No |
| Wi-Fi inventory | Network → Wi-Fi APs and the Wi-Fi overview | No |
| Network intelligence | Devices, DHCP, DNS, ARP, IPv6, Connections | Yes (SQLite), recording only |

## EAPOL observation

`eapol.go` parses EAPOL-Key frames and tracks the four-way handshake sequence for each access point and station pair: message number, replay counter, nonce, and whether a MIC is present. The SSID is attached when a beacon for that BSSID has been seen. It is purely observational; Trufflerr does not transmit or authenticate.

## Extending the decoders

New protocol labels belong at the narrowest layer that can decode them: framing in `packet_info.go`, DNS/DHCP payloads in `protocol_decode.go`, cross-packet state in `network_intel.go`, persistence in `storage`. See the [Testing and Extension Guide](Testing-and-Extension-Guide).
