# Trufflerr • 0.0.1.3

![Trufflerr artwork banner](artwork.png)

Trufflerr is a passive Wi-Fi and Ethernet recorder for Linux. Use the LCD and joystick on a Raspberry Pi or open the browser interface from a trusted local network. Monitor only networks and devices you are authorized to observe.

## First recording

1. [Install on a Pi Zero](Installation) or [cross-compile on Linux](Build-for-Raspberry-Pi-ARMv6). Select the capture interface at startup. The recorder starts idle.
2. Check **GPS → Geotag captures** before recording. GPS and geotagging default to on. A usable receiver fix can reveal your location in several files.
3. Open **Capture** and start recording with **KEY1**. Press it again to pause or resume. Select **Save Capture** and confirm with two OK presses to close the file.
4. Open **Files → PCAP files** and select the recording to read its report. In [WebUI](WebUI), download the PCAPNG and optional GPS track separately.

## Choose a view

| Question | Where to look |
|---|---|
| Is the device time correct? | [Clock](Controller-UI-and-Hardware) shows local date, time and UTC offset. |
| What is happening now? | [Analyzer](Capture-Analysis) shows packets, session statistics and Wi-Fi APs, even while idle with Live monitor enabled. |
| Why does a Wi-Fi profile look unusual? | [Security](Security) groups management-frame activity and profile differences for review. |
| Which observations survived a restart? | [Network](Network-Intelligence) shows recorded device and protocol history. |
| Where was the receiver? | [GPS](GPS-and-Geotagging) separates live position, recorded tracks and geotagged sightings. |
| How do I recover files or reports? | [Storage and data model](Storage-and-Data-Model) explains recordings, exports and vendor indexes. |
| How do I check battery or system health? | [Plugins](Plugins) covers local readings, [PiSugar](PiSugar) setup and optional WiGLE lookups. |
| Why did recording stop? | [Diagnostics](Diagnostics-and-Failure-Handling) distinguishes packet loss, low space and write failures. |

## Upgrading from 0.0.1.0

See the [upgrade checklist](Upgrade-Guide) before replacing the binary. In particular, copy the plugin folders when cross-building and check the independent PiSugar service. The [LCD controls](Controller-UI-and-Hardware) and [browser navigation](WebUI) now include Clock, Security and Plugins.

## Technical reference

- [Configuration and runtime](Configuration-and-Runtime) covers flags, saved preferences and restarts.
- [Architecture](Architecture), [capture pipeline](Capture-Pipeline) and [packet processing](Packet-Processing) trace incoming frames through the application.
- [Testing and extension guide](Testing-and-Extension-Guide) covers Linux tests, plugins and display pages.

[Repository](https://github.com/3b1rd/trufflerr) · [README](https://github.com/3b1rd/trufflerr#readme) · [License](https://github.com/3b1rd/trufflerr/blob/main/LICENSE)
