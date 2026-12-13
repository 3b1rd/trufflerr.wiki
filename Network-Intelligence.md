# Network Intelligence

Network intelligence turns individual packets into *things that persist*: devices, leases, DNS lookups, ARP mappings, IPv6 neighbours and connections. It is fed while recording and stored in SQLite, so the history survives restarts. Open **Network** on the LCD.

```text
Network
├── Interface filter    scope every list below to one interface
├── Overview            Wi-Fi: access point summary · Ethernet: last packet
├── Wi-Fi APs           live access point survey (see Capture Analysis)
├── Devices             one row per MAC
├── IP Protocols
│   ├── DHCP
│   ├── DNS
│   ├── ARP
│   └── IPv6
└── Connections         TCP/UDP conversations
```

The interface filter only changes what is listed; it does not touch capture or PCAPNG. Each list shows at most 100 rows, and folder counts use the same cap (`100+`).

## Devices

A device is keyed by MAC address and merges what Wi-Fi and Ethernet frames reveal: last IP, vendor from the embedded OUI table (MA-L, from Wireshark's `manuf`), hostname learned from DHCP, interface, sighting count and first/last seen. Rows show only the MAC to keep the list readable; open a row for details. A device first observed in the current session shows `NEW` for one minute even if it has older history. Randomized and locally administered MACs deliberately have no vendor.

## DHCP

DHCPv4 messages are decoded into type, client hardware address, assigned and requested address (kept separate), server identifier, hostname and lease time. DHCPv6 messages contribute client identity and addresses through the **IPv6** view. A DHCP-assigned address updates the device record even without a hostname.

## DNS

Queries and responses on UDP 53, mDNS 5353 and LLMNR 5355, plus whole DNS messages in TCP 53 segments, are matched through a pending-query index keyed by interface, client, server, transaction ID, domain and type. A matched pair yields answers (A, AAAA, CNAME, PTR, SRV, TXT), response code and response time. Unanswered entries are pruned; answer-only mDNS announcements are listed too. Encrypted DNS is not visible and DNS-over-TCP is not reassembled across segments.

## ARP

Sender IP-to-MAC mappings are stored per interface. When the MAC for an IP changes, the entry shows `MAC CHANGED` with the previous MAC. That is an observation: DHCP reassignment, failover and proxy ARP produce the same pattern.

## IPv6

Neighbor Discovery messages and their link-layer address options, plus DHCPv6 identities, are recorded as observations with kind, address, MAC, detail, interface, count and first/last seen.

## Connections

TCP and UDP packets are grouped by protocol, endpoint pair and interface, with packets and bytes in each direction. TCP labels (`SYN`, `SYN-ACK`, `EST`, `FIN`, `RST`, `ACTIVE`) are direction-aware inferences from flags: a connection is `EST` only after the reverse direction of the handshake was seen. This is not a full TCP state machine or stream reassembly. Evicted live conversations are written to SQLite as deltas so totals survive.

## Retention

Devices, DHCP, DNS, ARP, IPv6 and conversation tables are pruned to the latest 5,000 rows per category. PCAPNG files are never pruned by this process.

## How it relates to the rest

- Network intelligence is **recording-only**; the idle views (Session stats, Wi-Fi APs) are separate in-memory structures described in [Capture Analysis](Capture-Analysis).
- Storage details are in [Storage and Data Model](Storage-and-Data-Model).
