---
tags:
  - session-management
  - user-management
---
# loginctl

`loginctl` is a command-line utility used to inspect and manage user sessions, users, and seats through `systemd-logind`.

## Common commands

| Command | Description |
|---|---|
| `loginctl list-sessions` | List active sessions |
| `loginctl session-status <ID>` | Display session status |
| `loginctl list-users` | List logged-in users |
| `loginctl user-status <USER>` | Display user status |
| `loginctl terminate-session <ID>` | Terminate a session |
| `loginctl enable-linger <USER>` | Allow user services to run without an active login |
| `loginctl list-seats` | List available seats |

## References

- `man loginctl`
- `man systemd-logind`
- [systemctl](03-linux/system/systemd/systemctl/README.md)