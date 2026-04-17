libwacom ships a udev rules file (`65-libwacom.rules`) and a hardware
database file (`65-libwacom.hwdb`) that together ensure tablet devices are
properly tagged with udev properties like `ID_INPUT_TABLET=1`. These
properties are what tells the rest of the system that a given input device
is a tablet (rather than, say, a mouse or keyboard).

## How it works

When a device is plugged in, the udev rules file triggers a lookup in the
hardware database. The hwdb file is generated from the `.tablet` files at
build time by the `libwacom-update-db` tool. For each tablet, it creates
entries that match on the device's bus type, vendor ID, and product ID. The
matching device then gets tagged with the appropriate properties:
`ID_INPUT_TABLET=1` for the pen device, `ID_INPUT_TABLET_PAD=1` for the
pad, `ID_INPUT_TOUCHPAD=1` or `ID_INPUT_TOUCHSCREEN=1` for touch devices,
and so on.

The hwdb also explicitly tags keyboard and mouse nodes that share a USB ID
with a tablet as `ID_INPUT_TABLET=0`. This prevents libinput from treating a
Huion's keyboard-emulation node as a tablet device.

## Updating the rules for a new device

If you're adding a new device by placing a `.tablet` file in
`/etc/libwacom/`, you also need to update the hwdb so that udev knows about
the new device. This is what `libwacom-update-db` does:

```
$ libwacom-update-db /etc/libwacom
```

The tool generates a file called `66-libwacom.hwdb` (note: number 66, not
65) and copies it into the udev hwdb directory using sudo. The higher number
ensures it takes precedence over the distribution-shipped
`65-libwacom.hwdb`. It then runs `systemd-hwdb update` to rebuild the
compiled hwdb. After this, unplug and replug your device.

You do not need to manually edit the rules file or the hwdb file.

## Serial devices

Serial Wacom tablets (which use kernel names starting with `WACf` or `FUJ`)
are handled by a separate set of static rules in the rules file and don't go
through the hwdb lookup at all.
