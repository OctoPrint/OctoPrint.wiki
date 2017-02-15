### Basic setup

For the basic package you'll need Python 2.7, VirtualEnv, and Gcc (`pacman -Sy python2 python2-virtualenv gcc`). OctoPrint's dependencies will be installed by the `setup.py` script:
```bash
    $ cd ~
```
Download source:
```bash
    $ git clone https://github.com/foosel/OctoPrint.git
```
or
```bash
    $ wget https://github.com/foosel/OctoPrint/archive/master.zip
    $ mkdir OctoPrint
    $ unzip master.zip OctoPrint
```
Install:
```bash
    $ cd OctoPrint
    $ virtualenv venv
    $ virtualenv -p /usr/bin/python2 venv
    $ ./venv/bin/python setup.py install
```
You may need to add the your user to the ***uucp*** so that the user can access the serial ports, reboot will be necessary:
```bash
    $ gpasswd -a user group
```

You should then be able to start the OctoPrint server:
```bash
     $ ~/OctoPrint/venv/bin/octoprint #Running on http://0.0.0.0:5000/
```
### Running after boot.

Create a service:
```bash
    $ nano /etc/systemd/system/octo.service
```
Add to the file:
```bash
[Unit]
    Description=Octo service

[Service]
    User=youruser
    ExecStart=full/path/to/octoprint

[Install]
    WantedBy=multi-user.target
```
And enable:
```bash
   $ systemctl enable octo
   $ systemctl start octo
```