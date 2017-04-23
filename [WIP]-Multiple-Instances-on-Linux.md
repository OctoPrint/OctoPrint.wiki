###### This guide is a work in progress!

This is a complete guide for installing multiple instances of OctoPrint on a Linux distribution. While this method may work on a Raspberry Pi, the Pi (or at least the older ones) generally cannot handle more than one instance without stuttering prints. This guide assumes a systemd-based distro.

## Become root
If you find typing `sudo` for each command annoying, become root more permanently. If you know the root password or have set one, then type `su` and enter the password. If not, type `sudo su` and enter the current user's password. **All commands below will assume root unless otherwise specified.**

## System-wide dependencies
On Debian-based distros, this would be:
```bash
apt update
apt-get install python-pip python-dev python-setuptools python-virtualenv git libyaml-dev build-essential libjpeg8-dev imagemagick libav-tools libv4l-dev cmake nginx
```
Note: Depending on your distribution, you could get any newer or older version of the stable or mainline branch of Nginx. Add the appropriate repository [from their wiki](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/#official-debian-ubuntu-packages) to install the latest mainline or stable.
On OpenSUSE:
```bash
zypper refresh
zypper in python-pip python-setuptools python-virtualenv git libyaml libjpeg8-devel imagemagick libav-tools libv4l-devel cmake nginx
zypper in -t pattern devel_C_C++ devel_python
```

## Users
Each instance needs its own user, home folder, and group permissions.:
```bash
useradd -b /var -G dialout,tty -m -r octoprint1
useradd -b /var -G dialout,tty -m -r octoprint2
```
The webcam user won't need a home directory. We only need one user no matter the number of cameras since it doesn't rely on a set path in the home directory:
```bash
useradd -G video -M -r webcam
```
With this method, OctoPrint should be able to access its directory and the serial ports entirely. Self-update, addon installation, and file uploads should work fine. Restricting OctoPrint and the webcam streamer to unique, restricted users also adds security; if they ran as root, then a user could exploit the entire system should a vulnerability be found.

## OctoPrint
You should now be able to logon as each user
```bash
su - octoprint1
```
Once in `octoprint1`'s shell:
```bash
git clone https://github.com/foosel/OctoPrint.git
cd OctoPrint
virtualenv venv
./venv/bin/pip install pip --upgrade
./venv/bin/python setup.py install
mkdir ~/.octoprint
```
Then exit back to root:
```bash
exit
```

## OctoPrint Service
Next, create a systemd service file to start OctoPrint at boot:
###### WIP

## Control Service from OctoPrint
Since OctoPrint is not running as root, it does not have permission to start and stop services. Install `sudo` with your distribution's package manager if it is not already installed (usually not installed if you set a root password at initial OS installation"). With `sudo` installed, we can edit the sudoers file:
###### WIP

## Camera
Ironically, the easiest and most reliable way to install MJPEG-Streamer on is to use the Pi version:
Back out of root to download and build in your home directory:
```
exit
```
###### WIP

## Webcam Services
The webcam streamer needs to start at boot as well.
###### WIP

## Reverse Proxy
Nginx can be used as a reverse proxy to wrangle the OctoPrint installations and webcams onto one port and path structure. For newer Nginx installations, Nginx will use config files found in `/etc/nginx/conf.d/`. Older installations will use files in `/etc/nginx/sites-enabled/`. The next bit will assume the newer path structure; please alter the commands accordingly.
First, rename the default config file to disable it:
```
mv /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf.orig
```
###### WIP

## Firewall/Hardening
This step is only necessary if you plan to open your installation to the world (i.e. open a port on your router) or if your installation will be on an open or vulnerable network. You probably only need TCP ports 80 (HTTP for Nginx) and 22 (SSH) to be accessible at all times.
###### WIP