Its easy to upload files from KISS slicer to Octoprint with curl. 

In KISS slicer, under the Printer definition, at the Firmware tab at the bottom, there is a field for "Post-Process."
I put my script, named EV2.BAT, in the main program folder. Add the following entry using your own script name:  
```
<KSPATH>\EV2.BAT "<FILE>"
```

The contents of my script are simply - 
```
ECHO FILENAME %1
curl -k -H "X-Api-Key:READCTED" -F "select=false" -F "print=false" -F file=@%1 "http://192.168.0.xx/api/files/local"
PAUSE 
```

Upon saving the gcode file, KISS will call the script and spawn a Command Window in Windows. I like seeing my outupt to verify the fileuploaded andusing a pause to get user interaction to close the window. 

