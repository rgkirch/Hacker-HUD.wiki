Welcome to the Hacker-HUD wiki!

This is a work in progress. I'm currently building with platformio and targeting the esp8266. You should be able to build and upload the code with this command:

`platformio run -t upload`

You may also specify the port and stuff.

`platformio run -t upload --upload-port com1`

I usually have to do this so that it doesn't try to upload code to my keyboard.

You may monitor it with this command:

`pio device monitor -p com1 -b 115200`


This is from memory but it's probably not wrong.