This is a complete guide for installing multiple instances of OctoPrint on a Linux distribution. While this method may work on a Rapsberry Pi, the Pi (or at least the older ones) generally cannot handle more than one instance without stuttering prints.

### Become root
If you find typing `sudo` for each command annoying, become root more permanently. If you know the root password or have set one, then type `su` and enter the password. If not, type `sudo su` and enter the current user's password.

### Users
Each instance needs its own user, home folder, and permissions.
```bash

```