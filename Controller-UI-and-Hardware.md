# Controller, UI and Hardware

## The controller

`Controller` (`control.go`) is the boundary between the menu and the capture runtime. It owns the selected interface, running state, filter configuration, channel presets and dwell, capture file actions, appearance (theme, invert, rotation, brightness, splash), and the live-monitor switch. Setters notify the runtime so changes are saved. The UI calls these methods and never touches the socket or file state directly.

## Menu map

```text
Capture        Start / Pause · Save Capture · Packets · Started
               Source (Interface, Channels, Dwell) · Drop filters · Live monitor
Analyzer       Protocol · Matched · Latest Packet · Packet List · Session stats
Network        Interface filter · Overview · Wi-Fi APs · Devices
               IP Protocols (DHCP, DNS, ARP, IPv6) · Connections
Files          PCAP files (per file: Analysis, Size, Modified, Report, Export report)
               Last capture (Export Last, Delete Last) · Disk used · Free disk
Diagnostics    capture, packet-socket, ring and storage health
Display        Brightness · Color · Invert colors · Rotation · Startup splash
System         Restart · Exit · Power off
```

Each setting or readout lives in exactly one place; a test (`TestMenuLayoutGroupsEachFeatureOnce`) enforces that.

## How the menu works

`ui.go` models a menu as `menuItem` rows: an icon, a label, an optional live `value()` function, an action, and children. Folders can build their children on open (`childrenFn`), which is how dynamic lists such as devices, access points and reports are produced. Adjustable rows change value with left/right. Destructive actions use `confirmItem`, which needs OK pressed twice within three seconds.

- Live values (`Packets`, `Free disk`, analysis progress) are re-read on every redraw.
- Lists built on open (Session stats, Wi-Fi APs, report sections) show a snapshot; step back and re-enter to refresh.
- Heavy work never runs while drawing: file reports use a background job and the row shows `NN%`, then `READY`.

`insight_ui.go` holds the analysis menus; `network_ui.go` the network lists.

## Rendering

`gfx.go` is a small RGB565 canvas (clear, rectangles, text, icons, framebuffer rotation). Text uses an embedded Unifont-based font (`font_unifont.go`, produced with `tools/genfont.py`), icons are in `icons.go`, palettes in `theme.go`. Text is clipped to the row width at draw time (`fitRow`, `clipText`), so long SSIDs or file names never overflow.

## Hardware

Target: Raspberry Pi with the Waveshare 1.3-inch LCD HAT.

| Part | File | Notes |
|---|---|---|
| LCD | `lcd.go` | Opens SPI, initializes the panel, transfers the framebuffer, applies rotation |
| Buttons and joystick | `gpio.go`, `buttons.go` | GPIO character-device ioctls; joystick repeat follows the logical orientation (`buttonForRotation`, `rotateButton`) |
| Backlight | `backlight_pwm.go` | PWM sysfs channel from the `pwm-gpio` overlay; `deploy/configure-backlight-pwm.sh` sets the overlay up |
| Splash | `splash.go` | Startup image, optional |

If the LCD cannot be initialized (SPI off, device missing) Trufflerr logs it and continues headless. `-lcd=0` skips it deliberately. The service runs as root because raw sockets, monitor-mode changes and GPIO/SPI/PWM access need it.
