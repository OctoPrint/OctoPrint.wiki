# OctoPrint for Mac

----

**Note**: These installation instructions are based on the steps I (@foosel) took in order to get OctoPrint up and running on a MacMini running OS X 10.9.5. I'm an absolute beginner when it comes to Macs (I'm at home on Linux and Windows), so please improve these instructions where necessary - this is a wiki anyone with a Github account can edit, so please, contribute!

The old instructions can still be found [in the history of this page](https://github.com/foosel/OctoPrint/wiki/Setup-on-Mac/382a8c16fea6823c3a2ce61dba5b5c7c70833690) but were very much outdated by now.

----

## Preparation

  * _Must be performed with a user with Administrative privileges._

  * _Requires the latest version of Xcode suitable for your OS X. For example, OS X 10.11 (El Capitan) requires Xcode 7. Specifically, this is to ensure that locally compiled components of Python libraries (such as `pyobjc`) can be installed successfully._

### Install Xcode's Command Line Tools 

  * `xcode-select --install` – this may ask you to accept the Xcode user license.
  * It doesn't hurt to also run `sudo xcodebuild`, to be sure the license acceptance process completed. If successful, you should see something like this: `The directory /Users/myusername does not contain an Xcode project.`

  * If you have more than one version of Xcode installed (unlikely -- you will know if you do) then ...

    `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`

### Install [Homebrew](http://brew.sh/) and use it to install Python

A version of Python 3 is already installed within OS X; however, OcoPrint requires Python 2.7, which can be installed with Homebrew as follows:

  * `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
  * `brew install python@2`

### Install virtualenv

**Note:** for users with Anaconda or multiple python versions installed, make sure to use Python 2.7 from Homebrew. Homebrew uses this default directory: `/usr/local/opt/python/libexec/bin`. If needed, replace two of the below commands with `/usr/local/opt/python/libexec/bin/python -m pip install virtualenv` and `/usr/local/opt/python/libexec/bin/python -m virtualenv venv`.

We utilize [virtualenv](https://virtualenv.pypa.io/) to maintain an isolated Python environment for OctoPrint development. This prevents other, global Python libraries or updates from breaking OctoPrint. While not strictly required, `virtualenv` can save us from headaches, down the road. See the [virtualdev docs](https://virtualenv.pypa.io/) for more detail.

  * `pip install virtualenv`

## Installing OctoPrint

  * `git clone https://github.com/foosel/OctoPrint.git`
  * `cd OctoPrint`
  * `virtualenv venv`
  * `source venv/bin/activate` (assumes you're using the default BASH shell. `active.csh` is also available.)
  * `pip install -U pyobjc`
  * `python setup.py install`

## Running OctoPrint

  * `cd OctoPrint` – the folder created from the above `git clone`
  * `source venv/bin/activate`
  * `octoprint serve`

or

  * `path/to/OctoPrint/venv/bin/octoprint`

## Accessing the web interface
Assuming that you _haven't_ also installed `haproxy` you can get to the OctoPrint web interface from its default port of 5000 locally on your Mac via [http://localhost:5000/](http://localhost:5000/).

## Auto start on boot
Credit to [Fahim Hossain on medium](https://medium.com/@fahimhossain_16989/adding-startup-scripts-to-launch-daemon-on-mac-os-x-sierra-10-12-6-7e0318c74de1)

Using a plist like this you can start octoprint when turning on the mac, even without logging in.

  * `sudo nano /Library/LaunchDaemons/it.robertodisanto.octoprint.plist` – edit this file`
  *  replace "USER" with your username (the short one on the left in the terminal)
  *  assuming you have install OctoPrint in `~/OctoPrint`
`<?xml version="1.0" encoding="UTF-8"?>`
`<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">`
`<plist version="1.0">`
  `<dict>`
    `<key>EnvironmentVariables</key>`
    `<dict>`
      `<key>PATH</key>`
      `<string>/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:</string>`
    `</dict>`
    `<key>Label</key>`
    `<string>it.robertodisanto.octoprint</string>`
    `<key>Program</key>`
    `<string>/Users/USER/OctoPrint/venv/bin/octoprint</string>`
    `<key>RunAtLoad</key>`
    `<true/>`
    `<key>KeepAlive</key>`
    `<false/>`
    `<key>LaunchOnlyOnce</key>        `
    `<true/>`
    `<key>StandardOutPath</key>`
    `<string>/tmp/startup-octoprint.stdout</string>`
    `<key>StandardErrorPath</key>`
    `<string>/tmp/startup-octoprint.stderr</string>`
    `<key>UserName</key>`
    `<string>USER</string>`
    `<key>GroupName</key>`
    `<string>staff</string>`
    `<key>InitGroups</key>`
    `<true/>`
  `</dict>`
`</plist>`

-----

Updated 2017-12-27 by @kyleking ([all revision history](https://github.com/foosel/OctoPrint/wiki/Setup-on-Mac/_history)). Corrections welcomed!