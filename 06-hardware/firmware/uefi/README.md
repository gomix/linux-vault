---
tags:
  - hardware
  - firmware
  - uefi
  - boot
  - secure-boot
---
# UEFI

Unified Extensible Firmware Interface (UEFI) is the standard
firmware interface between the operating system and platform
hardware, replacing the traditional legacy BIOS.

UEFI provides hardware initialization, boot management,
persistent firmware variables and security mechanisms.

## Key concepts

- **EFI System Partition (ESP):** Partition containing EFI
  bootloaders and applications.
- **Secure Boot:** Verifies digital signatures of boot components.
- **NVRAM:** Persistent storage for firmware variables and boot entries.
- **MOK:** Machine Owner Keys used by the `shim` bootloader
  to extend the trust chain.
- **Boot Manager:** Selects and launches EFI boot applications.

## Linux commands

| Command | Description |
|---|---|
| `ls /sys/firmware/efi` | Check whether Linux booted in UEFI mode |
| `efibootmgr -v` | Display UEFI boot entries and boot order |
| `mokutil --sb-state` | Check Secure Boot status |
| `bootctl status` | Display firmware and bootloader information |
| `findmnt /boot/efi` | Check the EFI System Partition mount |
| `ls /sys/firmware/efi/efivars` | List EFI firmware variables |

## Typical Linux Secure Boot chain

```text
UEFI firmware
    └── shim
        └── GRUB
            └── Linux kernel
                └── Kernel modules
```

## Related notes

- [mokutil](mokutil.md)
- [efibootmgr](efibootmgr.md)
- [Secure Boot](secure-boot.md)
- [fwupdmgr](../fwupdmgr.md)

## References

- [UEFI Forum](https://uefi.org/)
- [ArchWiki - UEFI](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface)