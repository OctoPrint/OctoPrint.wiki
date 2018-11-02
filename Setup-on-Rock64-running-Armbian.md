**Note**: This guide assumes, that you got your Rock64 fresh out of the box without u-boot installed. If you have uboot already installed see further down for getting Armbian ready and installing Octoprint.

----

**Important:** This guide expects you to have a basic grasp of the Linux command line and flashing of images to sdcards etc.

This is **not** a "Linux for Beginners guide" more like Linux for Medium-Knowledge pleople :-)
Also it is assumed you want to use the SD-Card, for other options like emmc see the ROCK64 forums or google.

***

The following setup guide was created based on my experiences with ROCK64 4gb model. 

Basic workflow.
-----------

**Note**: As of now (Nov 2018), many SD-Card images have problems booting up on the 4GB model of the Rock64. This is a known issue. However, there are workarounds (used here) for this. 

1. We will flash U-boot bootloader on the Rock64 so we can boot from all available options on the Rock (EMMC, USB,SD-card and Network)
2. We will install Armbian image and configure it.
3. Install of Octoprint.
4. Webcam for octoprint

Flash U-boot
-----------
We will use the openmediavault image as a solution here to successfully boot up the ROCK as other images require u-boot (wich is not present at the moment) or do not boot up in the 4gb model.

## Flash image to sd
First download this image: stretch-openmediavault-rock64-0.7.8-1061-armhf.img
You can get it here: https://github.com/ayufan-rock64/linux-build/releases/download/0.7.8/stretch-openmediavault-rock64-0.7.8-1061-armhf.img.xz

then you need to extract it with:
`xz -d stretch-openmediavault-rock64-0.7.8-1061-armhf.img.xz`

Now you can use different methods to get this thing to the sd-card. I used the pine-installer (AppImage) but you can also dd it to the sd-card.

## Get access
Now mount the sdcard and change in `/etc/ssh/sshd_config`  `PermitRootLogin` to `yes`. Save the file.

The trick here is that openmediavault does not allow root login with ssh and the user is has created (admin) does not have privileges to use ssh. So you are basicly locked out.

#### Reset passwords
Another thing that happened to me was, that the password supplied on the homepage did not match with the one in the image. I hope it gets changed but if it also happens to you here is how to fix that.

Open '/etc/shadow' and look for root and admin. Replace the the string between : and : with this: "$1$salty$SzJsU4qDcXp536Acnlp6I." without quotation marks. Safe the file. 

Now the passord for root and admin are both: password

unmount the sd-card and place it in the Rock.

Boot it up.

## Flashing the u-boot

Now you can go to the ip-adress of the rock and load the webpage. You sould see the openmediavault homepage. Login if you want (admin/password) and check if ssh is indeed enabled for root.

Now ssh to the rock and log in.

If you are successfully logged in, download the flash tool:

`wget https://github.com/ayufan-rock64/linux-u-boot/releases/download/2017.09-rockchip-ayufan-1035-gd646df03ac/u-boot-rockchip-rock64-2017.09-rockchip-ayufan-1035-gd646df03ac.deb`


