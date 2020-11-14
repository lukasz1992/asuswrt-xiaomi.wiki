This page will describe how to install AsusWrt from various images.

## Why is this not easy task

Xiaomi implements custom flash mapping for NAND, different than AsusWRT.
To complicate it more, both OpenWRT and Padavan firmwares have it different too.

## Previously it was simpler

Yes, but it depended on custom code I decided to remove, as I want to keep AsusWRT unmodified as much as possible.

## General instructions

You need shell access to the router

## NAND flash - how to do it

One common thing is have to upload firmware file (trx) to the router to file /tmp/firmware.trx.

Then split it correctly and flash each part in specific order - it depends on available partitions.
Instruction depends on current firmware:

### OpenWRT

Assuming you booted OpenWRT from flash, bootloader must have been switched to second kernel partition.
You should flash it from failsafe - to be sure no process writes to flash.

`dd if=/tmp/firmware.trx of=data bs=4194304 count=1`
`mtd write data kernel`
`dd if=/tmp/firmware.trx of=data bs=4194304 skip=1`
`mtd -r write data ubi`

### OEM Xiaomi firmware

Assuming you got shell access, bootloader must be switched to second kernel partition.

`nvram set flag_try_sys1_failed=1`
`nvram commit`
`mtd erase linux`
`dd if=/tmp/firmware.trx of=data bs=4194304 count=1`
`mtd write data linux2`
`dd if=/tmp/firmware.trx of=data bs=4194304 skip=1`
`mtd -r write data RootFS`

### Padavan

This is the most complicated, as there are 4 parts and /tmp is not large enough to fit these parts

`nvram set flag_try_sys1_failed=1`
`nvram commit`
`mount /tmp -o remount,size=64M`
`dd if=/tmp/firmware.trx bs=65536 skip=400 of=data`
`mtd_write write data RWFS`
`dd if=/tmp/firmware.trx bs=65536 skip=336 count=64 of=data`
`mtd_write write data Storage`
`dd if=/tmp/firmware.trx bs=65536 skip=320 count=16 of=data`
`mtd_write write data Config`
`dd if=/tmp/firmware.trx bs=65536 count=320 of=data`
`mtd_write write data Firmware_Stub`
`reboot -f`

# SPI flash

Nobody reported a problem with SPI flash, so it is probably much easier.
Please open a ticket if you want to help me with that