# Capture Pipeline

How a frame gets from the radio or the wire into Trufflerr.

## Choosing an interface

`iface_setup.go` scans `/sys/class/net`:

- **Wi-Fi**: an interface with a `phy80211` directory. Trufflerr records its driver and whether it hangs off USB, and prefers a USB adapter as the default suggestion (not a requirement).
- **Ethernet**: everything else whose sysfs `type` is `1` (`ARPHRD_ETHER`), excluding loopback. Bridges, VLAN interfaces, veth pairs and USB NICs therefore qualify.

`-iface` skips the selector; otherwise the selector uses a Wi-Fi-first automatic default. See [startup selection](Configuration-and-Runtime) for timeouts and the one-shot restart exception. `-mode` narrows the candidates to `wifi` or `ethernet`.

## Monitor mode

For Wi-Fi, `setMonitorMode()` runs `ip` and `iw` to put the adapter into monitor mode, so the change is visible with ordinary tools. Ethernet is not reconfigured; Trufflerr asks the kernel for promiscuous membership on its own socket, which disappears when the socket closes and leaves the interface flags untouched.

## The packet socket

`Run()` opens `AF_PACKET`/`SOCK_RAW` with protocol 0, attaches the Wi-Fi filter, and only then binds with `ETH_P_ALL`. Because the socket receives nothing before `bind()`, no unfiltered frame can slip in ahead of the filter.

## Receive paths

**TPACKET_V3 ring (default).** `ring.go` configures a memory-mapped ring and `ring.NextFrame()` walks blocks and packets. Every block status, packet offset and length is validated before a slice is returned; inconsistent metadata is counted as *malformed* rather than trusted. Blocks are handed back to the kernel after use. This removes the per-packet syscall that would otherwise dominate on an ARMv6 core.

**`recvfrom` fallback (`-ring=0`).** A 64 KiB buffer and one syscall per frame, feeding the same handlers. It exists to separate ring problems from decoder problems. Trufflerr does not switch to it automatically; a ring setup failure stops startup with a hint to use `-ring=0`.

## Channel hopping

For Wi-Fi the controller runs `hopLoop()`, calling `iw` to move through the channel list every dwell period (defaults: channels `1,6,11`, `300ms`). The list and dwell come from flags or saved settings and can be edited from **Capture → Source**. The hopper's last channel is only a fallback label: each frame's real channel comes from its radiotap header.

## Kernel filter (Wi-Fi only)

`bpf_filter.go` assembles a classic BPF program in Go and attaches it with `SO_ATTACH_FILTER`. It

1. checks the radiotap version and reads the little-endian header length byte by byte (classic BPF loads are big-endian);
2. checks the 802.11 part is at least `-minlen` bytes (default 24);
3. inspects the Frame Control byte and rejects the chosen classes: ACK, RTS, CTS, Block-Ack, Block-Ack-Request, Null Data, QoS Null (`-drop`, default `ack,rts,cts,blockack,null`);
4. accepts everything else at the configured snap length.

A socket filter can be replaced while attached, so **Capture → Drop filters** applies instantly without restarting. The program assumes radiotap + 802.11 and is never attached to Ethernet.

## Decoding at the handler

The Wi-Fi handler reads RSSI and the channel frequency from the radiotap header (honouring each field's own alignment), then decodes the 802.11 frame. The Ethernet handler decodes Ethernet II, VLAN stacks, ARP, IPv4/IPv6 (with extension headers), TCP/UDP, EAPOL, LLDP, PPPoE and MPLS. Optional radiotap fields that are missing are normal, not errors. See [Packet Processing](Packet-Processing).

## Recording versus listening

The socket is read continuously. **Start** opens a file, **Pause** leaves it open, **Resume** continues it and **Save** closes it. When idle or paused, Live monitor can still update the packet ledger, session statistics, AP inventory and [Security](Security) in memory. It does not append GPS samples or recorded observations. See [Capture Analysis](Capture-Analysis).

The periodic write path checks both buffered writes and disk synchronization. A failed PCAPNG flush stops recording and raises a write error. Low space triggers a separate pause. See [Diagnostics](Diagnostics-and-Failure-Handling).

| Source | PCAPNG link type |
|---|---|
| Wi-Fi monitor mode | 127 (`LINKTYPE_IEEE802_11_RADIOTAP`) |
| Ethernet | 1 (`LINKTYPE_ETHERNET`) |

## What Trufflerr can see

Only what its socket receives: on Wi-Fi, the frames on the channel the radio is currently on (hopping is time-sliced); on Ethernet, the traffic the port is delivered, so other hosts' unicast on a switch requires a mirror port or TAP.
