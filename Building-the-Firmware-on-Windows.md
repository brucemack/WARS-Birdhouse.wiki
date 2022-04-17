Make sure you have the latest Arduino IDE installed.  All testing has been
done using version 1.8.19.  Raising build problems when running older 
versions of the IDE is strongly discouraged.

Make sure you have the Git client installed on your computer.  This will 
be needed by anyone who is contributing changes to the code base.  Here is 
the location of a binary install for Git: https://git-scm.com/download/win.

Make sure you have the latest board support for the ESP32 installed in 
your Arduino IDE using the Boards Manager feature. This page has a good overview: https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html.  The Additional Board Manager URL is: https://dl.espressif.com/dl/package_esp32_index.json.  All testing has been done using version 1.0.6 of the ESP32 board package.

Install these two Arduino libraries using the Arduino IDE (Manage Libraries):

* SimpleSerialShell (version 0.9.2 or better)
* arduino-timer (version 2.3.1 or better)

Open a command window and switch into your Arduino sketch directory.  
Typically something like this:

        cd c:\Users\<USER>\Documents\Arduino

Clone the repo for the main sketch from the GitHub:

        git clone https://github.com/brucemack/WARS-Birdhouse.git

Open the sketch in the Arduino IDE.  It is located at WARS-Birdhouse/fw/station/station.ino.

Make sure these settings are chosen under the Tools menu:
* Board: ESP32 Dev Module
* CPU Frequency: 10MHz (WIFI/Bluetooth will be disabled)
* Port: (Whatever COM port your development board appears as.  Use the Windows Device Manager if you aren't sure which one.)

Now you should be able to compile and install the firmware.