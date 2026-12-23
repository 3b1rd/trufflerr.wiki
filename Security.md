# Security

Open **Security** on the LCD or in WebUI to review Wi-Fi management frames. This is a live, receive-only view. Ethernet has no 802.11 management frames. When recording is paused or idle, Live monitor must be enabled for new observations.

## Read the counters

**Frame activity** on the LCD shows recent deauthentication, disassociation and failed authentication counts, probe bursts, total deauth frames and the deauth burst status. The browser also shows probe-request counts, recent events and affected BSSIDs. A BSSID identifies a radio network instance. An SSID is its advertised name.

| Indicator | Interpretation |
|---|---|
| Last minute | Rolling 60-second counts. Old entries expire even if no new frames arrive. |
| Failed authentication | Authentication frame with a nonzero status code. Ordinary exchanges do not count as failures. |
| Deauth burst | More than 20 deauthentication frames for one BSSID within 10 seconds. LCD status changes to **REVIEW**. |
| Probe burst | More than 30 probe requests from one station within 10 seconds. The burst counter counts events separately from individual requests. |

Channel changes, capture loss and filters affect what the receiver sees. **QUIET** describes the current deauth window only. Compare the time and affected radio with your own AP logs before drawing conclusions.

## Review AP profiles

On the LCD, **AP profiles** lists shared SSIDs with conflicting advertised profiles. Open an entry to compare BSSIDs. The browser groups additional observations from the live inventory.

| Group | Reason for review |
|---|---|
| Suspicious profiles | Same SSID with differing security or protected management frame (PMF) settings, or a profile change on one BSSID. |
| Possible rogue APs | Multiple vendors advertise the same SSID. A mixed-vendor deployment can explain this. |
| Open | The AP advertises an open network. |
| Weak crypto | WEP or TKIP appears in the advertised security or cipher information. |
| PMF not advertised | A WPA2, WPA3 or OWE profile lacks a PMF indication in the observed data. |

Groups can overlap. A planned migration, guest network or hardware replacement may explain a difference. Check your authorized inventory and configuration. These observations alone cannot establish malicious activity.

## Lifetime and integration

The authenticated `GET /api/security` returns totals, rolling counts, burst state, recent events and grouped AP records. The monitor retains up to 64 recent events. Rolling histories have a 4,096-entry cap per category and burst histories hold up to 256 times per key. High activity can saturate these histories.

**Analyzer → Session stats → Reset session** clears security state and the AP inventory. Restarting also clears them. Saving a PCAPNG does not create a copy of the dashboard. See [Capture Analysis](Capture-Analysis) for per-file reports and [WebUI](WebUI) for login.
