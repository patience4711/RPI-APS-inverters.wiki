This system has a lot of debug capabilities. There is an infopage with a variables dump that can indicate where values are wrong.
Furtermore there is a log that shows when erroneous events occurred.
Via the console we can do various tests and watch the debug info on the screen.

## debug option
Some pages have a frame in which debug info is displayed. Via the console we can enable this by setting 'set debug' to 1. 

## zigbee commands
The zigbee commands have the following format:
* byte 1        FE
* byte 2        length of the data
* byte 3 and 4  the command
* byte 5 --->   the data
* last byte(s)  checksum 
When we issue a command via console this only contains the command and the data e.g. '2710AABBCC'.
The 'FE', length and checksum are added by the software. look at sendCmd.


## Inverter query
You can send special commands to your inverter to find out its model nr and sw version.
The template is 2401**XXXX**1414060001000F13**XXXXXXXXXXXX**FBFB06DC000000000000E2FEFE<br>
You have to swap the highlighted parts with your own data: the XXX is the inverter id <br>
you can find in the inverterspage in the status field, e.g. 0x3A0B. The ECU ID you find<br> 
in the settings page. When this says f.i. D6B3011B9780 you have to reverse it like so: 80971B01B3D6
Now the command looks like <br>
2401**3A0B**1414060001000F13**80971B01B3D6**FBFB06DC000000000000E2FEFE <br>
in the console you put this in the argument field and choose 'send custom command'.

You will get a response, locate FBFB and remove everything before that. You'l have now something like:<br>
FBFB 09 DC 08 00070200B000000000FEFE3A100EFA  which we can analyze:  
FBFB = start of payload<br>
0A(DS3) or 09(YC600) = Data Length <br>
DC = Request <br>
20 (DS3) or 08 (YC600) = Model Number (5=YC900CN/YC1000CN, 6=YC900NA/YC1000NA, 7=YC600CN, 8=YC600NA)<br>
0005(DS3) or 0050(YC600) = Software Version

## Zigbee loopback
To test if the zigbee module is correctly wired, we can issue a zigbee command like '2710AABBCC'. The console shows:
* running testZigbee.cgi
* testZigbee running with arg 2710AABBCC
* wiringPi started
* initCmd incl. len and crc = 032710AABBCCE9
* inMessage = FE036710AABBCCA9
* command processed
* HTTP:1/1 200 OK
In this case the data sent (AABBCC) was returned, so the serial communication is correct.<br>
When there is 'no answer' insteat of inMessage, there is no response.
## polling
We can poll manually to see the issued command and the extracted inverter data.
If we want to poll inverter 0 we issue '10;poll=0'
## bad zigbee reception
In the journal you can see if polling failed. Also you see the signal quality, when this is low and the polling fails often,
you can experiment with the posistion of the ecu to improve this.
## error codes
- zigbee errors: [read here](https://cupdf.com/document/z-stack-monitor-and-test-api.html?page=16)