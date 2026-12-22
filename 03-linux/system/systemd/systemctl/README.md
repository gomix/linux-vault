---
tags:
  - linux
  - systemd
  - systemctl
  - service-management
---

# systemctl

`systemctl` is a command-line utility used to inspect and manage
systemd units, including services, timers, sockets, and targets.

## Common commands

| Command                              | Description                                                |
| ------------------------------------ | ---------------------------------------------------------- |
| `systemctl status <UNIT>`            | Display human-readable unit status                         |
| `systemctl show <UNIT>`              | Display unit properties in machine-readable format         |
| `systemctl cat <UNIT>`               | Display unit configuration files                           |
| `systemctl is-active <UNIT>`         | Check whether a unit is active                             |
| `systemctl is-enabled <UNIT>`        | Check whether a unit is enabled                            |
| `systemctl is-failed <UNIT>`         | Check whether a unit has failed                            |
| `systemctl start <UNIT>`             | Start a unit                                               |
| `systemctl stop <UNIT>`              | Stop a unit                                                |
| `systemctl restart <UNIT>`           | Restart a unit                                             |
| `systemctl reload <UNIT>`            | Reload service configuration, if supported                 |
| `systemctl enable <UNIT>`            | Enable automatic unit activation                           |
| `systemctl disable <UNIT>`           | Disable automatic unit activation through enablement links |
| `systemctl list-units`               | List loaded units                                          |
| `systemctl list-unit-files`          | List installed unit files                                  |
| `systemctl list-dependencies <UNIT>` | List unit dependencies                                     |
| `systemctl --failed`                 | List failed units                                          |
| `systemctl reset-failed <UNIT>`      | Reset the failed state of a unit                           |
| `systemctl daemon-reload`            | Reload systemd unit definitions                            |
| `systemctl --user <COMMAND>`         | Operate on user-level units                                |
|                                      |                                                            |
## References

- `man systemctl`
- `man systemd`
- `man systemd.unit`
