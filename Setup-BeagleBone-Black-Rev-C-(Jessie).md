**OctoPrint on BeagleBone Black Debian**  

This installs the testing Jessie Debian image from eLinux.org and then walks through setup of OctoPrint on that image.

**Download Debian from the official source and install**  
http://beagleboard.org/latest-images
You can select any of the *debian* (with or without graphical desktop)distribution for BeagleBone and PocketBeagle via microSD card
Unpack (with Windows use 7zip) or unxz of the file_downloaded.tar.xz followed by tar -xf file_downloaded.tar if you are using unix.

Write to SD Card (with Windows use Win32DiskImager)  or dd if=file_downloaded.img of=/dev/sdb (or of=/dev/sdc)
If you prefer to use the image on the microSD card instead of the internal flash memory, instead the microSD card into your computer (after ejecting) and then delete the MLO file located in boot > uboot directory.
Insert SD Card into BBB  
If you want to use the internal flash memory of the beaglebone, then power the beaglebone with Boot Switch (switch located closed to the microSD card) pressed until LEDS flash. When Cylon pattern is complete, remove microSD card and restart the beaglebone black. Please note that this may take up to 45 minutes to complete.  

The default username/password of the debian distribution is debian/temppwd
Please change the password using `passwd`.

**Setup BBB to run in performance mode**  
`cd /etc/init.d`  
`nano cpufrequtils`  
Scroll down and change GOVERNOR to performance (_GOVERNOR="performance"_)  
`cd ~`  

**Setup user pi**    
`adduser pi`  
`adduser pi tty`  
`adduser pi sudo`  

**Logout and reconnect as pi**  
`reboot`

**Get OctoPrint**  
`git clone https://github.com/foosel/OctoPrint.git OctoPrint`

**Switch to OctoPrint directory**  
`cd OctoPrint`

**Install OctoPrint**  
`sudo python setup.py install`

**Test OctoPrint install**  
`./run`
In your browser, navigate to `http://beaglebone.local:5000/`
On BBB Ctrl-C to stop OctoPrint server

**To setup OctoPrint to automatically start at boot**  
`cd ~`  
`sudo cp OctoPrint/scripts/octoprint.init /etc/init.d/octoprint`  
`sudo chmod +x /etc/init.d/octoprint`  
`sudo cp OctoPrint/scripts/octoprint.default /etc/default/octoprint`  
`sudo update-rc.d octoprint defaults`

**To test the startup**  
`sudo service octoprint start` or `reboot`   
In your browser, navigate to `http://beaglebone.local:5000/`  

**Credits**  
Dereck Malloy - setting performance mode on BBB  
Gina Häußge - Basic flow for setting up Raspberry PI and auto start instructions  

