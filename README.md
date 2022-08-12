# Realtek/ZyXEL source drop
This repository contains the source drop from the Realtek SDK from Zyxel for
the various XGS1* series. Each branch has the specific dump for that particular
unit.

## Back up your flash!
**Before attempting anything with your unit,**
**ensure you backup all flash partitions!!**

Backing up flash partitions can probably be best done from a net-booted
initramfs
```
setenv bootfile='openwrt-rtl930x-<target>-initramfs-kernel.bin'; rtk network on; tftpboot'
```

The initramfs image should contain network and `scp` support, so using `dd` to
download the various images. Since we cannot download the original partitions
in their original forms, `dd` all mtd partitions, and then concatenate them
on the host (`cat mtd*.bin > mtd.bin`), splitting them up again can be then
done with some `dd` magic. The bytes/offsets can be gotten from the original
U-Boot shell (`flshow` yields all addresses/sizes, with a `0xb4` offset for
example, that should be removed of course). E.g. on the 9302, the firmware is
stored at `0xb4300000` thus, the flash offset for `dd` would be `0x00300000`.

On the XGS1010-12, only the `mtd0` and `mtd5` contain actual data, all other
partitions are empty, as the XGS1010-12 is an unmanaged switch. Other switches
may contain 'calibration' data (the MAC addresses for example) which live in
`mtd1`. This partition is probably the most import for managed switches
because of this. Back up this partition! (and store the output of `printenv`
somewhere!).


## Factory images/returning to factory
The [vendor](vendor) directory contains the pre-compiled (factory) images from
the target. To replace (or restore) the factory software, first place
`u-boot.bin` on a tftp server, and on the target, run `upgrade loader`.
If this was successful, `reset` or power-cycle the unit to reboot into the
factory bootloader. Next, the environment needs to be restored. Either
by erasing the entire `BDINFO` partition using `flerase` and adding the needed
`setenv` + `saveenv` variables, or by netbooting into openwrt, and restoring
the `mtd1` partition. Using `fw_setenv` from OpenWRT is also possible.

In the factory U-Boot shell, `upgrade runtime` will download `vmlinux.bix` via
tftp and restore the factory software.


## Disclaimer
Any damage to any person, any device are all your own responsibility. No
warranty or guarantee's can be had.
