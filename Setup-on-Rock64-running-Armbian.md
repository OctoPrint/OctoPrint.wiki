**Note**: This guide assumes, that you got your Rock64 fresh out of the box without u-boot installed. If you have uboot already installed see further down for getting Armbian ready and installing Octoprint.

----

**Important:** This guide expects you to have a basic grasp of the Linux command line and flashing of images to sdcards etc.

This is **not** a "Linux for Beginners guide" more like Linux for Medium-Knowledge pleople :-)
Also it is assumed you want to use the SD-Card, for other options like emmc see the ROCK64 forums or google.

***

The following setup guide was created based on my experiences with ROCK64 4gb model. 

Basic workflow
-----------

**Note**: As of now (Nov 2018), many SD-Card images have problems booting up on the 4GB model of the Rock64. This is a known issue. However, there are workarounds (used here) for this. 

1. We will flash U-boot bootloader on the Rock64 so we can boot from all available options on the Rock (EMMC, USB,SD-card and Network)
2. We will install Armbian image and configure it.
3. Install of octoprint
4. Webcam for octoprint

# 1. Flash U-boot
-----------
We will use the openmediavault image as a solution here to successfully boot up the ROCK as other images require u-boot (wich is not present at the moment) or do not boot up in the 4gb model.

## Flash image to sd
First download this image: stretch-openmediavault-rock64-0.7.8-1061-armhf.img
You can get it here: https://github.com/ayufan-rock64/linux-build/releases/download/0.7.8/stretch-openmediavault-rock64-0.7.8-1061-armhf.img.xz

then you need to extract it with:
`xz -d stretch-openmediavault-rock64-0.7.8-1061-armhf.img.xz`

Now you can use different methods to get this thing to the sd-card. I used the pine-installer (AppImage) but you can also dd it to the sd-card or use etcher.

## Get access
Now mount the sdcard and change in `/etc/ssh/sshd_config`  `PermitRootLogin` to `yes`. Save the file.

The trick here is that openmediavault does not allow root login with ssh and the user is has created (admin) does not have privileges to use ssh. So you are basically locked out.

#### Reset passwords
Another thing that happened to me was, that the password supplied on the homepage did not match with the one in the image. I hope it gets changed but if it also happens to you here is how to fix that.

Open '/etc/shadow' and look for root and admin. Replace the the string between : and : with this: "$1$salty$SzJsU4qDcXp536Acnlp6I." without quotation marks. Safe the file. 

Now the password for root and admin are both: password

Unmount the sd-card and place it in the Rock.

Boot it up.

## Flashing the u-boot bootloader

Now you can go to the ip-adress of the rock and load the webpage. You sould see the openmediavault homepage. Login if you want (admin/password) and check if ssh is indeed enabled for root.

Now ssh to the rock and log in.

If you are successfully logged in, download the flash tool:

`wget https://github.com/ayufan-rock64/linux-u-boot/releases/download/2017.09-rockchip-ayufan-1035-gd646df03ac/u-boot-rockchip-rock64-2017.09-rockchip-ayufan-1035-gd646df03ac.deb`

As root: `rock64_write_spi_flash.sh`

Wait till finished and don't switch your rock off.

Now we have u-boot and can boot from many devices and we are finished with the first part :-)

# 2. Armbian installation
-----------

Download the newest armbian image: Armbian_5.65_Rock64_Debian_stretch_default_4.4.162_desktop.img
You can get it here: https://www.armbian.com/rock64/

Flash to sdcard. Use dd or pine-installer.

Connect the Rock to a display and keyboard and boot it up.
First login is: root/1234

You need to change the password on first login and create a user. I choose **toni** as my username.

Overclock it a bit:
`sed -i "s/MAX_SPEED=.*/MAX_SPEED=1510000/" /etc/default/cpufrequtils`

And set the governor to `performance` in `/etc/rc.local`, add:

`echo performance | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`

Now as root start `armbian-config` and look into some areas:

-> Network -> Fixed ip -> Wlan password etc

-> Keyboard layout -> Choose what you like

-> Software -> remove cups if you like

-> Install the full Firmware package

-> SSH root login

# 3. Octoprint installation
-----------

Basically you can follow the normal Raspberry Pi - Raspian Guide from fossel. But there are a few snags you will hit along the road.

Install all the libraries for octoprint:

`apt install python-pip python-dev python-setuptools python-virtualenv git libyaml-dev build-essential virtualenv subversion libjpeg62-turbo-dev imagemagick ffmpeg libv4l-dev cmake`

After that execute this command:

`update-command-not-found`

Now follow the normal guide till you get to the section with the autostart of octoprint. This does not work with Armbian and you have to put this in `/etc/rc.local`:

`sudo -H -u toni /home/toni/OctoPrint/venv/bin/octoprint serve &`

`sudo -H -u toni /home/toni/scripts/webcam start`

Another thing is the command to restart octoprint. For this you need this little script here:
`restart_octo.sh`

> #!/bin/bash

> ALIVE=$(ps aux | grep octoprint | grep python2 | awk '{print }')

> kill $ALIVE

> sleep 1

> /home/toni/OctoPrint/venv/bin/octoprint serve  > /dev/null 2>&1 &

# 4. Webcam
------------
Use the normal guide from fossel. 

Here are just some notes:

For some reason it can happen, that octoprint does not find the path to ffmpeg. I assume it could be the virtualenv from python but im not sure. However after a few tries it did find the path.

Also note that the command i used in my raspi v2 für the USB camera options did not work so well on the rock.
I have a F100 Wide Cam and i ended up useing for the livestream: 

`camera_usb_options="-r 1024x720 -f 8 -y"`