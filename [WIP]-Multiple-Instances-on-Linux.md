This is a complete guide for installing multiple instances of OctoPrint on a Linux distribution. While this method may work on a Raspberry Pi, the Pi (or at least the older ones) generally cannot handle more than one instance without stuttering prints. This guide assumes a systemd-based distro.

### Become root
If you find typing `sudo` for each command annoying, become root more permanently. If you know the root password or have set one, then type `su` and enter the password. If not, type `sudo su` and enter the current user's password. **All commands below will assume root unless otherwise specified.**

### Users
Each instance needs its own user, home folder, and group permissions.:
```bash
useradd -b /var -G dialout,tty -m -r octoprint1
useradd -b /var -G dialout,tty -m -r octoprint2
```
The webcam user won't need a home directory. We only need one user no matter the number of cameras since it doesn't rely on a set path in the home directory:
```
useradd -G video -M -r webcam
```

###### WIP