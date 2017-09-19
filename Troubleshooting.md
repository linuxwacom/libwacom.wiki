
You can check the installation with 

<code>
 $ libwacom-list-local-devices
</code>

This command may give an error:

<code>
 $ libwacom-list-local-devices 
 (libwacom-list-local-devices:2595): libwacom-CRITICAL **: Duplicate match of 'usb:056a:00d0' on device 'Wacom Bamboo Touch (2FG)'.
</code>


If you get this error you need to delete the following files which shipped with your distro from an earlier version of libwacom: 

<pre>
 $ cd /usr/share/libwacom
 $ sudo rm bamboo-pen.tablet bamboo-craft.tablet bamboo-2fg.tablet bamboo-2fg-6x8.tablet bamboo-2fg-4x5.tablet
</pre>

These files have duplicate VID:PIDs, and cause the above error.



