## Debian Kit installation on Android

Table of Contents!

[Installation Guide](https://github.com/foosel/OctoPrint/wiki/Installation-on-Android-through-Debian-Kit) (This page!)

[Known Issues](https://github.com/foosel/OctoPrint/wiki/Known-Issues-on-Debian-Kit)

### Notices, Disclaimers and Tips:

1.  ***You need your device rooted.***

2. This is an OctoPrint _server_ install. That means you are installing _the server itself on your phone_ (so use a spare phone!). I recommend an OTG cable to connect your phone directly to your printer.

3. If you're planning to run this for any decent amount of time, and you're actually seriously considering this to use, I would recommend a USB hub (4 ports or higher, **powered!!**), and either a wireless charging solution **or a hub that can charge the phone while using OTG functionality**. 

4. This has the potential to screw a _ton_ of things up in your device. Due to the nature of this install, if you go out of your way and try to mess with something, you can completely and irreplacebly damage your phone. Don't go poking around in the EFS partitions or modifying system files that actually turn out to be your IMEI.

5. If you didn't notice, this is experimental, and a work in progress! I don't think anyone has ever tried this before, so really, it's just me writing this guide. If you need better help, **PM me on [reddit](https://www.reddit.com/message/compose?to=tbladykas&subject=OctoPrint%20on%20Android) or something.**


***

## Installation Guide

###[This page](http://sven-ola.commando.de/repo/debian-kit-en.html) goes over everything you'll need to do to get started.

Here is the repository for the files: http://sven-ola.commando.de/repo/

Note: the guide is a bit outdated; the `debian-kit-1-6-testing.shar` file allows you to install much newer distributions than the guide goes over. 

For this guide, you will install the `jessie` distribution of Debian. I recommend the 2GB size (max) just to have enough room to install everything comfortably and have ~1GB of space free. However, installation on an SD Card (32GB max) is also possible.

If anything goes screwey during the installation (which I know it will...), Google and the [Known Issues](https://github.com/foosel/OctoPrint/wiki/Known-Issues-on-Debian-Kit) page are your friends.

## OctoPrint Installation

**What you'll see after Debian Kit installation**
![](https://i.imgur.com/BkZqTUM.png)

Once you have finished installing Debian Kit (and checked out the [Known Issues](https://github.com/foosel/OctoPrint/wiki/Known-Issues-on-Debian-Kit) page, finished installing your DE, added a new user, and logged in remotely, you can now install OctoPrint. I followed [Setup on a Raspberry Pi running Raspbian](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian) and the process was extremely smooth. 

Make sure to install it _in your home directory_, otherwise OctoPrint will complain about running as root and refuse to run.


***

## Webcam Setup (IP Webcam)

You're gonna need to download something like [IP Webcam](https://play.google.com/store/apps/details?id=com.pas.webcam) to run as an app in Android. Then you would just substitute the stream IP address into your config.yaml instead of using mjpg-streamer.

However, this comes with some very obvious cons. 

1. Lower powered phones tend to turn into potatos after a while (read: you literally can't open some types of apps), so this would be kinda risky, as one of the first things to be pushed out of memory would likely be this. 
2. This takes up much more CPU usage than `mjpg-streamer`. And more memory. If you care about resources (again, with a low-powered device), you can experiment with this, but I would recommend an external webcam for best results.

Since I feel like people would value their camera access, I wouldn't really recommend method this unless you have a moderately powerful phone.

## `mjpg-streamer` Setup

Alright, this one should be a little easier. To my knowledge, it's extremely hard to get the in-built cameras (front facing or rear) running though this method. (There's a french Debian discussion board that tried it, but no luck). So, this section will concern running a USB webcam, through a hub. 

Once you remote in to your Debian installation, run `lsusb` and `ls /dev/video*` **with only an OTG cable or hub attached**. You are looking for the differences of when you plug in a webcam.

**Example of readouts without webcam attached**

![](http://imgur.com/KYV1mbM.png)


**Example of readouts with webcam attached**

![](http://imgur.com/L7G8yQu.png)

The sample `mjpg-streamer` arguements should look something like:

`./mjpg_streamer -i "./input_uvc.so" -o "./output_http.so"`.

Howver, the sample configuration will _not_ suit us. So, using the /dev/video* device we found earlier, we will modify the argument to look something like this: 

`./mjpg_streamer -i "./input_uvc.so -d /dev/video3 -r 640x480 -f 30 -q 85" -o "./output_http.so"`.

This is just standard config for any UVC MJPG webcam, streaming at 480p 30fps at 85% quality. For a more comprehensive list of tweaks, workarounds, and for other arguments, see the [Webcams Known To Work](https://github.com/foosel/OctoPrint/wiki/Webcams-known-to-work) and the [MJPG-Streamer configuration](https://github.com/foosel/OctoPrint/wiki/MJPG-Streamer-configuration) page.

# You're finished!

If you successfully get OctoPrint and `mjpg-streamer` working, you're basically done. 

For the more advanced user, you could just set this up as a headless configuration running two separate instances of `screen`. However, being that the CPU usage on my Galaxy S3 (d2spr) only peaked at 20% running OctoPrint, LXDE, and `mjpg-streamer` at the same time, the overhead on the phone from the DE was simply negligible enough to keep it. And it makes installation much easier, being you can remote in through a desktop and finish it just like a regular Linux install.

**Victory Screen!**

![](http://imgur.com/N6cK4IJ.png)
