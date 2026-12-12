# Capture Pipeline

## Interface discovery

`internal/app/iface_setup.go` discovers capture interfaces under `/sys/class/net`.

### Wi-Fi

An interface is treated as wireless when its sysfs directory contains `phy80211`. The discovery code records:

- interface name;
- best-effort driver name, resolved through the device driver's sysfs symlink;
- whether the device is attached through USB;
- interface kind (`wifi`).

USB status is used as a selection preference, not as a requirement. The code sorts discovered interfaces by name.

### Ethernet

Ethernet discovery excludes:

- loopback (`lo`);
- interfaces already identified as Wi-Fi;
- interfaces whose sysfs `type` is not `ARPHRD_ETHER` (value `1`).

Bridges, VLAN interfaces, veth pairs, and USB Ethernet interfaces can therefore be valid capture targets when they expose Ethernet link type.

### Monitor mode

Only Wi-Fi interfaces are passed through monitor-mode setup. `setMonitorMode()` uses standard Linux command-line tools (`ip` and `iw`). This makes mode changes visible through normal system utilities and avoids a direct nl80211 implementation.

Ethernet interfaces are not switched to monitor mode. The application requests socket-level promiscuous membership for Ethernet capture; the interface must still be operational and the network topology must deliver the traffic of interest.

## Packet socket

`Run()` opens a raw packet socket using:

- address family: `AF_PACKET`;
- socket type: `SOCK_RAW`;
- initial protocol: `0`.

After the optional Wi-Fi BPF program is attached, the socket is bound to the selected interface with `ETH_P_ALL`. This requests all link-layer protocols on that interface.

For Ethernet, the application requests promiscuous packet-socket membership. Promiscuous mode does not bypass switched-network forwarding: traffic exchanged only between other switch ports generally requires a configured mirror/SPAN port or a network TAP to reach the capture interface.

## Receive paths

### TPACKET_V3 ring (default)

`internal/app/ring.go` configures `PACKET_VERSION` as `TPACKET_V3`, allocates a packet ring, and memory-maps the ring into the process. The receive loop calls `ring.NextFrame()` to obtain the next packet.

The ring reader tracks the current block, packet offset, and number of packets remaining in the current block. It advances through ready blocks, validates packet offsets and lengths, and retires blocks back to the kernel after consumption.

This path reduces per-packet syscall overhead compared with a `recvfrom` call for every frame. It is the default because the target platform can have constrained CPU resources.

If ring setup fails, startup reports that `-ring=0` can be used to select the fallback path. The current implementation does not silently switch paths after a ring setup failure.

### recvfrom fallback

With `-ring=0`, the application allocates a 65,536-byte buffer and repeatedly calls `unix.Recvfrom`. Each received slice is passed to the same Wi-Fi or Ethernet handler used by the ring path.

This path is useful for isolating ring-specific problems. It is not the default.

## Wi-Fi channel hopping

For Wi-Fi capture, the controller starts `hopLoop()` in a background goroutine. It cycles through the configured channel list and invokes `iw` to set the interface channel, waiting for the configured dwell duration between channel changes.

The default channel list is `1,6,11`, and the default dwell time is `300ms`. The actual usable channels and bands depend on the adapter, driver, regulatory domain, and supplied channel list.

Ethernet capture does not run the channel hopper.

Channel hopping is time-sliced observation: the radio is not listening on every channel simultaneously. Frames transmitted on other channels while the adapter is elsewhere are not received.

## Kernel classic BPF

`internal/app/bpf_filter.go` assembles a classic BPF program and attaches it to the packet socket with `SO_ATTACH_FILTER`.

The filter operates on radiotap-prefixed monitor-mode frames. It:

1. checks the radiotap version;
2. reads and validates the radiotap header length;
3. verifies the 802.11 portion is long enough for configured minimum-length handling;
4. examines the first 802.11 Frame Control byte;
5. rejects selected frame subtypes;
6. accepts remaining frames with the configured snap length.

The radiotap length is a little-endian 16-bit field. Because classic BPF load operations are big-endian, the implementation reconstructs the value byte by byte before using it as an indirect offset.

The configurable drop classes include ACK, RTS, CTS, Block-Ack, Block-Ack-Request, Null Data, and QoS Null. `-minlen` controls the minimum 802.11 portion length. The default configuration drops the listed control/keepalive classes and uses a 24-byte minimum.

The filter is not attached to Ethernet capture. Its assumptions about radiotap and 802.11 headers do not apply to ordinary Ethernet frames.

A socket-level filter can be replaced while attached, which allows the controller to update filter settings without restarting capture.

## Wi-Fi frame parsing

The Wi-Fi handler parses radiotap metadata before decoding the 802.11 frame. Radiotap fields have alignment requirements relative to the beginning of the radiotap header. The parser uses field-specific natural alignment rather than assuming a fixed alignment cap.

The handler extracts metadata such as:

- radiotap header length;
- received signal strength when present;
- channel information when present;
- 802.11 frame type/subtype and addresses;
- SSID information from relevant management frames.

The decoder is intentionally conservative. Missing optional radiotap fields should not be treated as malformed packet data.

## Ethernet frame parsing

The Ethernet handler preserves the complete received frame and performs best-effort classification of supported protocols. The decoder handles Ethernet II, VLAN tags, ARP, IPv4, IPv6, TCP, UDP, EAPOL, LLDP, PPPoE, and selected control protocols.

Ethernet decoding includes IPv6 extension-header traversal and Neighbor Discovery-related parsing. DNS and DHCP details are decoded by protocol-specific helpers.

## Capture start and stop

The socket receive loop is active independently of recording state. Trufflerr starts idle. The operator explicitly starts capture from the LCD menu or the supported key action.

When capture is stopped, packets may still be decoded for live UI and network-intelligence features, but they are not appended to the active PCAPNG recording.

## PCAPNG link types

The writer chooses a link type based on the selected interface:

| Capture source | PCAPNG link type |
|---|---|
| Wi-Fi monitor mode | `LINKTYPE_IEEE802_11_RADIOTAP` (`127`) |
| Ethernet | `LINKTYPE_ETHERNET` (`1`) |

The link type is written in the Interface Description Block. It tells offline analyzers how to interpret the packet bytes.
