## b.o.m
for this project you need:
* a Raspberry pi Zero W (other models work too)
* a zigbee module cc3530 or cc 2531
* a power supply with micro usb 3A
* 5 dupont wires (or soldering skills)
## software
For the raspberry you have to download the image file and burn this to an sdcard. I always use Win32diskimager for that.
The zigbee module you have to flash with the relative firmware (see chapter ZIGBEE MODULE)
## connection
Use the dupontwires to connect your zigbee module to the Raspberry. In case of the cc2531 you need some soldering skills.<br>
![WIRING_RPIECU](https://user-images.githubusercontent.com/12282915/172603002-38053e74-27e7-4e81-86b7-6ec468004fbc.jpg)<br>

## power up
If you connect the power, the rpi boots and starts an accesspoint that you have to use for the connection with your wifi network.<br>
Open the wifi settings on your computer/tablet/phone. After a while you will see an accesspoint RadioAP. Connect to it with the paswd 'rpiradio'.
Now browse to http://192.168.4.1/ and enter your wifi credentials as well as a userename/password for the security of your webpages. Click save and wait for the reboot button to appear. Click it. note: The security credentials are needed to get access to the settings of your ECU.
<br>
Next the Raspberry reboots and tries to connect to your wifi. This may take a while! You can find your Raspberry's ip address by browsing to http://rpiecu.local/. Or open your router's webpage to see the connected devices to find the ip address. Or use a wifi analizer tool on your phone/tablet.
## settings
The first thing to do next is to expand the filesystem. Go to the menu 'system' and click the button 'expand'.<br><br>
Now you can register your inverters to the system. Go to ****menu->inverters****, click add and fill up the form. The inverters serial nr you can find on the sticker on the housing of the inverter.<br><br>
Next you should wipe existing data in the databases. There is data from my inverter0 present so this should be wiped. Go to ****menu->databases**** and make sure influxdb is running by using the 'healthcheck influxdb' command.<br>
Now choose the commands to wipe the databases (see picture)<br><br> 

Important: If you want to restore a backup then, after the expansion reboot, you need to wait until the influxdb is running. This can take as much as 15 minutes!!!! By issuing the 'healthcheck influx' command you can find out if influx is running. If so, you can restore your system backup. Check if the databases are restored by clicking a chart of the date of yesterday. If that doesn't give the expected result you can try to restore the backup again.<br><br>
![DBWIPE](https://user-images.githubusercontent.com/12282915/172661070-2673af4b-95cb-40eb-b3a1-a3dbb14be25a.jpg)

<br><br>
## timekeeping
in ****menu->info**** you can check the systemtime. If this isn't correct, go to ****menu->system->timez**** and set the correct timezone.<br>
In the menuitem 'settings' you have to enter the geographical coordinates of your location (google for latitude on your city). Now your system can determine sunset and sunrise. 

## other settings
In the menuitem 'settings' you have to enter the id. nr. for the zigbee coordinator, this must be a 12 character string, like D6B3011B9780.<br>
For financial calculations you should provide your currency and energy price.