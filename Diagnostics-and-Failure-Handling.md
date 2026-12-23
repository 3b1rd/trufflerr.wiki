# Diagnostics and Failure Handling

Trufflerr tracks several stages of its pipeline so you can tell *where* frames were lost. Open **Management → Diagnostics** on the LCD (or use the KEY2 shortcut).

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

These counters are expected to differ. Received packets can exceed saved packets while idle or paused. A socket filter can discard traffic before it reaches the handler. The statistics ticker polls the kernel once per second; free space is refreshed every two seconds. Counters are atomic, so reading them does not block capture.

The WebUI exposes the capture diagnostics in **System → Capture diagnostics**; on the LCD they are grouped under **Management → Diagnostics**.

## Guards and failure behaviour

| Situation | What Trufflerr does | Operator action |
|---|---|---|
| Free space below `-min-free-mib` | Pauses recording, sets *Storage low*, keeps listening | Free space, then start again |
| PCAPNG write, flush or sync error | Counts it, marks the capture failed and stops recording | Fix the cause, save, then start a new file |
| Ring metadata invalid | Counts *malformed* and skips the frame | Compare with `-ring=0` if frequent |
| Ring setup fails | Stops startup with a hint | Use `-ring=0` |
| LCD initialization fails | Logs and continues headless | Check SPI/GPIO or use `-lcd=0` |
| Damaged capture opened from the menu | Reports readable content with `PARTIAL` status | Export or copy what is intact |
| Analysis job cancelled or file changed | Discards the result and rescans next time | None |
| SIGINT/SIGTERM | Orderly shutdown: stop, close, flush, close DB | Prefer a normal service stop |

The low-space pause and write failure are tracked separately so the UI can say which one happened.

## Troubleshooting map

| Symptom | Look at |
|---|---|
| No Wi-Fi interface listed | `/sys/class/net/<if>/phy80211`, driver, `iface_setup.go` |
| Monitor mode fails | `ip` / `iw` present, driver support, root privileges |
| No Wi-Fi frames | Channel list and dwell, regulatory domain, adapter, `-drop` / `-minlen` |
| Wi-Fi AP list empty while idle | **Analyzer → Live monitor** is OFF, or no beacons are received on the hopped channels |
| High kernel drops | Packet rate vs CPU, ring enabled, tighter Wi-Fi filter |
| Ring setup fails | Kernel packet-mmap support; compare with `-ring=0` |
| PCAPNG stops growing | Running state, *Storage low*, write errors |
| Ethernet shows only local traffic | Port placement; use an authorized mirror port or TAP |
| LCD blank | SPI enabled, GPIO access, PWM overlay; try `-lcd=0` |
| GPS is not detected | Check the USB connection and whether Linux exposes the receiver as a serial device; see [GPS and Geotagging](GPS-and-Geotagging) |
| GPS has no fix | Move the receiver to a location with a clearer view of the sky and check satellite/HDOP status |
| WebUI will not start | Check that an active interface has a usable IPv4 address and that TCP port 8080 is available |
| WebUI login rejects the PIN | Read the current 8-digit PIN under **Management → WebUI** on the LCD; it changes each time the server is switched OFF and ON |
| Browser cannot connect | Confirm the address shown under LCD → Management → WebUI → IP and that the browser is on a network that can reach that interface |
| Odd protocol label | Open the PCAPNG in an external analyzer; decoders are best-effort |

Completeness depends on the radio, channel, buffers, CPU and storage speed. The counters expose several loss points but cannot prove that every frame was observed.

## After an upgrade

Check `sudo journalctl -u trufflerr.service -b -n 80 --no-pager` and `df -h /var/lib/trufflerr`. Save open captures before restarting.

| Symptom | Next check |
|---|---|
| Installer stops at PWM | Check `dtoverlay=pwm-gpio,gpio=24` and kernel `CONFIG_PWM_GPIO`. The installer checks the controller even if a manual run can work headless. |
| No plugins or old actions | Inspect `/var/lib/trufflerr/plugins`. Existing plugin directories are preserved. See [Plugins](Plugins). |
| PiSugar offline | Check the independent server and run the [battery diagnostic](PiSugar). |
| Browser clock clears | Check the WebUI connection. The clock expires after 15 seconds without status samples. |
| GPS data arrives but coordinates vanish | A position expires after ten seconds. See [GPS](GPS-and-Geotagging). |
| Security empty | Check the interface type, Live monitor and session reset history. See [Security](Security). |
| Capture paused with Write failed | Inspect filesystem and storage errors. Check the last file for a partial report after closing it. Freeing space alone does not clear a write failure. |
