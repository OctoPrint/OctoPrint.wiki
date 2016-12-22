While OctoPrint doesn't directly support webcams, using a webcam together with [`mjpg-streamer`](http://sourceforge.net/apps/mediawiki/mjpg-streamer/index.php?title=Main_Page) is the recommended procedure to get visual feedback.

If you have a webcam in use with `mjpg-streamer` that is not listed here already, please add it to help people get a grasp of what works.

You might have to play around with mjpg-streamer's [configuration parameters](https://github.com/foosel/OctoPrint/wiki/MJPG-Streamer-configuration) to get a cam to work. If so, please document the options you used here as well.

A webcam stream usually calls for the command `./mjpg_streamer -i "input_uvc.so $camera_usb_options" -o "output_http.so -w ./www"` where `camera_usb_options="-n -r VGA -f 5 -q 50"`, for example, has already been called (from the terminal or a script like /boot/octopi.txt or /etc/init.d/octoprint).

# Tested and works


| Camera | camera_usb_options="___" | Testers' Notes |
|--------|--------------------------|----------------|
| IP Camera | | (adding your external ip address and port into the stream url (e.g `http://224.127.1323.151:82/nphMotionJpeg?Resolution=640x480`) - [LocalSpice](https://github.com/LocalSpice) |
| Creative Live Cam Optia AF | | Tested on Raspberry Pi; only seems to work at 10-30fps and may not work with certain USB hubs - [daprice](https://github.com/daprice) |
| Creative Live! Cam Vista IM (VF0420) | | Tested on BeagleBone Black - [imrahil](https://github.com/imrahil) |
| Creative Live! Cam Sync HD (VF0770) | `-f 5 -r HD` | Tested on Nexx WT3020 running OpenWRT - [sanchosk](https://github.com/sanchosk) |
| Digitech 720p (Jaycar QC3203) | `-f 30 -r VGA -y` | Needed to disable webcamd and autorun script to get working. - [Flirtle](https://github.com/Flirtle) |
| GEMBIRD | `-f 15 -r 320x200 -y` | change `LD_LIBRARY_PATH=. ./mjpg_streamer -o "output_http.so -w ./www" -i "$input -y"` in /scripts/webcamdaemon - [Carsten3P](http://github.com/Carsten3P),  (19-2-2016) do not change any other setting except for /boot/octopi.txt - [Paco](http://github.com/JupaCreations) |
| GEMBIRD | `-r VGA -f 15 -y` | (13-may-2016) do not change any other setting except for /boot/octopi.txt - gzcwnk|
| Hercules Twist Webcam | | | Tested on Raspberry Pi standard settings - nwalkner |
| HP HD2300 | | Tested on Raspberry Pi standard settings - [c4sfer](https://github.com/c4sfer) |
| Kodak S101 Webcam (Jeilin Technology Corp) | `f 15 -r QVGA -y` | Tested on Raspberry Pi - [morriscode](https://github.com/morriscode) |
| Logilink UA0072a | `-r VGA -f 30 -y` | Simply add the variable to `/boot/octopi.txt`. Tested on Raspberry Pi - [raffaCH](https://github.com/raffaCH) |
| Logitech Quickcam E3500 | `-r QVGA -f 35` | Tested on Raspberry Pi - [foosel](https://github.com/foosel) |
| Logitech Quickcam for Notebooks Pro (model V-UAR38) | | Tested on Raspberry Pi - OneEyeLeft |
| Logitech Quickcam Pro 9000 on a Raspberry Pi | | default settings VGA pretty good - [voxSchurman](http://github.com/voxSchurman)  First Video: http://youtu.be/32B-ezaCKe8 - [jbarberillo](http://github.com/jbarberillo) |
| Logitech QuickCam Ultra Vision SE | | Tested on Raspberry Pi - [fractalclockwork](https://github.com/fractalclockwork) |
| Logitech Webcam C100 | | Tested on Raspberry Pi - [ModClovis] (https://github.com/modclovis) |
| Logitech Webcam C110 on a Raspberry Pi | `-q 75` | Using same start option as for the Playstation Eye, thanks to gluetolf - [rocket59](https://github.com/rocket59) |
| Logitech Webcam C160 | | Tested on Raspberry Pi - [AndrewBC] (https://github.com/AndrewBCN) |
| Logitech Webcam C170 | `-r 1024x760 -f 30` | Tested on Raspberry Pi. Add variable to /boot/octopi.txt. Runs in MJPG mode. - [Joske447] (https://github.com/Joske447) confirmed - ringsofdeath |
| Logitech Webcam C210 | | [Wabba2] (https://github.com/Wabba2) |
| Logitech Webcam C270 | | Tested on Raspberry Pi - [foosel](https://github.com/foosel), [stoneburner](https://github.com/stoneburner)
| Logitech Webcam C310 | | Tested on Raspberry Pi. Also works on raspberry pi zero with default octopi settings (~15% cpu with no print but camera on and octoprint running) as well as 1280x720 25fps (~35% cpu same scenario, ~50% if you bump it to 30fps) - [benhowes](https://github.com/benhowes), [ryanturner](http://github.com/ryanturner), [quixotic120](https://github.com/quixotic120) |
| Logitech Webcam C500 | `-r QVGA -f 30 -y` | Tested on Raspberry Pi - [mattgolt](https://github.com/mattgolt) |
| Logitech Webcam C525 | | Tested on Raspberry Pi - [R1p2u] (https://github.com/R1p2u), [weeheavy](https://github.com/weeheavy) | 
| Logitech Webcam C615 | `-r QVGA -f 30 -y` | Tested on Raspberry Pi - [gmit2](https://github.com/gmit2) |
| Logitech 1080p Webcam Pro C910 | | Tested on Raspberry Pi - [alexncus] (https://github.com/alexncus) |
| Logitech 720p Webcam C209 on a Raspberry Pi | | Tested on Raspberry Pi; works, but the camera cannot be focused. Focus stuck at ~ 300mm - [eovnu87435ds] (https://github.com/eovnu87435ds) |
| Logitech Webcam C920 | | Tested on Raspberry Pi - [ryanturner](http://github.com/ryanturner) |
| Microsoft Lifecam Cinema | | sometimes doesn't startup nicely on Linux/Raspbian, switched to a Logitech C270 - [foosel](https://github.com/foosel) |
| Microsoft LifeCam Cinema | `-r HD -f 20` | Tested on CubieBoard2 1280x720 @ 10-15fps - [chron0](https://github.com/chron0) |
| Microsoft Lifecam HD-3000 | `-r HD -f 20` | Wade Hovind, can't get it to work - [byteborg](https://github.com/byteborg), tested and restart the Rpi. - neurohide
| Microsoft Lifecam Show | `-r SVGA -f 20` | Tested on Raspberry Pi 3 - [gregington](http://github.com/gregington) |
| Microsoft Lifecam VX-2000 | | Add additional_brokenfps_usb_devices=("046d:082b" "045e:0761") to /boot/octopi.txt - [jianC](https://github.com/jianC) |
| Microsoft Lifecam VX-3000 | `-r VGA -f 10` | [cjmarzano](https://github.com/cjmarzano), please share your settings. VX-3000 does not work by default for me - [I-AM-EXFOLIATING](https://github.com/I-AM-EXFOLIATING) |
| Microsoft Lifecam VX-5000 | | Tested on RasPi2. Needed to remove -f parameter to get it working. |
| Mobius ActionCam | | Add the USB ID `additional_brokenfps_usb_devices=("046d:082b" "0603:1002")` to /boot/octopi.txt, and remove `-f` in `camera_usb_options="-r VGA "` - [gweber] (https://github.com/gweber) |
| Philips SPC300NC | `-r 352x288` | Tested on Ubuntu 13.10 - [superzerg](https://github.com/gluetolf) |
| Philips SPZ3000 | `-f 20` | | Manuel |
| PlayStation Eye | `-q 75` | Tested on Raspberry Pi; See talk below - [gluetolf](https://github.com/gluetolf) | 
| Rocketfish 720p HD | `-r VGA` | Tested on Raspberry Pi with Occidentalis - [jwygralak67](https://github.com/jwygralak67) |
| Gigaware - 25-496 (1.3MP) | `-r VGA -f 10 -y` | [engunneer](https://github.com/engunneer) |
| Hama PC-Webcam "AC-150" | `-r VGA -f 10 -y` | Tested on Raspberry Pi - [StefanBurger](https://github.com/StefanBurger) |
| eBbay Generic Endoscope type (1908:2311) | `-r VGA -y` | Johnny Lindén |
| Amazon 5m £5 Endoscope (id- 090c:037c) | `-q 75 -y` | also add device id to broken fps devices in octopi.txt - [tommmtom](https://github.com/tommmtom) |
| Sweex WC066 | `-r SVGA -f 15` | Tested on Octopi - [Stefan73] (https://github.com/Stefan73) |
| Trust Spotlight | `-r VGA -f 1 -y` | Tested on Octopi |
| Trust Trino 720P | | Tested on OctoPi; standard settings/no change - [LangBalthazar](https://github.com/LangBalthazar) |
| Xbox360 Vision Camera | | Tested on OctoPi; (Standard settings/no changes needed) |
| Raspberry Pi Camera | | Tested on OctoPi |
| LG AN-VC500 (043e:3012) | | OctoPi, standard settings - [tapiau] (https://github.com/tapiau)
| SuperEyes Handheld Microscope Model:B005 | `-r VGA -y` | Adjustable zoom/focus, can be used as basic webcam (long distance/focus) or <3um resolution precise microscope for X/Y positioning (short distance/focus). - [mirage335] (https://github.com/mirage335) |
| SJCAM SJ4000 | `-r VGA -f 30` | Tested on OctoPi - [vidschofelix](https://github.com/vidschofelix) |
| EeePC 701 (DEF-299) | `-q 90 -y` | Tested on OctoPi - [jmceara](https://github.com/jmceara) |
| ELP-USBFHD01M-L28 (05a3:9230)  | `-r HD -f 60` | Tested on RasPi2 - [dpcrook](https://github.com/dpcrook) |



## Unbranded Webcams
* Inexpensive (can be found for <$5) Made in China webcam (USB device 1e4e:0110 Cubeternet), marked "zoom f=3.85mm Megapixel" around the lens, use same parameters as Hama PC-Webcam above to start.
  * Try omitting the framerate parameter `-f ...` if USB device 1e4e:0110 doesn't seem to work with these settings - [tkoester](https://github.com/tkoester)

* Inexpensive webcam with a clamp and 6 LED lights around the lens (recognized as Z-Star Microelectronics Corp. ZC0301 Webcam by `lsusb`), works. Simply add the line `camera_usb_options="-r VGA -f 30"` to `/boot/octopi.txt`

*![Gsou Webcam](http://www.dhresource.com/albu_201686569_00-1.0x0/gsou-t21-pc-webcam-built-in-microphone-pc.jpg)
Similar to the inexpensive webcam above.  Recognizes as 0ac8:3420 Z-Star Microelectronics Corp. Venus USB2.0 Camera
Had to add the '"camera_usb_options="-r VGA -f 30 -y"' to the config file here: /boot/octopi.txt

* Similar to the Other two mentioned Z-Star Microelectronics Corp. Cameras. One recognized as Z-Star Microelectronics Corp. Vega USB 2.0 Camera has to have `camera_usb_options="-r VGA -f 30"` added to `/boot/octopi.txt`

* GEMBIRD $6USD camera, http://www.aliexpress.com/item/Newest-12MP-Pixels-3-LED-HD-USB-Webcam-Camera-Web-Cam-Digital-Video-Webcamera-with-Microphone/32615701842.html (gzcwnk 13th May 2016)
* The Raspberry Pi Camera 

## Playstation Eye
* NOTE: (Added by OCybress)for the PlayStation Eye you may need to run a few commands to get it running.
`sudo -s`
`rpi-update`
`reboot`
* NOTE:  (Added by triestelaporte) - For PS3 Playstation Eye I used camera_usb_options="-y -q 75 -f 1", nothing else seemed to work.  The -y made the big difference.

* NOTE: (Added by gzcwnk 13th May 2016) Confirm settings camera_usb_options="-y -q 75 -f 1" with PS/3 eye and Pi 3.  Octoprint Version 1.2.11 (master branch) 

* NOTE: (Added by BigRamen 14th August 2016) wasnt clear to me by other info on this page but had to edit file /root/bin/webcamd to make the config changes. Wasnt able to get /boot/octopi.txt config changes to work. with PS/3 eye and Pi 3.  Octoprint Version 1.2.10 (master branch)

# Troubleshooting
* Use input_testpicture if you can't get the streamer to run with your webcam. If you are able to get two alternating jpg frames with the following arguments then the output is working correctly and your input_uvc settings may be incorrect.
` ./mjpg_streamer -i "./input_testpicture.so -r VGA" -o "./output_http.so -p 8080"`

(Added frankv: input_testpicture.so doesn't exist for me. And it seems that http output now also requires a -w=./www parameter. Try this instead:
`./mjpg_streamer -i "./input_file.so -f plugins/input_testpicture/pictures/ -e" -o "./output_http.so -w ./www -p 8080"`)