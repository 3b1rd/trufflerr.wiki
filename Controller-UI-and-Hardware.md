# Controller, UI, and Hardware

## Controller responsibilities

`internal/app/control.go` defines `Controller`, the stateful boundary between the UI and capture runtime.

The controller owns or coordinates:

- current interface and interface kind;
- capture running/stopped state;
- socket attachment and whether the live Wi-Fi filter can be changed;
- active filter configuration;
- channel list, channel presets, and dwell duration;
- capture file status and save/new-file actions;
- theme, color inversion, display rotation, splash setting, and brightness;
- callbacks for settings changes and application/service restarts.

The UI does not directly own packet-socket lifecycle. It invokes controller operations, and the controller updates state and notifies the application through callbacks.

## UI structure

`internal/app/ui.go` builds a menu-driven interface from menu pages and menu items. The menu model is navigated with the hardware buttons and joystick. The UI includes views for:

- capture controls and status;
- source/interface selection;
- analyzer and protocol filters;
- packet list and packet details;
- network overview and network-intelligence folders;
- PCAPNG files and export/clear actions;
- diagnostics;
- display and system settings.

The UI code separates menu construction, navigation, actions, and rendering. Rendering uses the project canvas abstraction rather than a full desktop/windowing toolkit.

## Rendering

`internal/app/gfx.go` provides a small RGB565 canvas with primitives for clearing, rectangles, text, icons, and framebuffer rotation.

The font data is embedded in `font_unifont.go`, and icons are defined in `icons.go`. The renderer is designed for a small low-resolution LCD and uses compact text layout and clipping helpers.

The palette and appearance logic are in `theme.go`. Rotation and inversion settings are applied through the controller and persisted.

## LCD and SPI

`internal/app/lcd.go` opens the SPI device and sends controller commands/data to the LCD. It handles panel initialization, framebuffer transfer, rotation, and brightness control.

The supported Waveshare 1.3-inch LCD HAT is the target hardware. SPI must be enabled in the operating system. LCD initialization is optional at runtime: if the device or required hardware interfaces are unavailable, the application can continue without the LCD.

## GPIO

`internal/app/gpio.go` uses Linux GPIO character-device ioctls to request and read/write GPIO lines. The implementation defines the ioctl request structures and handles line requests used by the hardware controls.

`internal/app/buttons.go` watches button state and emits logical button events. Joystick repeat behavior is tied to logical screen orientation; `buttonForRotation()` and `rotateButton()` keep navigation semantics consistent when the display is rotated.

## Backlight PWM

`internal/app/backlight_pwm.go` locates and configures the supported PWM sysfs channel for the backlight. It validates the PWM provider/channel and writes period/duty-cycle attributes to control brightness.

The deployment helper `deploy/configure-backlight-pwm.sh` configures the relevant operating-system overlay/provider. The runtime PWM code is separate from the LCD pixel transfer path.

## Hardware-specific assumptions

The application targets Linux systems with the required kernel interfaces enabled:

- packet sockets and packet mmap support for capture;
- SPI for the LCD;
- GPIO character-device access for controls;
- the PWM GPIO overlay/provider expected by the backlight code.

Root privileges are required for packet capture, monitor-mode changes, and direct hardware access in the documented deployment configuration.

## Headless operation

The LCD can be disabled with `-lcd=0`. The capture backend and storage features do not depend on LCD rendering. The interface selector also has a terminal-based path for interactive startup when no LCD selection is used.
