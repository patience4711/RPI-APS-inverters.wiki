## backup
When you are using the RPI and you need to install a new sd-card, you can backup your existing databases. Go to the ****menu->databases->backup**** and follow the leads.
Now a file will be made that you can download to your computer.

## restore
When you have a backup and want to restore it, (p.e. when you installed a new sd-card) you should do this in the period between midnight and wake-up of the system.<br>Make sure that the influx db is running (**** menu->databases->healthcheck****) and you expanded the filesystem.
Go to ****menu->databases->restore**** and follow the leads