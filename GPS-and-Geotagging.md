# GPS and Geotagging

Trufflerr can read location data from a compatible USB GPS receiver and associate geographic metadata with passive Wi-Fi observations. GPS is optional: packet capture and ordinary PCAPNG recording continue to work when no receiver is connected or a location fix is unavailable.

## Receiver support

The GPS integration reads an NMEA data stream from a USB-connected receiver exposed by Linux as a serial device. The VK-172 receiver based on the u-blox 7 chipset is a supported reference device from project testing; other receivers may work when they provide a compatible NMEA stream and are recognized by the operating system.

Connect the receiver to the device and allow it to obtain a satellite fix. Reception depends on antenna placement, sky visibility and local conditions. Indoors or near obstructions, the receiver may report no fix or only partial information.

## GPS controls

Open **GPS** from the LCD root menu to view receiver status and location information. GPS and geotagging controls can be enabled or disabled from this section. Their preferences are saved, so the selected state is retained after an application restart.

The GPS view can show:

- Receiver/fix status.
- Latitude and longitude.
- Altitude and speed when reported by the receiver.
- Satellite count and HDOP when available.
- Position in three coordinate formats:
  - **DD:** decimal degrees.
  - **DDM:** degrees and decimal minutes.
  - **DMS:** degrees, minutes and seconds.

A value that is unavailable from the receiver is shown as unavailable rather than being inferred. Coordinates should be treated as valid only when the receiver reports a usable fix.

## Geotagging observations

When GPS is enabled and geotagging is turned on, Trufflerr can associate the current GPS position with Wi-Fi observations recorded during a capture. Location is metadata about the observation; it does not change the original 802.11 frame written to PCAPNG.

GPS metadata is stored separately from the raw packet stream, using a `.gps.jsonl` JSON Lines sidecar associated with the capture. Capture and observation metadata are also associated with the local index so the application can relate location records to the relevant capture. This keeps the original PCAPNG file standards-compatible and allows ordinary packet-analysis tools to open it without GPS-specific extensions.

Geotagging is only as accurate as the receiver fix and the time/location association. A missing fix does not imply a known location. Observations collected without a usable fix should be treated as non-geotagged.

## WebUI map

The WebUI includes a **GPS** workspace for receiver status, current position and the geographic view of recorded, geotagged Wi-Fi observations. The map displays location data available in the local capture history; it is not an active network scanner and does not cause the device to transmit.

The LCD GPS page is intended for quick status checks. Use the browser workspace when a larger geographic view is more convenient.

## Troubleshooting

| Symptom | What to check |
|---|---|
| GPS is not detected | Confirm the USB receiver is connected and Linux exposes its serial interface. |
| Receiver is detected but there is no fix | Move the antenna to a location with a clearer view of the sky and allow it time to acquire satellites. |
| Coordinates are missing | Check receiver/fix status; coordinates are not inferred when a usable fix is unavailable. |
| No locations appear on the map | Confirm GPS and geotagging are enabled and that the capture contains observations recorded with a usable fix. |
| Position seems inaccurate | Check satellite count and HDOP, antenna placement and the receiver's reported fix quality. |

## Privacy and responsible use

Geotags can reveal where a device and its operator were located. Keep GPS sidecar files and capture archives private, and share them only when you have considered the location information they contain. Use passive capture and geotagging only on networks and devices you own or are authorized to monitor.
