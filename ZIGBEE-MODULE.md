## working
The cc25cc module works as our zigbee coordinator. It is controlled by the RPI via its serial port. The zigbee Coordinator sets up the Zigbee network and binds the slave devices (our inverters). It sends/receives wireless signals to/from our inverters. <br>The module should be flashed with a firmware that has been developped for this purpose.
  
## firmware
We can use a cc2530 or cc2531. 
These modules should be flashed with the right firmware developped by @kadszol (included in the download package)<br>
There are several ways to do this without the need for extra hardware. In the picture below we can see which pins are used for flashing and for the normal operations.<br>
![cc25xx_pins](https://user-images.githubusercontent.com/12282915/172588335-19789cbe-ee54-42d5-8d62-19009f71a0ac.jpg)

## flashing with ccloader
This is an arduino program that we can upload to an ESP. With the help of this program we can upload the firmware to our cc25xx.
Please google how to do this.
## flashing with flash_cc2531
The utility ****flash_cc2531**** can be installed on a Raspberry pi. Google to find out how to do this.
When flash_cc2531 is installed we connect the zigbee to the rpi according the diagram below.<br>
Now we can issue some commands to erase and flash the module.
When successfully flashed we reconnect the cc25xx to our ESP.
<br>
![flash_cc2530](https://user-images.githubusercontent.com/12282915/172584026-4dde58d8-e7a5-4ee5-b662-31b31ef234ec.jpg)

## operation
Please note that for the normal operation the cc2530 should be wired according to the picture below.<br>
![WIRING_RPIECU](https://user-images.githubusercontent.com/12282915/172596501-920d454b-f5fa-4331-a3c8-f5f6c2c85003.jpg)
