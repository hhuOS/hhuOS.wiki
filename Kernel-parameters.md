hhuOS can be configured via kernel parameters, that are passed to the system by the bootloader. The parameters can be edited in `cmake/towboot/CmakeLists.txt`, `cmake/limine/CmakeLists.txt` or `cmake/grub/CmakeLists.txt`, depending on your build configuration.

The following parameters are available:

- `log_level` is used to set the log level. Valid levels are `trc`, `dbg`, `inf`, `wrn` and `err`.
- `log_ports` is used to enable log output via serial or parallel ports. Valid values are `COM1`, `COM2`, `COM3`, `COM4`, `LPT1`, `LPT2`, `LPT3`. Multiple ports may be specified via a comma-separated list.
- `root` is used to set the storage device, which should be mounted as root filesystem and the filesystem driver to use (e.g `ide0,Filesystem::Fat::FatDriver`).
- `bios` can be set to `true` to activate support for BIOS-calls. This enables support for *VESA* graphics modes and limited *APM* functionality. **CAUTION**: Enabling this option will cause hhuOS to not boot on most UEFI-based systems. If you are encountering boot problems on real hardware, try setting this option to `false`
- `vbe` can be set to `true` to activate support for *VESA BIOS Extensions*, allowing hhuOS to change the display resolution (e.g. for games). For this to work, `bios` must also be set to `true`.
- `apm` can be set to `true` to activate support *Advanced Power Management* (a predecessor to ACPI), allowing hhuOS to power off a system via the `shutdown` command. For this to work, `bios` must also be set to `true`.
- `apic` can be set to `true` to enable support for the *Advanced Programmable Interrupt Controller* (the successor to the classic 8259 PIC). We recommend setting to option `false` only when you are testing on real hardware and have `bios` set to true, since BIOS calls and the APIC do not play well together on real hardware (although they work fine in QEMU).
