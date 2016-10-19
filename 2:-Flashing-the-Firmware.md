If you want to flash the firmware, do the following steps:

## Get the source code

The firmware can be found on Github: https://github.com/coredump-ch/rgb-led-firmware

You can download the latest firmware using this link:

https://github.com/coredump-ch/rgb-led-firmware/archive/master.zip

(If you know how to use Git, you can also clone the repository.)

## Get Arduino Software

Follow this guide to set up the Arduino Software: https://www.arduino.cc/en/Guide/HomePage

## Open project

For the regular firmware, simply open the file `src/src.ino` with the Arduino software.

If you're new to Arduino and programming and would like to start out with an even simpler version of the firmware, open `simple/src/src.ino` instead.

## Flash Code

Connect the Arduino Nano V3 to your computer using the provided USB cable. We recommend to turn off the RGB LED Board during the flashing, but it should also work when it's turned on.

In the Arduino Software, click on "Tools > Board" and choose "Arduino Nano".

Then, click no "Tools > Processor" and select "ATmega328".

Finally, select the correct serial port under "Tools > Port". This should be auto-detected by the software.

Now, you can click the "Upload" button with the arrow pointing to the right. It's located in the upper left corner of the software.

That's it, the firmware should be flashed to your board! Feel free to tinker around with it.