## The AUR way

If you want to install OctoPrint without an virtualenv, you can use the packaged version from the AUR. If you are using an AUR helper like yaourt, simply install the `octoprint` package. If not, proceed as follows:

1. Install the `base-devel` group and the `git` package: `pacman -S base-devel git`

2. Clone the `octoprint` AUR sources: `git clone https://aur.archlinux.org/octoprint.git`

3. Enter the cloned repository: `cd octoprint`

4. Start building and installing the `octoprint` package: `makepkg -si`

Please keep in mind that this is not the officially supported way, however, the AUR package uses patches to support newer versions of dependencies that the stable version of OctoPrint would not support just yet. Technically everything should work fine, if you encounter any issues it would be great if you could leave a comment on [the AUR package's detail page](https://aur.archlinux.org/packages/octoprint/).

## The Virtualenv way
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