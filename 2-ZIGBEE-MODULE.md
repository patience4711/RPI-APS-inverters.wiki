## working
The cc25xx module works as our zigbee coordinator. It is controlled by the RPI via its serial port. <br><br>
At power-up, the coordinator is started with a series of serial commands from the host device (e.g. ESP or Raspberry pi).
<br>The zigbee coordinator sets up the Zigbee network and binds the slave devices (our inverters). It sends/receives wireless signals to/from our inverters.<br><br>
These modules have to be flashed with the firmware developped for this purpose by @kadszol [you can find it here](https://github.com/patience4711/RPI-APS-inverters/blob/main/cc25xx_firmware.zip).<br>For both cc25xx modules you should flash CC2530ZNP-with-SBL.hex. If you own DS3 inverters you should flash the file in the directory "CC25xxfirmware ds3".
  
## flashing the cc25xx firmware
We can make use of a cc2530 or cc2531 zigbee module. 
There are several ways to flash the firmware without the need for extra hardware. In the picture below we can see which pins are used for flashing and for the normal operations.<br>
![cc25xx_pins](https://user-images.githubusercontent.com/12282915/173184433-623284fc-b764-45fd-9fe6-4d561dbb9d2e.jpg)


## flashing with ccloader
Ccloader is an arduino program that we can upload to an ESP device (like the ESP you are going to use for this project). With the help of this program we can upload the firmware to our cc25xx.
Please google how to do this.
## flashing with flash_cc2531
The utility ****flash_cc2531**** can be installed on a Raspberry pi. Google to find out how to do this.
When flash_cc2531 is installed we connect the zigbee to the rpi according the diagram below.<br>
Now we can issue some commands to erase and flash the module.
When successfully flashed we reconnect the cc25xx to our ESP.
<br>
![WIRING_FLASH](https://user-images.githubusercontent.com/12282915/173028535-1d47ca8b-18e1-45a7-af79-8bcf99d6fc25.jpg)

## operation
Please note that for the normal operation the cc2530 should be wired according to the picture below.<br>
![WIRING_RPIECU](https://user-images.githubusercontent.com/12282915/172824211-7b704d3a-dfb7-470c-8cf1-9d87c5cd8413.jpg)

