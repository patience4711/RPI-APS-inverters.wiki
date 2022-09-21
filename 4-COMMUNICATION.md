There are several ways we can communicate with the system or get information.
### webinterface
The webinterface provides all information and has pages to do all settings. The settings pages are only accessible from inside your network and only when you know the password.
### http request
This request only work from inside your network.
- We can query inverterdata via the request ****íp_of_ecu/recovery/getInverter.php?inv=x'****. This returnes a json with all data.
### mosquitto
The data is broadcasted via mosquitto in a user defined format. 