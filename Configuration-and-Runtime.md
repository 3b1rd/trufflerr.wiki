# Configuration and Runtime

## Configuration sources and precedence

Trufflerr accepts command-line flags and persists selected preferences in a JSON settings file.

The default settings file is `trufflerr.json`, configurable with `-config`. The SQLite index path defaults to `trufflerr.db`, configurable with `-db`.

At startup, settings are loaded first. Explicitly supplied command-line flags take precedence over corresponding saved values. For example, saved channels and dwell time are applied only when the corresponding flags were not explicitly provided.

The application saves the normalized selected interface, interface kind, channels, dwell time, filter configuration, and display preferences.

## Command-line flags

The following flags are declared in `internal/app/monitor_capture.go`.

| Flag | Default | Description |
|---|---:|---|
| `-iface` | empty | Capture interface. Empty allows saved preference or startup selector. |
| `-mode` | `auto` | Interface kind filter: `auto`, `wifi`, or `ethernet`. |
| `-channels` | `1,6,11` | Wi-Fi channel list for hopping. |
| `-dwell` | `300ms` | Time spent on each Wi-Fi channel. |
| `-out` | empty | Initial PCAPNG output path; empty uses the default capture directory and generated name. |
| `-config` | `trufflerr.json` | JSON settings path. |
| `-db` | `trufflerr.db` | SQLite index path. |
| `-drop` | `ack,rts,cts,blockack,null` | Wi-Fi classic-BPF drop classes. |
| `-minlen` | `24` | Minimum 802.11 portion length used by the Wi-Fi BPF filter; `0` disables this check. |
| `-lcd` | `true` | Enable the Waveshare LCD interface when available. |
| `-ring` | `true` | Use the TPACKET_V3 memory-mapped receive ring. |
| `-max-file-mib` | `128` | Maximum PCAPNG segment size in MiB; `0` disables splitting. |
| `-min-free-mib` | `256` | Minimum free disk space in MiB before capture pauses; `0` disables the guard. |
| `-version` | `false` | Print version and exit. |

### Filter tokens

`-drop` accepts comma-separated tokens:

- `ack`
- `rts`
- `cts`
- `blockack` or `ba`
- `null` or `nulldata`
- `all`
- `none`

`-minlen` must be greater than or equal to zero. The filter is specific to Wi-Fi monitor-mode radiotap traffic; Ethernet capture is not filtered by this program.

## Saved settings

`AppSettings` in `internal/app/settings.go` includes:

- interface name and interface type;
- channel list and dwell time in milliseconds;
- `FilterConfig`;
- display brightness;
- theme and color inversion;
- screen rotation;
- splash-screen setting;
- a one-time interface-selector skip marker used during restart handoff.

Missing settings files are not fatal; defaults are used. Invalid or unsupported appearance values are normalized/validated by the settings and theme helpers.

Brightness and rotation are normalized before use. The settings tests cover defaults, round trips, migration-compatible behavior, and clamping.

## Interface selection

An explicit `-iface` bypasses the startup selector. Otherwise, Trufflerr can use a saved interface or present a selector. A USB Wi-Fi adapter is preferred when the selector needs a default recommendation, but USB is not mandatory.

`-mode` filters the discovered interface list before selection. If the selected interface cannot be found in the filtered list, startup fails with the available interface names.

## Restarts

`internal/app/restart.go` handles application and service restart requests. It detects whether the current process is running under the systemd service and chooses the appropriate restart strategy.

A one-time selector-skip marker is persisted for restart handoff so an intentional interface restart can reuse the selected interface without repeatedly prompting. The marker is consumed once at startup.

The service unit is in `deploy/trufflerr.service`; install/uninstall scripts are in `deploy/`.
