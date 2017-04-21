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

## Camera
Ironically, the easiest and most reliable way to install MJPEG-Streamer on is to use the Pi version:


## Services
OctoPrint should start at boot 

###### WIP