## Arch User Repository

### `octoprint-venv` virtualenv package 

The dependencies from the official Arch Repos are too new for octoprint, therefore it is recommended to install in a python virtualenv, which just contains the correct/required dependency versions.

Instead of going through the manual installation, you can use the [octoprint-venv AUR package](https://aur.archlinux.org/packages/octoprint-venv/) to do this.
It will automatically install into a virtualenv placed in `/opt/octoprint`, create an specific octoprint user with the needed permissions and the systemd `octoprint.service`. 

### `octoprint` package using system python dependencies 

If you want to install OctoPrint without an virtualenv, you can use the [octoprint AUR package](https://aur.archlinux.org/packages/octoprint/)

Please keep in mind that this is not the officially supported way, this AUR package uses patches to support newer versions of dependencies that the stable version of OctoPrint would not support just yet. It is currently not maintained and outdated though, see [the AUR package's detail page](https://aur.archlinux.org/packages/octoprint/).


### Instructions

If you are using an AUR helper like yaourt, simply install the `octoprint-venv` or `octoprint` package. If not, proceed as follows:

1. Install the `base-devel` group and the `git` package: `pacman -S base-devel git`

2. Clone the `octoprint` AUR sources: `git clone https://aur.archlinux.org/octoprint.git`

3. Enter the cloned repository: `cd octoprint`

4. Start building and installing the `octoprint` package: `makepkg -si`

For more detailed information take a look at the [Arch Wiki](https://wiki.archlinux.org/index.php/Arch_User_Repository#Installing_packages).

## Manual installation
### Basic setup

For the basic package you'll need Python 2.7, VirtualEnv, and GCC (`pacman -Sy python2 python2-virtualenv gcc`). OctoPrint's dependencies will be installed by the `setup.py` script:
```
$ cd ~

($ means user shell, # means root shell)
```

Download source:
```
$ git clone https://github.com/foosel/OctoPrint.git
```
or
```
$ wget https://github.com/foosel/OctoPrint/archive/master.zip
$ mkdir OctoPrint
$ unzip master.zip OctoPrint
```

Install:
```
$ cd OctoPrint
$ virtualenv -p /usr/bin/python2 venv
$ ./venv/bin/python setup.py install
```
You may need to add the your user to the group `uucp` so that the user can access the serial ports (you will need to re-login):
```
# gpasswd -a YOURUSER uucp
```

You should then be able to start the OctoPrint server:
```
$ ~/OctoPrint/venv/bin/octoprint
Running on http://0.0.0.0:5000/
```
### Running after boot.

Create a service:
```
# nano /etc/systemd/system/octo.service
```

Add to the file:
```
[Unit]
    Description=OctoPrint service

[Service]
    User=youruser
    ExecStart=full/path/to/bin/octoprint

[Install]
    WantedBy=multi-user.target
```
And enable:
```
# systemctl enable octo
# systemctl start octo
```