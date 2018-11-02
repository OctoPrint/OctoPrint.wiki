**Note**: This guide assumes, that you got your Rock64 fresh out of the box with out u-boot installed. If you have uboot already installed see further down for getting Armbian ready and installing Octoprint.

----

**Important:** This guide expects you to have a basic grasp of the Linux command line and flashing of images to sdcards etc.

This is **not** a "Linux for Beginners guide".

***

The following setup guide was created based on my experiences with ROCK64 4gb model. 

Basic workflow.
-----------

**Note**: As of now (Nov 2018), many SD-Card images have problems booting up on the 4GB model of the Rock64. However, there are workarounds (used here) for this.

1. We will flash U-boot bootloader on the Rock64 so we can boot from all available options on the Rock (EMMC, USB,SD-card and Network)
2. We will install Armbian image and configure it.
3. Install of Octoprint.
4. Webcam for octoprint

Flash U-boot
-----------

First download this image: 
