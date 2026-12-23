# WebUI

Trufflerr includes an embedded browser interface for controlling the device from another browser on a reachable local network. It uses the same controller, live analysis state, capture files, report jobs and settings as the LCD menu; it is not a separate capture process.

## Enable the server

1. Open **Management → WebUI** from the LCD root menu.
2. Set **WebUI server** to **ON**.
3. Read the **IP** address and current **Access PIN** shown under **Management → WebUI**.
4. On a device that can reach that interface, open `http://<device-ip>:8080`.
5. Enter the current 8-digit PIN to start a browser session.

The server selects an active interface automatically. It prefers the interface used by the default IPv4 route; if that interface does not have a usable IPv4 address, it falls back to the first suitable active IPv4 interface. The server binds to the selected address on TCP port `8080`.

Use **Back** on the LCD to leave the Management → WebUI menu without stopping the server. Set **WebUI server** to **OFF** to stop it. The server is not started automatically at application boot.

## Access PIN and login

- A new random 8-digit Access PIN is generated whenever the WebUI server starts.
- The PIN is displayed on the LCD under **Management → WebUI → Access PIN**. The browser login field is masked.
- Spaces and dash characters in the entered PIN are ignored.
- The PIN changes after the server is switched OFF and ON; use the currently displayed value.
- Ten incorrect PIN attempts from the same remote address within the five-minute attempt window trigger a temporary login limit. Switching WebUI OFF and ON generates a new PIN and resets the in-memory limit.
- Successful login sets an HttpOnly, SameSite=Lax session cookie with a 24-hour maximum age. The browser session token is held by the running server and is invalidated when the server stops.

The API requires an authenticated session. State-changing POST requests also reject a supplied `Origin` header if it does not match the request host.

## Browser workspace

The ten tabs are Clock, Capture, GPS, Analyzer, Security, Network, Files, Plugins, Display and System. LCD and browser actions affect the same device.

### Clock

The default tab displays device time using samples from `/api/status`. It clears the time after 15 seconds without a fresh sample. If it shows dashes, check connectivity and the current login before changing the device clock.

### Capture

- Start or resume recording, pause the active capture, and save/close it.
- View capture state, packet count, selected interface, channel and active filename.
- Select a capture interface. Applying a different interface requests a device restart so the new source can be opened cleanly.
- Select a Wi-Fi channel preset and channel dwell time.
- Configure the Wi-Fi kernel drop filters (ACK, RTS, CTS, BlockAck and Null data) and minimum 802.11 frame length.

The interface selector indicates when a restart is required. Filter controls are unavailable for capture interfaces that do not support the Wi-Fi filter.

### GPS

- View GPS receiver and fix status.
- Inspect the current latitude and longitude and available receiver details.
- View geotagged Wi-Fi observations on the geographic map.
- Check whether location information is available for recorded observations.

The GPS page displays only location data reported by the receiver and stored with observations. It does not infer a position when a usable fix is unavailable. Use **Display → GPS functions** and **GPS geotagging** or the LCD **GPS** menu. Leaflet assets and OpenStreetMap tiles need browser network access. The numeric receiver status can work without a basemap. See [GPS and Geotagging](GPS-and-Geotagging).

### Analyzer

- View live session packet/byte totals, average rate and unique-device count.
- Inspect protocol distribution, frame types, session profile, frame-size distribution, top talkers and conversations, DNS queries and radio statistics.
- View access-point security mix and AP counts per channel.
- Browse discovered Wi-Fi access points and choose sorting by **Signal**, **Name** or **Clients**.
- Filter recent decoded packets by protocol and open the Analyzer in browser fullscreen.
- Toggle Live monitor and reset the live session.

Live monitor can analyze traffic while no capture file is open. Those idle observations remain in memory and do not create PCAPNG files, SQLite Network Intelligence records or vendor indexes.

### Security

[Security](Security) shows rolling frame counts, bursts, recent events and grouped AP profiles. The authenticated `GET /api/security` uses live session data. Resetting the session also clears the Security view.

### Network

The Network page provides an interface filter and tables for:

- Discovered devices (MAC, IP, vendor, hostname and sightings).
- DHCP leases.
- DNS activity.
- ARP observations.
- IPv6 neighbour observations.
- TCP/UDP conversations.

These records are populated during recording and persisted in SQLite.

### Files

- Browse finalized PCAPNG recordings and download them through the browser.
- Browse vendor capture indexes through a vendor selector.
- Start or view offline analysis for a capture, including analysis progress.
- Inspect the report and export its text and JSON forms.
- View finalized capture count, storage used and free space.
- Export or delete the last capture.

The currently open capture is excluded from the finalized archive browser and file analysis. Exporting or deleting the last capture is blocked while a capture is open or recording is active. GPS metadata is stored separately from the PCAPNG stream; keep any associated sidecar data together with the capture when preserving geotagged observations.

Use **Download PCAPNG** for the raw recording and **GPS track** for the optional JSONL file. **Export Last** creates a copy on the Pi including the track when present.

### Plugins

Refresh the installed list, select an action and inspect **Latest plugin result**. Actions run on the Pi. [Plugins](Plugins) describes private configuration and which action contacts WiGLE. The authenticated routes are `GET /api/plugins`, `POST /api/plugins/reload` and `POST /api/plugins/run`.

### Display

Change the physical LCD settings from the browser:

- Teal, Green, Amber or Blue palette.
- Backlight brightness.
- Monochrome mode.
- Color inversion.
- LCD rotation (0°, 90°, 180° or 270°).
- Startup splash.
- Live monitor.
- GPS functions and GPS geotagging.

The browser theme follows the LCD settings. Each color palette has coordinated dark and inverted light styling; monochrome mode uses grayscale styling across the login screen, cards, tables, charts, controls and status states.

### System

- Inspect capture diagnostics, including packet-socket, ring-buffer and storage-guard counters.
- Request a Trufflerr restart.
- Exit the application.
- Power off the device.

System actions require browser confirmation. Shutdown actions use the normal application shutdown path.

## LCD menu organization

On the device, WebUI, Plugins, Diagnostics, Display and System are grouped under **Management**. GPS remains a separate root-level section for quick access to receiver state and geotagging controls. The browser uses its own page navigation, so Display and System remain directly available in the WebUI.

## Network and security notes

WebUI uses **HTTP, not HTTPS**. The PIN and session cookie provide an access gate, but they do not encrypt traffic. Anyone able to observe traffic on the network path may be able to observe browser communication. Use WebUI only on a trusted local network; do not expose port `8080` directly to the public internet.

The server binds to the selected local IPv4 address rather than listening on every interface. A browser must be able to route to that address. The server can fail to start if no suitable active IPv4 interface is available or port `8080` is already in use.

The separate [PiSugar](PiSugar) service has its own authentication settings. Switching off Trufflerr WebUI leaves that service running.

See [Diagnostics and Failure Handling](Diagnostics-and-Failure-Handling) for connection and login troubleshooting.
