# Overview

So you want to be able to access octoprint from the internet when you are away from home, but your router doesn't have a dynamic dns service and you don't want to have to run software on your pc to keep your dynamic dns updated with the correct public IP address.

Ngrok is a service you can run on your PI that like dynamic DNS exposes local host to a web address.  There is a free account, which gives a different address each time or you can pay for an account which includes the ability to reserve an address for your account only.

Some basic assumptions - you are using a raspberry pi for octoprint, which you installed using the octopi image Guy Sheffer looks after.  You have set up the octoprint UAC (user access control) with a secure usename and password.  

# Installation

1. Go to [https://ngrok.com/](https://ngrok.com/) and sign up.  You will end up at the get started page.  Keep this open we need this later.  Open the link to download ngrok in a new page.  Find the Linux ARM download link and copy this link location to clipboard.

2. SSH into your PI.  I am using [puTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html).  Log in as pi, the default password is raspberry but hopefully you have changed it to a custom password already.

3. Type sudo wget [download link], at the time of writing:

 `sudo wget https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-arm.zip`

It will download.  If you used copy on the download address you can right click within the putty window to paste.

4. Type unzip [filename downloaded in previous step], at the time of writing:

`unzip ngrok-stable-linux-arm.zip` 

It will then unzip.

5. Type `ls` to LIST the files.  You should see the zip file (in red) and a program (in green) called ngrok as well as the various octoprint folders (in blue).

![LIST the files](https://doc-0c-1o-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/49pqj2f9ousugrv3dfq3t67jchek2ifg/1483056000000/11473775372778791402/*/0B3LA9MRhiELrYlQwb3lpRE5yWm8)

6. Type rm [zip file name] to delete the zip file now we have unzipped it, so at the time of writing:

`rm ngrok-stable-linux-arm.zip` 

7. To start ngrok, type:

`./ngrok http 80'

and you should see a page similar to this:

![ngrok started](https://doc-0s-1o-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/et4s8kr4h0qebjksdf5b5f8bmj6g008c/1483056000000/11473775372778791402/*/0B3LA9MRhiELraGNYU1JTeWxPaUU)


great it works!  Now `control+c` to quit.

8.  On your computer return to the ngrok getting started page I told you to keep open. Copy the text from step 2 of getting started into putty, so:
'./ngrok authtoken [loads of numbers and letters]'

and you should get confirmation this has been written.

9. Now type:

`./ngrok http 80`

On your computer, change tabs on the get started web page to status, you should see at least one address.  Open one of these addresses in a new tab, and you should see the octoprint interface.  We're almost there.

10.  Back to your PI.  `control+c` to quit ngrok.  We now need to set up a script to launch ngrok automatically at startup.  Type:

`sudo nano /etc/rc.local`

This gives nano (a text editor) super user security privilage, allowing us to edit a system file at /etc/rc.local

11.  You should see comments in blue explaining this is a script that does nothing, and if you scroll down you will see a script that prints the current ip address.  In a new line, between fi and exit 0 type:

`sudo -u pi /user/bin/nohup /home/pi/ngrok http 80 &`

It should look like this:
![edited rc local](https://doc-14-1o-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/b3tmrademo74udu9ih48ubbnffo4odp6/1483056000000/11473775372778791402/*/0B3LA9MRhiELrWndMRXRxN01FOHM)

`control+x` to exit, y to save, enter to keep the file name.

12.  Type `sudo reboot` and then close putty.  In about 30 seconds on your computer open ngrok status and you should see your tunnels again.  Clicking should take you to the octoprint web interface.  Unless you sign up for a paid account and reserve a tunnel address it will be different every time so you will need to return to ngrok.com to see what address will give you access to octoprint.
