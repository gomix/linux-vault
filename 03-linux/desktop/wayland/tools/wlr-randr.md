---
tags:
  - linux
  - wayland
  - wlroots
  - desktop
  - monitors
  - cli
---
# wlr-randr

`wlr-randr` is a command-line utility for querying and configuring
display outputs under Wayland, similar to `xrandr` under X11.

It requires a compositor that implements the `wlr-output-management`
protocol, such as Sway or Hyprland.

## Installation

On Fedora:

```bash
sudo dnf install wlr-randr
```

## Basic usage

List connected outputs and their current configuration:

```bash
wlr-randr
```

## Common commands

| Command | Description |
|---|---|
| `wlr-randr` | List outputs and available modes |
| `wlr-randr --json` | Display output information in JSON format |
| `wlr-randr --output eDP-1 --on` | Enable an output |
| `wlr-randr --output eDP-1 --off` | Disable an output |
| `wlr-randr --output DP-1 --mode 1920x1080@60Hz` | Set resolution and refresh rate |
| `wlr-randr --output DP-1 --scale 1.5` | Set display scaling |
| `wlr-randr --output DP-1 --pos 2160,0` | Set absolute position |
| `wlr-randr --output DP-1 --right-of eDP-1` | Set relative position |
| `wlr-randr --output DP-1 --transform 90` | Rotate an output |

## Notes

- Not all Wayland compositors support the required protocol.
- Changes are applied at runtime and are not inherently persistent.
- JSON output is particularly useful for shell scripts and dynamic
  monitor configuration.

## References

- [Upstream project](https://gitlab.freedesktop.org/emersion/wlr-randr)
- [Manual page](https://man.archlinux.org/man/wlr-randr.1.en)