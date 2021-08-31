Follow the steps below if your tablet works but does not show up in the GNOME Control Center. 

## My tablet doesn't work

This is not a libwacom issue, it's either in [the kernel](https://github.com/linuxwacom/input-wacom) or in [the xf86-input-wacom driver](https://github.com/linuxwacom/xf86-input-wacom). libwacom is a glorified database for information that the kernel device does not provide (e.g. whether it is integrated into the screen or not). libwacom has no effect on whether the device works or not.

## libwacom-list-devices

Run this command to see all devices currently supported by libwacom.
```
$ libwacom-list-devices
devices:
- { bus: 'usb',       vid: '0x04f3', pid: '0x2072', name: 'ELAN 2072' }
- { bus: 'usb',       vid: '0x056a', pid: '0x0010', name: 'Wacom Graphire' }
- { bus: 'usb',       vid: '0x056a', pid: '0x0011', name: 'Wacom Graphire2 4x5' }
- { bus: 'usb',       vid: '0x056a', pid: '0x0012', name: 'Wacom Graphire2 5x7' }
...
```
The output of the file is YAML, use tools like `yq` to search for or print specific information.

## libwacom-list-local-devices

Run this command to check whether your device is detected by libwacom.

The output of this command should include all connected devices, e.g.
```
$ libwacom-list-local-devices
devices:
- name: 'Wacom Intuos Pro M'
  bus: 'usb'
  vid: '0x056a'
  pid: '0x0357'
  nodes: 
  - /dev/input/event24
  - /dev/input/event23
  - /dev/input/event22
```

If the device is not found but works otherwise, you will need to add a [tablet data file](https://github.com/linuxwacom/libwacom/blob/master/data/) for your device. The easiest approach is to search for an existing data file that is of a similar model and copy+modify that file. The most important lines are `Name` and `DeviceMatch`. Both need to be correct and must match the device (use `evtest` or `evemu-record` to get the required information from the device).

It is sufficient to add the new `.data` to the installation folder (`/usr/share/libwacom`). If the file is correct, `libwacom-list-local-devices` will show the device. If so, please add the file to the git tree and submit a [pull request](https://github.com/linuxwacom/libwacom/pulls). If the tablet is one with buttons, please also add the matching [svg file](https://github.com/linuxwacom/libwacom/tree/master/data/layouts).


## Error handling

### A .tablet file already exists, but my device isn't found

If the `your-model-name.tablet` file already exists but `libwacom-list-local-devices` does not show your device it is most likely missing the `DeviceMatch` for your device. Identify your match string (using `evtest` or `evemu-record`) and add the string to the semicolon-separated list. 

### Duplicate matches

The command may complain about duplicate matches, e.g.
```
 (libwacom-list-local-devices:2595): libwacom-CRITICAL **: Duplicate match of 'usb:056a:00d0' on device 'Wacom Bamboo Touch (2FG)'.
```

If you get this error you need to find the duplicate match in the `/usr/share/libwacom` data directory. grep for the match string (e.g. `usb:056a:00d0`) and identify which files include the string. Run `ls -l` to determine which file is newest and delete any older versions.

In most cases, duplicate matches happen when you install libwacom from source over an old version that was provided by your distribution. If two files provided by libwacom include the same string, however, please file an [issue](https://github.com/linuxwacom/libwacom/issues). If you edited a new file for your local tablet with the same match string, please consider adding your device match to existing file. If you installed libwacom from source and the duplicate is in a distribution-provided file, you may need to remove it in favor of the libwacom version (but keep a backup copy until you know removing the file has not caused problems).

## Special Cases
The third generation Wacom Intuos received a firmware update to enable Android support. This support was added using the generic HID driver in Android (Android doesn't usually ship with the Wacom driver). This update sees the firmware now "detecting" if it is connected to an Android system. If the tablet thinks it is connected to an Android system, it will show the system a 2d1f Vendor ID (VID), and thus libwacom (and the Control Center) will not recognize the tablet. Unfortunately this detection mechanism will in some cases identify a Linux system as an Android one. To manually put the tablet back into its original mode (056a VID), hold down buttons 1 & 4 for N number of seconds.

A list of devices affected by the 2d1f VID problem:

| Name  | Model Name | VID:PID |
| ------------- | ------------- |------------- |
| Wacom Intuos M  | CTL-6100  |056a:0375  |
| Wacom Intuos BT M  | CTL-6100WL  |056a:0378  |
| Wacom Intuos S  | CTL-4100  |056a:0374  |
| Wacom Intuos BT S  |CTL-4100WL  |056a:0376  |

This detection occurs due to a signal sent by the fwupd package. If you are sure that you have no other packages or hardware that depends on it, you can disable it using the following commands:
```
sudo systemctl stop fwupd.service
sudo systemctl disable fwupd.service
sudo systemctl mask fwupd.service
```