
Libwacom is a library to help implement Wacom tablet settings.  It is intended to be used by client-programs that need model identification. It is already being used by the gnome-settings-daemon and the GNOME 3.4 Control Center Wacom tablet applet. In the future, the [xf86-input-wacom](https://github.com/linuxwacom/xf86-input-wacom) driver may use it as well.

## Purpose ##
Libwacom supplies metadata about Wacome tablets including whether or not they are connected to your system, the list of styli it supports, as well as information about the styli themselves.  In the past this information was only available within the drivers (as comments), exported in different ways (sysfs attributes), non-machine readable in public documentation, or, worst of all, hidden in Wacom's internal drivers for OS X or Windows.

For example the Wacom tablet applet UI uses information exported by libwacom such as:
* whether the tablet is built-in (Cintiq or tablet PC) or external
* which form factor it has and is it right or left-handed reversible
* the list of styli it supports
* for each stylus, its full name, the number of buttons, is there an eraser, what it looks like

After knowing what each tablet has to offer, a way to match the definitions to XInput devices, assign settings per-tablet, and importantly, switch stylus configuration when the user switches stylus was needed. This is done using the new GsdWacomDevice and GsdWacomStylus objects, shared between gnome-settings-daemon (which will apply the configuration) and gnome-control-center (which will set the configuration).

There are also a few debugging applications, such as list-wacom in gnome-settings-daemon, to show the attached GsdWacomDevices, or test-wacom in gnome-control-center, to test the display of tablets not available to you.

## Git Repository and Tar Files ##
To clone the git repository use: 
<pre>
     git clone https://github.com/linuxwacom/libwacom.git
</pre>

(legacy sourceforge git information)
<pre>
The git repository is [https://sourceforge.net/p/linuxwacom/libwacom/ci/master/tree/ located here].
To clone the git repository use:  git clone git://git.code.sf.net/p/linuxwacom/libwacom
The tar files are [http://sourceforge.net/projects/linuxwacom/files/libwacom/ located here].
</pre>

## Maintainer ##
Peter Hutterer is the current libwacom maintainer. Bastien Nocera is the original maintainer.

Please do not send email regarding bugs or feature requests to the maintainer. Use the [mailing lists](https://github.com/linuxwacom/input-wacom/wiki/Mailing-lists-and-Support) instead.


## Dependencies ##

Before building from git with ./autogen.sh, install the dependencies:

On Ubuntu:

<code>

sudo apt-get build-dep libwacom 

or 

sudo apt-get install libgudev-1.0-dev libxml++2.6-dev
</code>

On Fedora:

<code>
sudo yum-builddep libwacom </code>

<b>or</b>

<code> sudo dnf builddep libwacom </code>

On Centos 6:

<code> sudo yum install libgudev1-devel </code>

## Building ##

Depending on your system, you may find it helpful to use these commands

<code>
./autogen.sh --prefix=/usr --libdir=/lib64 <br>
make<br>
sudo make install<br>
</code>

On Ubuntu 16.04 instead use:

<code>
./autogen.sh --prefix=/usr --libdir=/usr/lib/x86_64-linux-gnu/<br>
</code>

for the first command in the above block.

##Data Files##

After building, copy the libwacom data files in to /usr/share/libwacom:

<code>
 sudo cp -r /home/<path>/libwacom/data/* /usr/share/libwacom/
</code>
or
<code>
 sudo cp -r /home/<path>/linuxwacom-libwacom/data/* /usr/share/libwacom/
</code>



