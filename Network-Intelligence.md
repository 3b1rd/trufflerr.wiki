# Network Intelligence

Trufflerr v0.0.0.4 adds passive network summaries alongside the original Wi-Fi and Ethernet packet capture. Open **Network** from the LCD menu. Its views are grouped into **Overview**, **Devices**, **IP & Ethernet** (DHCP, DNS, and ARP), **Traffic** (Connections), and **Radio**. The interface filter applies to the device, DHCP, DNS, ARP, and Connections lists; it does not change the capture interface or remove packets from PCAPNG.

## Devices

The Device Explorer combines MAC/IP observations from visible Wi-Fi and Ethernet frames. To keep the LCD list readable, each row displays only the MAC address. Select a row to open its details. A device record can include:

- MAC address and last observed IP address.
- Vendor name from the embedded OUI table.
- Hostname learned from DHCPv4 when available.
- Interface, sighting count, and first/last seen timestamps.

Devices first observed in the current capture session show a `NEW` status in their details for one minute, even when the device has older history in SQLite. The OUI table is based on MA-L (24-bit) assignments from the Wireshark `manuf` data. Locally administered and randomized MAC addresses intentionally do not resolve to a vendor.

## DHCP

The DHCP view decodes DHCPv4 message types and common options, including client hardware address, assigned/current address, requested address as a separate field, server identifier, hostname, and lease duration. It is a passive view of messages observed on the selected interface; it is not a DHCP server and does not request or renew leases. DHCPv6 is not decoded in this release.

## DNS

The DNS view parses visible DNS messages on UDP ports 53, 5353 (mDNS), and 5355 (LLMNR), plus complete length-prefixed DNS messages available in TCP port 53 segments. It displays the client, server, queried domain, query type, response code, visible A/AAAA/CNAME/PTR/SRV/TXT answers, and response time when a matching request and response are both observed. mDNS answer-only announcements with no question section are also listed when an answer record is present.

DNS-over-HTTPS, DNS-over-TLS, and other encrypted DNS traffic are not decoded. DNS-over-TCP stream reassembly is not implemented, so a DNS message split across multiple TCP segments may not be parsed. Queries and responses can appear separately when one side was not captured, the capture began mid-transaction, or the response arrived after the in-memory correlation window.

## ARP

The ARP view records observed IPv4-to-MAC sender mappings. If the MAC associated with an IP changes on the same interface, the entry is marked `MAC CHANGED` and the previous MAC is shown. Address changes can be legitimate (for example, DHCP reassignment, proxy ARP, or roaming); the indicator is an observation, not an intrusion verdict.

## Connections

The Connections view groups visible TCP and UDP packets by protocol, endpoint pair, and interface. It shows packets and captured bytes in both directions and keeps aggregate observations in SQLite across application restarts.

TCP state labels (`SYN`, `SYN-ACK`, `EST`, `FIN`, `RST`, or `ACTIVE`) are best-effort inferences from packet flags. They are not a complete TCP state machine, retransmission analyzer, or TCP stream reassembly feature. Counters represent frames observed by Trufflerr, not necessarily every packet exchanged between the two endpoints.

## History retention

The searchable device, DHCP, DNS, ARP, and conversation tables are periodically pruned to the latest 5,000 records per category. This keeps the SQLite metadata index bounded on long-running devices. The original PCAPNG captures are not pruned or modified by this process.

## Capture and visibility limits

- Raw captured frames are written to PCAPNG before protocol parsing. Network analysis does not filter or modify the capture file.
- Wi-Fi monitor-mode visibility depends on the adapter, driver, channel, and whether traffic is encrypted. Trufflerr does not decrypt protected Wi-Fi payloads.
- Ethernet promiscuous mode does not bypass a switch. Use an authorized SPAN/mirror port or network TAP to observe other hosts' switched unicast traffic.
- Only interfaces and packets visible to the selected capture socket can contribute observations.
- The network views are passive. Trufflerr does not perform active scanning, ARP spoofing, DHCP interference, packet injection, or connection probes.
