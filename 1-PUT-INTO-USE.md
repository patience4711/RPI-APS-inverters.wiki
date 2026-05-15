You should at least have your raspberry prepared with the sd-card installed. The zigbee module you could connect later.
## power up and connect to wifi.
If you burned the scard with 'Raspberry Pi Imager' and applied own settings->wificredentials, The ECU is already connected and you can skip this.<br>
If you connect the power, the rpi boots and starts an accesspoint that you have to use for the connection with your wifi network.<br>
Open the wifi settings on your computer/tablet/phone. After a while (this can take several minutes) you will see an accesspoint RPI-ECU4. Connect to it with the paswd 'rpiecu123'. if the AP name is RPI-ECU, the passwd = rpiecuabc. In the versions <4_0 this was RadioAP and rpiradio.
Now browse to http://192.168.4.1/ and enter your wifi credentials as well as a username/password for the security of your webpages. Click save and wait for the reboot button to appear. Click it. note: The security credentials are needed to get access to the settings of your ECU.
<br>
Next the Raspberry reboots and tries to connect to your wifi. This may take a while! You can find your Raspberry's ip address by browsing to http://rpiecu.local/. Or open your router's webpage to see the connected devices to find the ip address. Or use a wifi analizer tool on your phone/tablet.
## to do first !!!
If you are inside your own network you see a link to the menu right above in the webinterface.<br>
You should start with expanding the filesystem. Go to the menu 'system' and click the button 'expand'.<br>
After the necessary reboot you may find that the info on disk usage not has changed. This is normal, it will be correct after the next reboot.<br>
You should wait for influxDB to run before taking further steps.<br>
When you go to ****menu->databases**** you click 'choose action->healthcheck influx' to find out if influxDB is running.
## clean databases
In the disk image there may be data from my inverter0 present so this should be wiped. Go to ****menu->databases**** and make sure influxdb is running by using the 'healthcheck influxdb' command.<br>
Now choose the commands to wipe the databases (see picture)<br><br>
Alternatively you can do a factory reset to wipe out all remains of my inverters and databases. <br>
![DBWIPE](https://user-images.githubusercontent.com/12282915/172661070-2673af4b-95cb-40eb-b3a1-a3dbb14be25a.jpg)
## timekeeping
Next we should setup the timekeeping. In ****menu->info**** you can check the systemtime. Your timezone is currently suitable for Europe. If this isn't correct, go to ****menu->system->timez**** and set the correct timezone.<br>
In the menuitem 'settings' you have to enter the geographical coordinates of your location (google for latitude on your city). Now your system can determine sunset and sunrise.

## restore databases
If you want to restore your former system, now is the moment. Please see [database restore](https://github.com/patience4711/RPI-APS-inverters/wiki/DATABASES#restore)
## other settings
In the menuitem 'settings' you have to enter the id. nr. for the zigbee coordinator, this must be a 12 character string, like D6B3011B9780.<br>
For financial calculations you should provide your currency and energy price.
## inverters
Now you have a complete fresh install, you can register your inverters to the system. Go to [inverters](https://github.com/patience4711/RPI-APS-inverters/wiki/3-INVERTERS#registering) to find out how to do it.<br><br>
 
When this is done, you have a working system.