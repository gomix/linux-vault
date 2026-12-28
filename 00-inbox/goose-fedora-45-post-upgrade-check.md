# Goose : Fedora 45 post upgrade check

```
$ ramalama serve qwen2.5:7b
...
```

```

```

`~/goose/tasks/fedora-health-check.md`
```
Act as a Linux system administrator.
Perform a post-upgrade health check of my Fedora 45 workstation.

Execute the following commands using the shell tool
and analyze their actual output:

cat /etc/fedora-release
uname -r
rpm -q kernel-core
systemctl is-system-running
systemctl --failed
systemctl --user --failed
journalctl -b -p err --no-pager
journalctl -k -b -p warning --no-pager
dnf check
dnf repoquery --duplicates
dnf repoquery --extras
dnf repolist --enabled
dnf check-upgrade --refresh
df -hT
df -ih
free -h
swapon --show
getenforce

Rules:
- Perform diagnostic operations only.
- Do not install, remove or upgrade packages.
- Do not change files, configuration or services.
- Do not reboot or use sudo.
- If a command fails, report it and continue.
- Never invent command output.

For each check, report PASS, WARN, FAIL or UNKNOWN,
the evidence and recommended actions.

Finish with an overall system health assessment
in Spanish. Do not execute corrective actions.
```