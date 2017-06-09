#  **Prerequisites**

* Octoprint up and running on a device such as the Raspberry Pi.
* An old Android phone.
* WiFi/LAN for the Android phone.
* Constant power for the Android Phone.



## Android setup
### Getting a Static IP
1. For most phones, go to Settings > Wifi > Long hold [YOURSSID] > Advanced options > IP settings > Static

### Setup

1. Connect your android phone to a wireless network and a charger.
2. Install [IP webcam](https://play.google.com/store/apps/details?id=com.pas.webcam).
3. [Optional] Under Power management, enable "Deactivate display" which will turn of the phones display when you aren't connected.
4. [Optional] Under MISC, disable Audio mode.
5. [Optional] Under MISC, enable Stream on device boot.
6. [Optional] Under Video Preferences, change the Main camera and Secondary camera depending on the which camera will be facing you printer.
7. Select Start Server at the bottom of the screen.

### Getting your IP
1. Select How do I connect? On the top left.
2. Select Connect Directly.
3. Select I'm Using a Wifi Router.
4. Write down/remember the IP address. You will need this later.


## OctoPrint setup
1. Go to your OctoPrint Server.
2. Open Settings.
3. Select Webcam & Timelapse on the left hand side
4. Next to Stream URL, enter `http://[androidPhoneIP]:8080/video` replacing androidPhoneIP from the IP you got earlier.
5. Next to Snapshot URL, enter `http://[androidPhoneIP]:8080/shot.jpg` replacing androidPhoneIP from the IP you got earlier.
6. Change the orientation/rotation to suite your needs. 

## Other
### Tested Devices
Add yours if you do this and it works.
* Samsung Galaxy S4 - jakevossen5
* ZTE Speed - anoldguy
* HTC M7 - lfried-ndd
* SONY Xperia Z3 Compact (D5803) - magiske
* Samsung Galaxy S7 - magiske
* Samsung Galaxy Ace S5830 - antigreen
* Nexus 6 - mparka
* Samsung Galaxy A3 (old) - R0dri