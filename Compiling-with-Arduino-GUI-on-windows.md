
* download this code using the download zip button on the first page 
[https://github.com/sheaivey/rx5808-pro-diversity/archive/master.zip](https://github.com/sheaivey/rx5808-pro-diversity/archive/master.zip)

* unzip in a folder 
eg : c:\project
you should get a folder called C:\project\rx5808-pro-diversity\libraries

* download https://github.com/adafruit/Adafruit_SSD1306 zip file and unzip in the C:\project\rx5808-pro-diversity\libraries folder

* If you have a SH1106 board , download https://github.com/badzz/Adafruit_SH1106 zip file and unzip in the C:\project\rx5808-pro-diversity\libraries folder
 
* download https://github.com/adafruit/Adafruit-GFX-Library zip file and unzip in the C:\project\rx5808-pro-diversity\libraries folder

Check : you should get the following files in the following folders  


`C:\project\rx5808-pro-diversity\src\libraries\Adafruit_SSD1306\Adafruit_SSD3106.cpp`

`C:\project\rx5808-pro-diversity\src\libraries\Adafruit-GFX-Library\Adafruit_GFX.cpp`

If you have a SH1106 board  
`C:\project\rx5808-pro-diversity\src\libraries\Adafruit_SH1106\Adafruit_SH1106.cpp`

* download arduino GUI from [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)
eg:  [https://www.arduino.cc/download_handler.php?f=/arduino-1.6.9-windows.zip](https://www.arduino.cc/download_handler.php?f=/arduino-1.6.9-windows.zip)

* start arduino GUI and go in File->Preferences
change sketchbook location to C:\project\rx5808-pro-diversity\src
and check the box "compilation" in "Show verbose output during"  

![img](https://raw.githubusercontent.com/wiki/badzz/rx5808-pro-diversity/img/arduino%20prefs.png)

* go in File -> sketchbook and select RX5808-pro-diversity

* go in Tools->Board and select "Arduino Pro or Pro Mini"

* If you have a SH1106 board, go in settings.h and uncomment the line (by removing the first two characters // )  

`//#define SH1106`

* go in Sketch -> Verify/Compile 

in the bottom window, you should see where to find the .hex file to upload

C:\Users\XXXX\Downloads\arduino-1.6.9-windows\arduino-1.6.9\hardware\tools\avr/bin/avr-objcopy" -O ihex -R .eeprom  "C:\Users\XXXX\AppData\Local\Temp\builda1dcc4f86ace9220838e42e9bccfe9fa.tmp/rx5808-pro-diversity.ino.elf" "C:\Users\XXXX\AppData\Local\Temp\builda1dcc4f86ace9220838e42e9bccfe9fa.tmp/**rx5808-pro-diversity.ino**.hex"

There are many ways to upload the hex file. I have never manage to use the libusb lib from arduino gui and therfore I use AVR studio (an old version 4 from [http://www.atmel.com/tools/studioarchive.aspx] (http://www.atmel.com/tools/studioarchive.aspx) ) and usb AVRISP mk II [http://www.atmel.com/tools/AVRISPMKII.aspx](http://www.atmel.com/tools/AVRISPMKII.aspx)
