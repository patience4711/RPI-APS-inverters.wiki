## software upgrade
The software can be upgraded to new versions without loosing data or settings. Just download the package and install it. Please see ****menu->system->update****<br>
Software upgrades are issued as packages like 'ecu_swupdate_04-02-2022.tar'. It would be wise to make a directory in your computer to save these packages in. You have to install them all so some administration would be handy. I is harmless to install a package more than once but the installations should always be done in the correct order. 

## new image
Sometimes the software is not upgradable anymore. In that case a new image is issued. In those cases you can make a backup of your databases first.
The procedure is as follows (assuming you have another sd-card):
- burn the image on the sd-card.
- wait until midnight time has passed. Now make a backup of your system. Please see [backup](https://github.com/patience4711/RPI-APS-inverters/wiki/DATABASES#backup)
- install the new sd-card (or rewrite the old one first) and boot up the system. Expand the filesystem and reboot.
- wait until influxDB is running (****menu->databases->healthcheck influx****).
- restore the databases. Please see [restore](https://github.com/patience4711/RPI-APS-inverters/wiki/DATABASES#restore) 
