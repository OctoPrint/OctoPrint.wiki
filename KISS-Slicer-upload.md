Its easy to upload files from KISS slicer to Octoprint with curl. 

In KISS slicer, under the Printer definition, at the Firmware tab at the bottom, there is a field for "Post-Process."
I put my script, named EV2.BAT, in the main program folder. Add the following entry using your own script name:  
```
<KSPATH>\EV2.BAT "<FILE>"
```

The contents of my script are simply - 
```
ECHO FILENAME %1
curl -k -H "X-Api-Key: 071970D56BE748C0B54DBA39B4008D93" -F "select=false" -F "print=false" -F file=@%1 "http://192.168.0.20/api/files/local"
PAUSE 
```

