#Known Issues

These are the known workarounds and troubleshooting steps for installing OctoPrint on Android through Debian Kit. 

For the full table of contents:

[Installation Guide](https://github.com/foosel/OctoPrint/wiki/Installation-on-Android-through-Debian-Kit)

[Known Issues](https://github.com/foosel/OctoPrint/wiki/Known-Issues-on-Debian-Kit) (This page!)


If Google and the installation pages can't help you, **PM me on [reddit](https://www.reddit.com/message/compose?to=tbladykas&subject=OctoPrint%20on%20Android)**.


***



### Dead Repos (andromize/andromize-lxde won't install)

Edit `/etc/apt/sources.list.d/sven-ola.list` to _only_ have these two lines:

>`deb http://sven-ola.commando.de/repo jessie main`
>
>`deb-src http://sven-ola.commando.de/repo jessie main`

Afterwards, run `apt-get update && apt-get upgrade && apt-get install andromize andromize-lxde`



### Upstart issues (Precise only..?)

If you get "initctl: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection Refused", run these:

`sudo dpkg-divert --local --rename --add /sbin/initctl`

`ln -s /bin/true /sbin/initctl`



### Passwd issues, Cannot change user password (Precise only...?)

If you get something like "passwd: u:r:init:s0 is not authorized to change user password", temporarily set SELinux to permissive by running:

`echo 0 > /sys/fs/selinux/enforce`. 



### When running dpkg or apt-get, you get "Cannot get security labeling handle: no such file or directory"

Again, SELinux issue. Just bypass it through `mount -o remount,ro /sys/fs/selinux`.



### Cannot access system properties via ANDROID_PROPERTY_WORKSPACE 
This should just be a harmless error code during startup (related to the androresolvd package), ignore it.

### Useradd: group 1004 does not exist (when installing andromize-lxde)
Came in handy: http://android-dls.com/wiki/index.php?title=Android_UIDs_and_GIDs

1. Edit /etc/group 
2. Find the line `input:x:101:` (or whatever it might be, just find the "input" group line)
3. Change it to `input:x:1004:`

### No access to the internet when not running as root (Squeeze/Precise only...?)
Add yourself to group `inet` by running `adduser <your username> inet`.

### Can't access XRDP after rebooting
* Add yourself to group `xrdp` by running `adduser <your username> xrdp`.
* Run `echo lxsession -s LXDE -e LXDE > ~/.xsession`

### You get a grey screen after logging in through XRDP 
* Run `echo lxsession -s LXDE -e LXDE > ~/.xsession`.

### "Failed to open connection to 'system' message bus" (when installing dbus or avahi-daemon)
Run `sudo apt-get --reinstall dbus avahi-daemon`


***


****IF YOU'RE USING EXTERNAL SD CARD OR USB STORAGE, make sure to unmount them first in Settings>Storage.****


To completely restart XRDP/TightVNC:

> ./bootdeb
>
> service xrdp stop
>
> xrdp -kill
>
> vncserver kill :1
>
> vncserver kill :2
>
> rm -f /var/run/xrdp/*.pid
>
> rm -f /root/.vnc/*.log
>
> rm -f /tmp/.X1-lock
>
> rm -f /tmp/.X11-unix/X1
>
> vncserver
>
> service xrdp start

Or Just reinstall it.

>mount -o remount,ro /sys/fs/selinux
>
>sudo apt-get purge andromize andromize-lxde
>
>sudo apt-get install andromize andromize-lxde
