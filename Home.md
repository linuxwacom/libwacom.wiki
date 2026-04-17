libwacom is a library to identify graphics tablets and provide model-specific
information about them. It is essentially a database of tablet descriptions
with a C library wrapper that other software can query. Despite the name,
libwacom is not limited to Wacom -- it supports tablets from any vendor
including Huion, XP-Pen, Gaomon, ELAN, and many others.

## What libwacom does

The Linux kernel tells you that a tablet is connected and lets you interact
with it, but it doesn't know much about the physical device beyond the
basics. libwacom fills in the gaps. It can tell you things like: is this
tablet built into a laptop screen or is it an external drawing tablet? How
big is the drawing area? Which styli are compatible with this device? Does
it have a touch ring or touch strip? How many buttons does it have and where
are they?

This information is used by desktop environments and input stacks to
correctly configure the device. For example, GNOME and KDE use libwacom to
decide whether to map a tablet to a specific screen (built-in tablets should
be mapped to their own screen, not to all screens). libinput uses libwacom
to know when to rotate a tablet for left-handed use, and to associate touch
and pen devices that are part of the same physical tablet.

libwacom also ships SVG layout files that describe the visual appearance of
tablets -- where the buttons are, where the touch rings are, etc. These are
used by applications like the GNOME Wacom settings panel to show a picture
of your tablet.

## What libwacom does not do

libwacom does not make your tablet work. It has no effect whatsoever on
whether pen input, buttons, or touch are functional. If your tablet doesn't
work at all -- no cursor movement, no pen input, nothing -- then the problem
is in the kernel driver, not in libwacom. See [[Troubleshooting]] for
guidance on where to look.

libwacom also does not configure your tablet. It only provides information
that other software (libinput, GNOME, KDE) uses to configure it. You cannot
change tablet behavior by editing libwacom's data files.

## Quick start

If you're here because your tablet works but isn't showing up correctly in
your desktop settings, or isn't mapped to the right screen, the most likely
problem is that libwacom doesn't have a description file for your device.
Run `libwacom-list-local-devices` to
[[check if your device is recognized|Check device support]]. If it isn't,
you need to [[add a tablet definition file|Adding a new device]].

## Links

The source code and issue tracker are at
https://github.com/linuxwacom/libwacom. API documentation is available at
https://linuxwacom.github.io/libwacom/.

Peter Hutterer is the current libwacom maintainer. Please use the
[issue tracker](https://github.com/linuxwacom/libwacom/issues) for bugs and
feature requests rather than sending email.
