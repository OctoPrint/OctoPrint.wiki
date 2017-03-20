While OctoPrint's intended use case is to be run on low-powered embedded devices with Linux, it is being developed under Windows 7 and 10 and therefore also compatible to that.

## Installing Python, Git and OctoPrint

To install OctoPrint from source under Windows, you'll need to do the following:

1. Install Python 2.7 for 32bit from [here](https://www.python.org/downloads/release/python-2710/) (choose the "Windows x86 MSI Installer" package). Make sure to include pip in the installation and also to have the installer add python to your path.

   ![Python installation dialog](http://i.imgur.com/GvsIwBu.png)

2. Install the Microsoft Visual C++ Compiler for Python 2.7 from [here](http://www.microsoft.com/en-us/download/details.aspx?id=44266).

3. Open a command prompt (`Win+R` and execute `cmd`) and install `virtualenv` using `pip install virtualenv`:

   ```
   pip install virtualenv
   ```

   You'll see something like the following (prompt and output included, do not copy-paste this!):

   ```
   C:\Users\YourUser>pip install virtualenv
   You are using pip version 7.0.1, however version 7.1.2 is available.
   You should consider upgrading via the 'pip install --upgrade pip' command.
   Collecting virtualenv
      Using cached virtualenv-13.1.2-py2.py3-none-any.whl
   Installing collected packages: virtualenv
   Successfully installed virtualenv-13.1.2
   ```

   If you get a message about `pip` not having been found, your `PATH` hasn't yet been updated to include. Do it manually for now on the active prompt by redefining `PATH`:

   ```
   PATH=%PATH%;C:\Python27\Scripts
   ```

   Do not close the window with the prompt, keep it open!

4. Install [Git for Windows](https://git-for-windows.github.io/). Make sure to select "Use Git from the Windows Command Prompt" when it asks you to decide how you would like to use Git from the command line:

    ![Git installation dialog](http://i.imgur.com/3V93KTN.png)

5. Open a command prompt (`cmd`) and change to the location you want OctoPrint's folder to reside in. For this tutorial we are assuming this to be `C:\`. Checkout OctoPrint's sources via `git clone https://github.com/foosel/OctoPrint`. This will create a new folder `C:\OctoPrint` with OctoPrint's sources residing therein.

   ```
   cd C:\
   git clone https://github.com/foosel/OctoPrint
   ```

   That will looks like this (prompt and output included, do not copy-paste this!):

   ```
   C:\Users\SomeUser> cd C:\
   C:\> git clone https://github.com/foosel/OctoPrint
   Cloning into 'OctoPrint'...
   [...]
   Checking out files: 100% (563/563), done.

   C:\>
   ```

6. Still on the command prompt change into OctoPrint's source folder (`cd C:\OctoPrint`) and create a new `virtualenv`: `virtualenv venv`. Activate it: `venv\Scripts\activate.bat`. **Note**: **If you did not checkout OctoPrint's sources into `C:\OctoPrint`, you must change the `cd` command below** - make sure you are in the correct folder before executing the `virtualenv` and `activate.bat` lines or it *will not work*.

   ```
   cd C:\OctoPrint
   virtualenv venv
   venv\Scripts\activate.bat
   ```

   That will looks like this (prompt and output included, do not copy-paste this!):

   ```
   C:\>cd OctoPrint
   C:\OctoPrint>virtualenv venv
   New python executable in venv\Scripts\python.exe
   Installing setuptools, pip, wheel...done.

   C:\OctoPrint>venv\Scripts\activate.bat
   (venv) C:\OctoPrint>
   ```

   ----

   **Note**: At this point it might be a good 
   idea to make sure you have the most current
   version of pip installed in your venv, so
   better update that now:

   ```
   pip install --upgrade pip
   ```

   ----

7. Perform a `python setup.py install` (or if you intend to make changes, `python setup.py develop`):

   ```
   python setup.py install
   ```

   That will looks like this (prompt and output included, do not copy-paste this!):
 
   ```
   (venv) C:\OctoPrint>python setup.py install
   running install
   [...]
   Finished processing dependencies for OctoPrint==1.3.2
   ```

8. Start OctoPrint simply by executing `octoprint serve`:

   ```
   (venv) C:\OctoPrint>octoprint serve
   2017-03-20 10:56:22,329 - octoprint.server - INFO - ******************************************************************************
   2017-03-20 10:56:22,332 - octoprint.server - INFO - Starting OctoPrint 1.3.2 (master branch)
   2017-03-20 10:56:22,332 - octoprint.server - INFO - ******************************************************************************
   [...]
   ```

   ----

   **Note**: At this point Windows will probably ask you if you want to allow OctoPrint to be accessible from 
   within your network. Chances are high you want that, so allow access from trusted networks at least.

   ----

9. Open a new tab or window in your browser and enter `http://localhost:5000`. You should now be looking at your OctoPrint web interface. If you want to access it from another computer on your local network, substitute `localhost` for your PC's IP, e.g. `http://192.168.1.3:5000`.

Congratulations, you now have a running OctoPrint setup! 

To start your OctoPrint server, open a command prompt and run `C:\OctoPrint\venv\Scripts\octoprint.exe serve`. If you want to stop OctoPrint, hit Ctrl+C in the command prompt window or simply close it.

## Optional: Creating a shortcut

For easier starting of your OctoPrint server in the future you might want to create a shortcut on your desktop or somewhere else you'll easily find again, pointing to `C:\OctoPrint\venv\Scripts\octoprint.exe --serve`: 

![Creating a shortcut for starting the server](http://i.imgur.com/ygISMRJ.png)

## Optional: Configuring OctoPrint to be able to auto-update

If you want OctoPrint to be able to update itself, you'll need to configure the folder you checked out OctoPrint to in OctoPrint settings under Software Update, by clicking the little wrench icon in the upper right corner there and setting "OctoPrint checkout folder" to `C:\OctoPrint`:

![Software Update configuration in OctoPrint's settings](http://i.imgur.com/wMT7lMr.png)

Alternatively you can also perform this setting via OctoPrint's configuration file `config.yaml` in `%APPDATA%/OctoPrint`:

``` yaml
plugins:
  softwareupdate:
    checks:
      octoprint:
        checkout_folder: C:\OctoPrint
```

## Optional: Installing a webcam server and configuring OctoPrint for it

You can use something like [YawCAM](http://www.yawcam.com/) for similar functionality to MJPEG-Streamer under Windows. Enable the "HTTP" and "Stream" outputs. If you leave the configured ports at their defaults, your Stream-URL will be `` and your Snapshot-URL will be ``.

You can configure these either through OctoPrint's own Settings dialog (see below) or in your `config.yaml` at `%APPDATA%/OctoPrint`:

``` yaml
webcam:
  stream: http://<your PC's ip or hostname>:8081/video.mjpg
  snapshot: http://localhost:8888/out.jpg
```

If you also want to be able to use timelapsing, you'll have to obtain a **static** Windows build of FFMPEG. Those can be found [here](http://ffmpeg.zeranoe.com/builds/). Then configure the path to your `ffmpeg.exe` through the Settings dialog (see below) or `config.yaml`:

``` yaml
webcam:
  stream: http://<your PC's ip or hostname>:8081/video.mjpg
  snapshot: http://localhost:8888/out.jpg
  ffmpeg: C:\your\path\to\ffmpeg.exe
```

![Webcam and timelapse configuration in OctoPrint's settings](http://i.imgur.com/2LWBigj.png)

----

**Note**: The screenshot shows `192.168.1.3` as the IP of the PC in the configured Stream-URL. You'll need to adjust that to match *your* PCs IP!

----
