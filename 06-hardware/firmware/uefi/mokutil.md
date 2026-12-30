---
tags:
  - linux
  - firmware
  - uefi
  - secure-boot
  - security
---

# mokutil

`mokutil` is a Linux command-line utility for managing Machine Owner
Keys (MOK) and querying UEFI Secure Boot status.

It works with the `shim` bootloader to allow trusted certificates
to be enrolled for signed boot components and kernel modules.

## Installation

On Fedora and RHEL:

```bash
sudo dnf install mokutil
```

## Check Secure Boot status

```bash
mokutil --sb-state
```

Example output:

```text
SecureBoot enabled
```

## Common commands

| Command | Description |
|---|---|
| `mokutil --sb-state` | Check Secure Boot status |
| `mokutil --list-enrolled` | List enrolled MOK certificates |
| `mokutil --list-new` | List pending certificate enrollments |
| `mokutil --list-delete` | List pending certificate removals |
| `mokutil --import certificate.der` | Request certificate enrollment |
| `mokutil --delete certificate.der` | Request certificate removal |
| `mokutil --test-key certificate.der` | Check whether a certificate is enrolled |

Certificate enrollment and removal normally require a reboot
and confirmation through the MOK Manager interface.

## Use cases

- Verify Secure Boot status.
- Manage certificates for signed kernel modules.
- Troubleshoot third-party kernel module loading.
- Inspect Secure Boot configuration in physical and virtual machines.

## References

- `man mokutil`
- [mokutil GitHub repository](https://github.com/lcp/mokutil)