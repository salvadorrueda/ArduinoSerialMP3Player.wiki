# ArduinoSerialMP3Player User Guide 

There are a lot of serial commands for the YX5300 chip so in this page, I'm trying to explain the most common actions with the ArduinoSerialMP3Player and it's behavior. 

Feel free to ask what how to implement whatever you are planning to do with this chip and this code. 

HELP  
 p = Play

 P = Pause

 &gt; = Next

 &lt; = Previous

 s = Stop Play

 \+ = Volume UP

 \- = Volume DOWN

 c = Query current file

 q = Query status

 v = Query volume

 x = Query folder count

 t = Query total file count

 f1 = Play folder 1. Try other numbers.

 S = Sleep

 W = Wake up

 r = Reset






 **p = Play**

Starts playing the first file in the first folder.

If you sent 'p' again it will play the second file and so on all the files in all folders.
 
If you sent 'P' it will pause and you can resume with 'p' again.
