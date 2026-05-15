## b.o.m
for this project you need:
* a Raspberry pi Zero W (other models work too) with sd-card class10 => 8Gb
* a zigbee module cc3530 or cc 2531
* a power supply with micro usb 3A
* 5 dupont wires (or soldering skills)
## software
For the raspberry you have to download the image file and burn this to a good class 10 sdcard of 8gb minimal. An An easy way to do this is to use 'Raspberry Pi Imager' which you can download at the site of Raspberry. When you are prompted to choose the OS you should point to custom and the ECU image file. You have the option to apply your own settings a.o. your wificredentials so that your system connects to your wifi instantly. I always used Win32diskimager for that in the past.<br>
The zigbee module has to be flashed with the relative firmware (see chapter [ZIGBEE MODULE](https://github.com/patience4711/RPI-APS-inverters/wiki/2-ZIGBEE-MODULE)).
## wiring
Use the dupontwires to connect your zigbee module to the Raspberry. In case of the cc2531 you need some soldering skills.<br>
![WIRING_RPIECU](https://user-images.githubusercontent.com/12282915/172603002-38053e74-27e7-4e81-86b7-6ec468004fbc.jpg)<br>