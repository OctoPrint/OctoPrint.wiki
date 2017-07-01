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
$ nano /etc/systemd/system/octo.service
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