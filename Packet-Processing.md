# Packet Processing and Network Intelligence

## Two levels of analysis

Trufflerr keeps packet-level analysis separate from higher-level network intelligence.

### Packet ledger

`internal/app/packet_info.go` decodes each captured frame into a `PacketInfo` record. The record includes fields such as:

- capture timestamp;
- frame length;
- RSSI and channel when available;
- frame/protocol classification;
- source and destination addresses;
- ports and selected decoded fields;
- VLAN information where applicable.

The live packet ledger maintains protocol counters, latest packet information, and a bounded recent history for the on-device analyzer. It is intended for responsive UI views, not as a durable packet database.

### Network intelligence

`internal/app/network_intel.go` maintains derived state about observed devices and network activity. It consumes decoded observations and maintains live structures for:

- devices;
- DHCP leases;
- DNS queries and responses;
- ARP observations;
- IPv6 observations;
- TCP/UDP conversations.

The live structures are periodically flushed to the storage package. The UI reads these records through the network view helpers in `network_ui.go`.

## Device observations

A device can be identified by its MAC address. Observations can update:

- vendor (from the local OUI database);
- last observed IP address;
- hostname when learned from supported protocol messages;
- interface on which it was observed;
- first-seen and last-seen timestamps;
- sighting count.

Device records are bounded in live memory. When records are evicted from live state, the application persists the relevant accumulated information.

MAC vendor lookup is best-effort. Locally administered MAC addresses are distinguished by the OUI helper; not every MAC address maps to a public vendor prefix.

## DHCP

DHCPv4 and DHCPv6 decoders extract relevant lease and identity fields. The DHCP lease record includes client MAC/IP, requested IP, server IP, hostname, message type, lease duration, interface, and observation timestamps where available.

A DHCP-assigned address can update the associated device record even when the DHCP message does not provide a hostname.

The parser validates packet bounds and option lengths before reading values. Malformed or truncated options should not be assumed to provide reliable identity information.

## DNS correlation

DNS queries and responses are tracked separately and correlated using a pending-query index. The correlation key includes query identity information such as the DNS transaction ID, client/server context, domain, and query type.

A completed response can add answer data and response status to the corresponding query record. Pending entries are pruned to prevent unbounded growth when responses are absent.

DNS over UDP and DNS over TCP are recognized by the protocol logic. The packet decoder also accounts for mDNS responses that may not contain a conventional question section.

## ARP

ARP observations record the IP-to-MAC mapping and can track changes to a previously observed mapping. A changed mapping is represented as a conflict/change observation in the ARP record model.

ARP data is an observation of what appeared on the capture interface. It is not proof of malicious activity: legitimate address changes, failover, proxy ARP, virtualized networks, and duplicate-address configuration can all produce changes.

## IPv6 Neighbor Discovery

The IPv6 decoder recognizes selected Neighbor Discovery messages and link-layer address options. It also handles DHCPv6 records and extracts client identity/address information from supported option structures.

The live IPv6 record contains the observation kind, address, MAC, detail, interface, count, and first/last-seen timestamps.

## Conversations

`observeConversation()` groups transport traffic into endpoint pairs and tracks directional packet and byte totals. Conversation records retain protocol, endpoints, interface, packets in both directions, bytes in both directions, and timestamps.

TCP state tracking is direction-aware. The implementation requires the reverse direction of the handshake to be observed before treating the connection as established; a one-way SYN alone is not sufficient.

Conversations are bounded in live memory. Evicted conversation deltas are persisted so that live state remains manageable.

## EAPOL handshake observations

`internal/app/eapol.go` parses EAPOL-Key traffic and tracks the four-way handshake message sequence for a BSSID/station pair. It records message number, replay counter, nonce, MIC presence, and MIC bytes for recognized messages.

SSID information is associated opportunistically when a beacon for the BSSID has been observed. The code tracks whether a state has already produced its notification to avoid repeated output.

This is passive protocol observation. It does not transmit authentication frames or attempt to authenticate to an access point.

## What the analyzers do not do

Decoded protocol labels and network records are best-effort summaries. They do not modify the PCAPNG data. Unsupported protocols remain available in the raw capture even if the LCD does not provide a specialized decoder for them.

A missing field in the UI does not necessarily mean the field was absent on the wire; it may be unavailable because the relevant packet was truncated, the decoder does not implement that option, or the capture interface did not observe the corresponding exchange.
