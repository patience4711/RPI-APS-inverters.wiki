## registering
Go to ****menu->inverters****, click add and fill-up the form. You should provide a 12 characters inverter serial nr. which can be found on the housing of the inverter. When ready click save, a file will be saved with the inverterdata. 
<br>Now you can wipe eventual data in the database for this inverter. Go to ****menu->databases****, choose the inverter number an choose wipe values of both invData and invEnergy.<br>
As a result you will have a fresh registered inverter with empty databases.
![inv_reg](https://user-images.githubusercontent.com/12282915/172847623-80232d19-05ee-4c9f-8952-7bc43c7d74fa.jpg)


## pairing
The inverter should be binded (paired) to the Zigbee network. First the Zigbee hardware should be wired and checked. <br>
Let's assume you want to pair inverter0. Go to ****menu->inverters**** and click inv0 in the upper menu bar. You should see its data and the status 'unpaired'. Now click 'pair in the menu bar left-below. In the next page you can choose the inverter you like to pair and click 'pair' in the menu bar right below.
Now the pairing starts and the results are shown in the page.<br>
If this failes you should check the inverters serial nr. , the wiring and/or move closer to the inverter. If pairing was successfull, the inverters status wil show its short id e.g. 0xAB12. 
## polling
When the registering and pairing was successfull, the inverter will be polled for data every 5 minutes. The inverter sends the level of produced energy from which an energy increase per 5 minutes is calculated. From this value the power is calulated and both values are saved in the database invData.<br>
example: 
- 10:00hr poll 1: energy1 10000Wh  time1: 300000<br>
- 10:05hr poll 2: energy2 10025Wh   time2: 300300
- 10:05hr Energy increase = poll 2 -/- poll 1 = 25wh ---> store in database
- 10:05hr 25Wh = 25/(time2-/-time1) = 25/300 = 0,08333(Wsec). Power Wh = energy increase(Wsec) * 3600 = 300(Wh) ----> store in database<br>
- 10:05hr the polled energy value itself is stored in ramdisk and displayed in webpage/mqtt as en[0.1.2.3] and totalen

In the frontpage and mqttt messages, the energy value from the inverter is reflected. This is so because otherwise this value would have to be queried from the database, which is a time consuming process which would also leads to too much wear of the sd-card.
### autopolling:
The automatic polling can be disabled so that a manual means of polling is possible. Please see '****menu->settings->autopoll****'. This is only possible from inside your network and during the set period of daylight. Please see '****menu->settings->polloffset****'. 
## inverter resets
When the inverter gets not enough light it stops working. This can happen due to a solar eclipse or a very dark shower. Also during twilight this can happen on very cloudy days. And ofcourse at sunset.
If the inverter restarts when the lightconditions have improved, the energy value it reports starts from null. So the value in the frontpage is in fact incorrect after a reset of the inverter. This can be checked in the journal. The energy increases in the database will be correct however. So the total energy in the database at the end of the day is also correct.<br><br>
This means that the reported produced energy in the database is invulnerable for the inverter resets. The charts and statistics will be correct.