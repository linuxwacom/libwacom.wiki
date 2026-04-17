## Getting the source

Clone the git repository:
```
$ git clone https://github.com/linuxwacom/libwacom.git
```

Release tarballs are available at
https://github.com/linuxwacom/libwacom/releases.

## Dependencies

On Ubuntu, enable the "Source code" repository in Software & Updates, then:
```
$ sudo apt-get install build-essential && sudo apt-get build-dep libwacom
```

On Fedora:
```
$ sudo dnf builddep libwacom
$ pip install libevdev pytest
```

On other distributions, check the
[CI workflow](https://github.com/linuxwacom/libwacom/blob/master/.github/workflows/main.yml)
for the list of build dependencies. The key libraries are GLib 2.0,
libgudev 1.0, and libevdev. The test suite additionally needs Python 3 with
the `libevdev`, `pyudev`, and `pytest` packages.

## Building

libwacom uses the Meson build system:
```
$ meson setup builddir
$ meson compile -C builddir
$ meson test -C builddir
```

This builds the library and runs the test suite. The `builddir/` directory
contains all build artifacts and can be deleted safely at any time.

To install system-wide (if you need to):
```
$ meson setup builddir --prefix=/usr
$ meson compile -C builddir
$ sudo meson install -C builddir
```

To uninstall, run `sudo ninja -C builddir uninstall` and then reinstall
your distribution's libwacom package to make sure all the files are back in
place.

## A note about installing from source

Your distribution almost certainly ships a version of libwacom already.
Installing from source on top of it can cause problems because the data file
names may have changed between versions, leading to duplicate `.tablet`
files and confusing errors.

If you just need to test a new `.tablet` file for a device, you do not need
to build or install libwacom from source. Copy the file to `/etc/libwacom/`
and run `libwacom-update-db` instead -- see [[Adding a new device]] for the
full procedure.

If you do install from source, make sure to uninstall your distribution's
libwacom packages first to avoid duplicates. On Ubuntu:
```
$ apt list --installed | grep libwacom
$ sudo apt remove <packages from above>
```

On Fedora:
```
$ rpm -qa | grep libwacom
$ sudo dnf remove <packages from above>
```

After installing from source, check for duplicate tablet files:
```
$ libwacom-list-local-devices
```
If this prints warnings about duplicate matches, see
[[Troubleshooting#duplicate-matches]].
