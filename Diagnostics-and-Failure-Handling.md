# Diagnostics and Failure Handling

## Diagnostics counters

`internal/app/diagnostics.go` tracks capture health using atomic counters and flags. The diagnostic snapshot includes:

| Metric | Meaning |
|---|---|
| Kernel packets | Packet-socket packet count reported by the kernel |
| Kernel drops | Packets dropped by the packet socket/kernel receive path |
| Kernel queue freezes | TPACKET_V3 queue/block freeze count when available |
| Frames received | Frames delivered to the application receive handler |
| Packets saved | Packets successfully written to PCAPNG |
| Write errors | PCAPNG write failures |
| Write failed | Whether a capture write failure has occurred |
| Malformed frames | Invalid ring-frame metadata/length observations |
| Rollovers | Number of PCAPNG file rotations |
| Current file bytes | Current PCAPNG writer size |
| Free disk bytes | Latest available storage measurement |
| Storage low | Whether free space is below the configured minimum |

Kernel packet statistics are read with `PACKET_STATISTICS`. The stats structure is 8 bytes for packet/drop counters and can include a third 32-bit freeze counter for TPACKET_V3.

The statistics ticker polls once per second. Storage availability is refreshed every two seconds.

## Distinguishing receive and save counts

The counters describe different stages of the pipeline:

- kernel packets are reported by the socket;
- frames received are delivered to the application;
- packets saved are written to the current PCAPNG file.

These values are not expected to be identical. A Wi-Fi BPF filter can reject packets in the kernel, malformed ring metadata can prevent a frame from being handled, and capture can be stopped while live reception continues.

## Storage pressure

The free-space guard uses `statfs` and the configured `-min-free-mib` threshold.

When free space falls below the threshold, capture is paused and `StorageLow` is exposed in diagnostics. This is a protective pause, not necessarily a file-write error. Once space becomes available, the low-space condition can clear and capture can be started again by the operator.

Setting `-min-free-mib=0` disables this guard.

## PCAPNG write failure

A write error increments the write-error counter, marks the capture as failed, and stops capture. This state is kept separate from low storage so the UI can distinguish a disk-capacity guard from a failed writer.

After resolving the underlying problem, the operator can save/close the current file and start a fresh capture file. Tests cover recovery through a new capture file after a write failure.

## Ring errors

The TPACKET_V3 reader validates packet offsets and lengths before returning frame bytes. Invalid metadata is counted as malformed ring frames. If the ring cannot be configured at startup, use `-ring=0` to isolate the issue with the recvfrom path.

The fallback path is a diagnostic alternative; it does not change the on-wire capture format or the protocol decoders.

## Shutdown

SIGINT and SIGTERM trigger an orderly shutdown path. The application stops periodic maintenance, stops recording, closes the active PCAPNG file, flushes vendor indexes, closes the SQLite index, and then exits.

If the application is terminated forcibly, buffered file data and final index metadata may not be flushed. Prefer a normal service stop or Ctrl+C.

## Practical troubleshooting map

| Symptom | First places to inspect |
|---|---|
| No Wi-Fi interface listed | `/sys/class/net`, `phy80211`, driver support, `iface_setup.go` |
| Monitor-mode setup fails | `ip`/`iw` availability, driver capabilities, permissions |
| No frames on Wi-Fi | monitor mode, regulatory domain, channel list, dwell time, adapter/driver support |
| Ethernet sees only local traffic | switch topology, SPAN/mirror configuration, TAP, interface link state |
| High kernel drops | packet rate, CPU pressure, ring path, BPF filter, adapter/driver |
| Ring setup fails | kernel packet mmap support; compare with `-ring=0` |
| PCAPNG file stops growing | capture state, disk-space guard, write-error diagnostics |
| LCD unavailable | SPI, GPIO access, device nodes, overlay/PWM setup; try `-lcd=0` |
| Wrong packet labels | inspect raw PCAPNG in an external analyzer; decoder coverage is best-effort |

## Operational caveat

Capture completeness depends on the radio/driver, selected channel, interface placement, kernel buffering, CPU load, and storage performance. The diagnostics are intended to expose several loss/failure points; they cannot prove that every frame transmitted on a network was observed.
