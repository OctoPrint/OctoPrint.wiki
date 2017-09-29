***

**This guide assumes you have your OpenWrt Platform setup to:**

**1. Run the Chaos Calmer version of OpenWrt (Also tested with Lede 17.01.2)**

**2. Connect to the internet through your home wifi network and allow access from other computers on your home wifi**

**3. Have external storage setup ([extroot](https://wiki.openwrt.org/doc/howto/extroot))**

**You also need a build tree of [Chaos Calmer](https://github.com/openwrt/openwrt/tree/chaos_calmer) which has been compiled with python, libyaml, and python-yaml enabled. You don't have to be running the image this produced but you will need some files from the sources. Your platform needs to be supported by [gcc](https://github.com/openwrt/packages/tree/master/devel/gcc) on OpenWrt.**
***

**Important:** This guide expects you to have a more than basic grasp of the Linux command line. In order to follow it you'll need to know:

  * how to issue commands on the shell,
  * how to edit a text file from the command line,
  * what the difference is between a user account (e.g. `octoprint`) and the superuser account `root`,
  * how to SSH into your OpenWrt platform,
  * how to use Git and
  * how to use the Internet to help you if you run into problems.

This is **not** a "Linux for Beginners guide", those can be found for example [here](http://elinux.org/RPi_Beginners) and [here](http://linuxcommand.org/learning_the_shell.php). For some Git basics please take a look [here](http://rogerdudler.github.io/git-guide/).

***

### Basic setup

OpenWrt will need some extra packages but most of OctoPrint's dependencies will be installed by the `setup.py` script:  

1. ssh into your OpenWrt platform and install some packages:

    \~# opkg update

    \~# opkg install python-setuptools python-pip gcc wget unzip tar picocom libyaml git diffutils shadow-groupadd shadow-useradd shadow-su sudo ca-bundle python-dev

2. Setup a group that can access the serial port (replace ttyS1 with the port you will be using below) and add a user for OctoPrint in this group:

    \~# groupadd dialout

    \~#chown root:dialout /dev/ttyS1; chmod a+w /dev/ttyS1

    \~#useradd -G dialout -m -d /home/octoprint -s /bin/ash octoprint

    \~#passwd octoprint

3. Add some symlinks that python wants to find and install virtualenv:

    \~#ln -s /usr/bin/gcc /usr/bin/ccache_cc

    \~#ln -s /usr/lib/gcc/mipsel-openwrt-linux-uclibc/4.8.3/libc.so.0 /usr/lib/libc.so.6

    \~#pip install virtualenv

4. From your desktop in the base of your build tree transfer some files to your OpenWrt platform:

    \$ scp -r staging_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/usr/include/python2.7 staging_dir/target-mipsel_24kec+dsp_uClibc-0.9.33.2/usr/include/yaml.h root@<your openwrt device's ip address>:/usr/include

target-mipsel_24kec+dsp_uClibc-0.9.33.2 will vary according to the cpu your OpenWrt platform uses, just enter "staging_dir/target" and use tab completion to find the right value.

5. Logout of your ssh session to the OpenWrt platform as root and log back in as octoprint (use the password you set at the end of step 2)

6. Download Octoprint and switch to the branch you want to use (1.3.4 is what I tested):

    \~$cd /home/octoprint

    \~$git clone https://github.com/foosel/OctoPrint

    \~$cd OctoPrint

    \~$git checkout 1.3.4

    \~$git checkout -b 1.3.4

7. Setup the virtual environment for OctoPrint:

    \~$virtualenv venv

    \~$source venv/bin/activate

8. python will use all available memory and choke when it tries to install Babel so install it separately:

    (venv) \~$cd /home/octoprint

    (venv) \~$wget https://github.com/python-babel/babel/archive/v2.4.0.tar.gz

    (venv) \~$tar xvf v2.4.0.tar.gz

    (venv) \~$cd /home/octoprint/babel-2.4.0/ && python setup.py install && python setup.py import_cldr && python setup.py install

9. You are finally ready to install Octoprint:

    (venv) \~$cd /home/octoprint/OctoPrint

    (venv) \~$python setup.py install

10. webassets ends up without any filters installed so uninstall and reinstall it:

    (venv) \~$pip uninstall webassets

    (venv) \~$pip install webassets

11. Give it a whirl:

    (venv) \~$ octoprint serve

It will take a few minutes to start up and then you should be able to connect to <your openwrt device's ip address>:5000 and get the OctoPrint webpage.

12. Set up /etc/rc.local to start OctoPrint when you reboot, rc.local likely has only 4 lines of placeholder text but if there are any commands leave them in place and put these commands before the placeholder text:

chown root:dialout /dev/ttyS1; chmod a+w /dev/ttyS1

sudo -u octoprint /home/octoprint/OctoPrint/venv/bin/octoprint daemon start

leave this at the end, MAKE SURE rc.local ends with exit 0

\# Put your custom commands here that should be executed once

\# the system init finished. By default this file does nothing.

exit 0
