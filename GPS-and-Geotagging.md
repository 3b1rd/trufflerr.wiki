# GPS and Geotagging

A GPS fix describes **where the receiver was** when it heard a frame. It does not locate the access point. Recording works without a receiver. Both GPS functions and geotagging default to enabled when the corresponding settings are missing.

## Choose what to record

| Goal | LCD → GPS | WebUI → Display |
|---|---|---|
| See a live position without saving new geotags | GPS functions on, Geotag captures off | GPS functions on, GPS geotagging off |
| Record a track with a fresh fix | Both on, then start capture | Both on, then start capture |
| Stop the receiver monitor | GPS functions off | GPS functions off |

The settings survive restarts. Turning them off leaves earlier location records intact. In **GPS** check USB link, NMEA RX, Last data, fix quality, satellites and HDOP. The LCD shows coordinates in decimal degrees, degrees and decimal minutes, and degrees/minutes/seconds. Altitude and speed depend on receiver output.

## Select a receiver

Use a USB serial receiver with NMEA output, such as a VK-172 (u-blox 7). The parser accepts GGA, RMC and GLL from different talkers. Enable NMEA on binary-only receivers. The default serial format is 9600 baud, 8N1.

Automatic discovery takes the first sorted candidate under `/dev/serial/by-id/`, `/dev/ttyACM*` or `/dev/ttyUSB*`. With multiple serial devices, pin the correct device before trying different rates. Run `ls -l /dev/serial/by-id/` and prefer a stable path when available.

Save the active recording. Run `sudo systemctl edit trufflerr.service` and adapt this example to the receiver.

```ini
[Service]
Environment=TRUFFLERR_GPS_DEVICE=/dev/ttyACM0
Environment=TRUFFLERR_GPS_BAUD=auto
```

Run `sudo systemctl restart trufflerr.service`. Auto mode cycles through 9600, 4800, 38400, 115200, 57600 and 19200 on the selected port, allowing four seconds for a sentence. Set a fixed rate from this list for slower receivers.

## Interpret the map and files

| Output | What it contains |
|---|---|
| WebUI GPS position | Current receiver status from `/api/gps`. A position expires after 10 seconds without a fresh fix, even if other sentences arrive. |
| GPS track | During recording, Trufflerr samples an available fix at most once every five seconds. The first sample creates `name.pcapng.gps.jsonl`. Each line contains UTC `fixAt` (fix received) and `timestamp` (sample taken). |
| Geotagged network observations | Recorded Wi-Fi beacons and probe responses with a usable fix. SQLite samples each BSSID at most once every ten seconds. The browser reads `/api/gps/observations`. |
| Vendor index | A matching `by-vendor/*.conf` entry can include GPS summary metadata. |

The browser uses Leaflet from unpkg and OpenStreetMap tiles. A browser without internet access can show receiver values while maps remain blank. Tile requests can reveal the area being viewed to the tile provider.

**Files → GPS track** downloads the track separately from the PCAPNG. **Export Last** copies both when the track exists. Review the [storage guide](Storage-and-Data-Model) before sharing a backup. A track can exist without any mapped Wi-Fi observations.

## Troubleshooting

| Symptom | Check |
|---|---|
| No receiver | Confirm the selected port exists and the service can open it. Check the journal for a bad path or baud rate. |
| Serial link open but no messages | Check NMEA output and speed. A silent stream is reopened after 15 seconds. |
| Messages but no position | Move to a clearer view of the sky and check fix quality. A serial connection alone gives no location. |
| Position visible, map history empty | Check geotagging and active recording. Idle or paused monitoring does not add recorded sightings. |
| Missing track | Check for a fresh fix during recording and inspect journal messages about sidecar writes. A very short capture may have no sample. |
