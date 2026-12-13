# Diagnostics and Failure Handling

Trufflerr tracks several stages of its own pipeline so you can tell *where* frames were lost. Open **Diagnostics** on the LCD (`diagnostics.go`).

## Counters

| Metric | Stage |
|---|---|
| Kernel packets | Seen by the packet socket |
| Kernel drops | Dropped by the kernel before Trufflerr read them |
| Queue freezes | TPACKET_V3 queue freezes reported by the kernel |
| Frames received | Delivered to the handler |
| Packets saved | Written to PCAPNG |
| Write errors / Write failed | PCAPNG write failures |
| Malformed frames | Ring metadata rejected by validation |
| Rollovers | PCAPNG segments started |
| Current file bytes | Size of the active segment |
| Free disk / Storage low | Latest free space and guard state |

These counters are expected to differ. Kernel packets exceed saved packets whenever recording is off, the Wi-Fi filter rejects frames, or malformed metadata is skipped. The statistics ticker polls the kernel once per second; free space is refreshed every two seconds. Counters are atomics, so reading them never blocks capture.

## Guards and failure behaviour

| Situation | What Trufflerr does | Operator action |
|---|---|---|
| Free space below `-min-free-mib` | Pauses recording, sets *Storage low*, keeps listening | Free space, then start again |
| PCAPNG write error | Counts it, marks the capture failed, stops recording | Fix the cause, save, start a new file |
| Ring metadata invalid | Counts *malformed*, skips the frame | Compare with `-ring=0` if frequent |
| Ring setup fails | Stops startup with a hint | Use `-ring=0` |
| LCD init fails | Logs and continues headless | Check SPI/GPIO or use `-lcd=0` |
| Damaged capture opened from the menu | Reports what is readable, status `PARTIAL` | Export or copy what is intact |
| Analysis job cancelled or file changed | Discards the result and rescans next time | None |
| SIGINT/SIGTERM | Orderly shutdown (stop, close, flush, close DB) | Prefer a normal service stop |

The low-space pause and the write failure are tracked separately so the UI can say which one happened.

## Troubleshooting map

| Symptom | Look at |
|---|---|
| No Wi-Fi interface listed | `/sys/class/net/<if>/phy80211`, driver, `iface_setup.go` |
| Monitor mode fails | `ip`/`iw` present, driver supports monitor mode, running as root |
| No Wi-Fi frames | Channel list and dwell, regulatory domain, adapter, `-drop`/`-minlen` |
| Wi-Fi APs list empty while idle | **Capture → Live monitor** is OFF, or no beacons on the hopped channels |
| High kernel drops | Packet rate vs CPU, ring enabled, tighter Wi-Fi filter |
| Ring setup fails | Kernel packet-mmap support; compare with `-ring=0` |
| PCAPNG stops growing | Running state, *Storage low*, write errors |
| Ethernet shows only local traffic | Port placement; use a mirror port or TAP |
| LCD blank | SPI enabled, GPIO access, PWM overlay; try `-lcd=0` |
| Odd protocol label | Open the PCAPNG in an external analyzer; decoders are best-effort |

Completeness always depends on the radio, channel, buffers, CPU and storage speed; the counters expose several loss points but cannot prove every frame was observed.
