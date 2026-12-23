# Network Intelligence

Network Intelligence turns packets observed during recording into persistent device and protocol history: devices, DHCP leases, DNS activity, ARP mappings, IPv6 neighbour observations and TCP/UDP conversations. Records are stored in SQLite, so this history survives application restarts. Open **Network** on the LCD.

```text
Network
├── Interface filter    scopes every list below to one interface
├── Devices             one row per MAC
├── IP Protocols
│   ├── DHCP
│   ├── DNS
│   ├── ARP
│   └── IPv6
└── Connections         TCP/UDP conversations
```

The interface filter changes only what is listed; it does not change capture or PCAPNG. Each LCD list shows at most 100 rows, and folder counts use the same cap (`100+`). The browser Network page exposes the same record categories with an interface filter and manual refresh.

The Wi-Fi access-point survey is not part of this menu: it lives under **Analyzer → Wi-Fi APs**. It is an in-memory live view described in [Capture Analysis](Capture-Analysis). When GPS and geotagging are enabled, location metadata can be associated with Wi-Fi observations during recording; see [GPS and Geotagging](GPS-and-Geotagging).

## Devices and OUI vendor lookup

A device is keyed by MAC address and combines what Wi-Fi and Ethernet frames reveal: last IP, vendor, hostname learned from DHCP, interface, sighting count, and first/last seen. Rows show the MAC to keep the list readable; open a row for the details. A device first observed in the current session shows `NEW` for one minute, even if it has older history.

Vendor names come from the embedded OUI table in `internal/storage/oui.go`. The table is generated from Wireshark's `manuf` database and contains MA-L (24-bit /24) assignments. Trufflerr looks up the first three MAC bytes; locally administered and randomized addresses deliberately have no vendor match. An address that is not present in the embedded table also remains unresolved rather than being guessed.

## DHCP

DHCPv4 messages are decoded into type, client hardware address, assigned and requested address (kept separate), server identifier, hostname and lease time. DHCPv6 messages contribute client identity and addresses through the **IPv6** view. A DHCP-assigned address updates the device record even without a hostname.

## DNS

Queries and responses on UDP 53, mDNS 5353 and LLMNR 5355, plus whole DNS messages in TCP 53 segments, are matched through a pending-query index keyed by interface, client, server, transaction ID, domain and type. A matched pair yields answers (A, AAAA, CNAME, PTR, SRV, TXT), response code and response time. Unanswered entries are pruned; answer-only mDNS announcements are listed too. Encrypted DNS is not visible, and DNS-over-TCP is not reassembled across segments.

## ARP

Sender IP-to-MAC mappings are stored per interface. When the MAC for an IP changes, the entry shows `MAC CHANGED` with the previous MAC. That is an observation: DHCP reassignment, failover and proxy ARP can produce the same pattern.

## IPv6

Neighbor Discovery messages and their link-layer address options, plus DHCPv6 identities, are recorded as observations with kind, address, MAC, detail, interface, count and first/last seen.

## Connections

TCP and UDP packets are grouped by protocol, endpoint pair and interface, with packets and bytes in each direction. TCP labels (`SYN`, `SYN-ACK`, `EST`, `FIN`, `RST`, `ACTIVE`) are direction-aware inferences from flags: a connection is labelled `EST` only after the reverse direction of the handshake was seen. This is not a full TCP state machine or stream reassembly. Evicted live conversations are written to SQLite as deltas so totals survive.

## Match the right history to the question

The interface filter limits the records shown in Network. To change the actual capture source, use **Capture → Source**. For observations tied to a position, see [GPS](GPS-and-Geotagging). A device can appear in the live analyzer before it appears in the persistent tables. The [Plugins](Plugins) WiGLE action is a separate, optional external lookup.

## Retention and visibility

Devices, DHCP, DNS, ARP, IPv6 and conversation tables are pruned to the latest 5,000 rows per category. PCAPNG files are never pruned by this process.

Network Intelligence is **recording-only**. Idle Live monitor updates the packet ledger, session statistics and Wi-Fi AP inventory and [Security](Security) counters in memory, but it does not create persistent Network records. See [Capture Analysis](Capture-Analysis) for the difference between live analysis and persistent network history.
