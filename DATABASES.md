## important
The influxDB service is not started directly at boot of the RPI-ECU. It can take a long time before it is running. It seems to index its databases first. <br>
No maintenance / backup / restore can be done before it is running. With the health check we can test whether it is running or not.
## purpose
The measured values from the inverters are stored in databases. The daily energy increases and calculated powervalues are stored in invData. The Energy values from this database are each day totalized and stored in invEnergy. The databases are used to make charts and statistics.  

## maintenance
You can issue some commands to maintain your databases. Got to ****menu->databases**** and choose an action.<br>
- healthcheck will show you whether the influxDB is running or not.
- in the energy database you can edit values
- you can query the values for a certain date from the databases
When you also edit the values for a certain date in the energy database. (****menu->databases->edit****). 

## backup
When you have been using the RPI_ECU and you need to install a new sd-card, you can backup your existing databases. Go to the ****menu->databases->backup**** and follow the leads.
Now a file will be made that you can download to your computer.

## restore
When you have a backup and want to restore it, (p.e. when you installed a new sd-card) you should do this in the period between midnight and wake-up of the system.<br>Make sure that the influx db is running (****menu->databases->healthcheck****) and you expanded the filesystem.
Go to ****menu->databases->restore**** and follow the leads