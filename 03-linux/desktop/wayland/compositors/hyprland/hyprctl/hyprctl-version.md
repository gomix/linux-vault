---
tags:
  - linux
  - wayland
  - hyprland
  - hyprctl
  - cli
---

# hyprctl version

Displays version and build information about the currently
running Hyprland instance.

## Usage

```bash
hyprctl version
```

## JSON output

```bash
hyprctl -j version
```

## Extract only the version number

```bash
hyprctl -j version | jq -r '.version'
```

## Running vs. installed version

| Command | Description |
|---|---|
| `hyprctl version` | Version of the running Hyprland instance |
| `Hyprland --version` | Version of the installed Hyprland binary |

These versions may differ after a package upgrade if the
Hyprland session has not been restarted.

## Related

- [hyprctl](README.md)

## References

- [Using hyprctl](https://wiki.hypr.land/configuring/core/advanced-configuration/using-hyprctl/)