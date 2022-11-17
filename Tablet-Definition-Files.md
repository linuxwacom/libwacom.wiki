If you have a Wacom tablet and it is not yet in `libwacom/data`, send us a definition file for your tablet. 

This will assist applications in *configuring* it because they can then access the metadata in libwacom about your device. Note that the libwacom data files do not make the stylus work, this is merely about adding extra information for better configuration.  See the [wacom.example](https://github.com/linuxwacom/libwacom/tree/master/data/wacom.example) file for explanations of the requested data and its format.

## Gathering sysinfo

The first step to a new tablet data file is to gather information about the device with the  [`sysinfo.sh` script](https://github.com/linuxwacom/wacom-hid-descriptors).

```
$ bash <(curl -s https://raw.githubusercontent.com/linuxwacom/wacom-hid-descriptors/master/scripts/sysinfo.sh)
Gathering system and tablet information. This may take a few seconds.
  * General host information...
  * Kernel driver information...
  * Kernel device information...
     - /sys/devices/LNXSYSTM:00/LNXSYBUS:00/MSFT0101:00...
     - /sys/devices/pci0000:00/0000:00:14.0/usb1/1-4/1-4:1.0/0003:045E:07A5.0001...
     - /sys/devices/pci0000:00/0000:00:14.0/usb1/1-4/1-4:1.1/0003:045E:07A5.0002...
     - /sys/devices/pci0000:00/0000:00:14.0/usb1/1-4/1-4:1.2/0003:045E:07A5.0003...
     - /sys/devices/platform/MSFT0101:00...
     - udev...
  * Unbinding devices...
  * Rebinding devices...
  * Userspace driver information...
  * Userspace device information...
  * Device display information...
  * System logs...
  * System config files...
  * Desktop configuration data...
  * Removing identifying information...
  * Tarball generation...
Finished. Data available in '/tmp/sysinfo.nFg5aWRPW1.tar.gz'
```

As shown above, the script collects data about the tablet and attempts to generate a `.tablet` file. The resulting tarball should be submitted to the [wacom-hid-descriptors repository](https://github.com/linuxwacom/wacom-hid-descriptors). Please see the `README` in that repository for more details.

The `.tablet` file *must* contain the name of and a link to the sysinfo tarball uploaded to that repository.

If the script fails to auto-generate a `.tablet` file, please check the [existing data files](https://github.com/linuxwacom/libwacom/tree/master/data) for existing files that may be similar to your device. In many cases, it's possible to take a `.tablet` file from a previous version of the device and copy+modify it for your device. See the example below for guidance on the various supported keys.

## Example tablet file

The definition file `intuos4-8x13.tablet` demonstrates a "completed" one:
<pre>
# Wacom
# Intuos4 Large
# PTK-840
#
# sysinfo.1234abcd
# https://github.com/linuxwacom/wacom-hid-descriptors/issues/1234
#
# Button Map:
# (A=1, B=2, C=3, ...)
#
#    *-----------------------*
#    |                       |
#  B |                       |
#  C |                       |
#  D |                       |
#  E |                       |
#  A |        TABLET         |
#  F |                       |
#  G |                       |
#  H |                       |
#  I |                       |
#    |                       |
#    *-----------------------*
#
# LED Map:
# (XY=Bank X, LED Y)
#
#     *-----------------------*
#     |                       |
#  00 |                       |
#  01 |                       |
#  02 |        TABLET         |
#  03 |                       |
#     |                       |
#     *-----------------------*
#

[Device]
Name=Wacom Intuos4 8x13
DeviceMatch=usb:056a:00ba
Class=Intuos4
Width=13
Height=8
Styli=0x802;0x80c;0x804;0x80a;0x40802;0x4080a;0x902;0x90a;0x20802;0x806;0x006;

[Features]
Reversible=true
Stylus=true
Ring=true
Buttons=9
BuiltIn=false

[Buttons]
Left=A;B;C;D;E;F;G;H;I

OLEDs=B;C;D;E;F;G;H;I

Ring=A
RingNumModes=4
</pre>

The above is just an example, look at `git log -p data/` for previous patches (e.g. [this commit](https://github.com/linuxwacom/libwacom/commit/dfc3c9a454ebb37cc4a613727ce8a141fe99a211)) and emulate what they do.

For devices that already exist in libwacom but have a new VID/PID, adding a new `DeviceMatch` to the existing file is sufficient.

Submit your patch as a [pull request](https://github.com/linuxwacom/libwacom/pulls) on Github.
