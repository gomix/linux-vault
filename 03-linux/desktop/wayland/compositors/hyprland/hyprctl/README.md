---
tags:
  - linux
  - wayland
  - hyprland
  - hyprctl
  - cli
---
# hyprctl

`hyprctl` is the native command-line utility for interacting
with the Hyprland Wayland compositor.

It communicates with the running Hyprland instance through
IPC, allowing users to inspect its state, modify runtime
settings, execute actions and automate desktop operations.

## Syntax

```bash
hyprctl [flags] <command> [arguments]
```

## Common commands

| Command                   | Description                           |
| ------------------------- | ------------------------------------- |
| `hyprctl version`         | Display the running Hyprland version  |
| `hyprctl monitors`        | List monitors and their configuration |
| `hyprctl workspaces`      | List available workspaces             |
| `hyprctl activeworkspace` | Display the active workspace          |
| `hyprctl clients`         | List open windows                     |
| `hyprctl activewindow`    | Display the focused window            |
| `hyprctl devices`         | List input devices                    |
| `hyprctl binds`           | List configured keybindings           |
| `hyprctl instances`       | List running Hyprland instances       |
| `hyprctl getoption`       | Query a configuration option          |
| `hyprctl dispatch`        | Execute a compositor action           |
| `hyprctl reload`          | Reload the configuration              |
| `hyprctl configerrors`    | Display configuration errors          |

## Common flags

| Flag      | Description                                   |
| --------- | --------------------------------------------- |
| `-j`      | Return output in JSON format                  |
| `-i`      | Select a specific Hyprland instance           |
| `--batch` | Execute multiple commands in a single request |

## Examples

```bash
hyprctl version
hyprctl -j version | jq -r '.version'
hyprctl -j monitors
hyprctl -j clients
hyprctl --batch "monitors; workspaces"
```


## References

- [Official Hyprland Wiki](https://wiki.hypr.land/)
- [Using hyprctl](https://wiki.hypr.land/configuring/core/advanced-configuration/using-hyprctl/)