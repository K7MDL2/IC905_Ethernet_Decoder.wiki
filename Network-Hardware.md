This describes what networking hardware I used in my testing and field install

### Network Switches
TP-Link TL-SG116E 16-port managed switch in the house
TP-Link TL-SG105E 5-port managed switch in the outside equipment cabinet near my antennas 100+ cable feet away formmy shack.  The RF unit is another 50 cable feet away.

### POE++ Inserter
Industrial PoE++ Gigabit Injector 12-48VDC Input - Din Rail/Wall Mount,IEEE 802.3 95W  

https://www.amazon.com/dp/B0DHVJ9SNP

This item is sold under many labels and prices - shop around
This is LTPOE++ Type 3 compatible, power on all 4 wire pairs.  I run it with 28V.  It is not stable at 12.0V, it needs closer to 14V minimum.  Higher voltage is also less current draw.


### VLAN configuration

The below are snapshots of the 2 switches 802.1Q VLAN and PVID configuration.   I am using the TP-Link EasySmart Config application.  You can also log onto each switch's web interface.


The 16 port switch config

VLAN

![image](https://github.com/user-attachments/assets/f8478921-f671-4736-8429-789ab787f781)

PVID

![image](https://github.com/user-attachments/assets/6eb931f2-d62c-400b-8b39-50911958faff)

Port Mirroring

![{E1FE4DFC-5192-4E0A-9F10-C3E6579973E4}](https://github.com/user-attachments/assets/300ac4cd-9856-4a21-9744-03fa5f83b4cc)

Scrolling down to see Port 16 is now greyed out since it is already selected.

![{BAF3EF6F-18CB-482E-B236-2175971AF3BC}](https://github.com/user-attachments/assets/5dc922df-8278-4fe6-876a-32566b2a36a9)

The 5-port switch config

VLAN

![image](https://github.com/user-attachments/assets/d931969e-7ad8-429f-a496-696cdb25d012)

PVID

![image](https://github.com/user-attachments/assets/8dece239-96eb-4849-b133-57dd000f8b02)

Port Mirroring

![{3BDBBBDF-27D0-4F7C-A9B6-0C9EA05F3CFC}](https://github.com/user-attachments/assets/2d31ae23-0f51-4247-9557-1b748ad34a49)


* Port 1 on each switch is the inter-switch trunk line.  The house traffic and radio VLAN traffic both travel over this line connecting the switches.   The radio [packets are tagged (802.1Q VLAN tagging) and routed to only ports 2 and 3 on each switch.
* Port 2 on the house switch is the IC-905 controller to RF Unit connection.
* Port 2 on the remote switch is the IC-905 RF Unit connection.
* Port 3 on each switch is in the same VLAN as Port 2 to permit connecting a network monitor directly in.  In practice I do not use it since port mirroring works well. It does allow easy recabling so that the controller and RF unit plug into just 1 switch instead of 2 which might be a bench test scenario.
* Port 4 on the house side switch is the house traffic (connect to my router and other switches)
* Port 4 on the remote side switch is my VHF band decoder and power monitor.  Can free up Port 3 if another port is needed.
* Port 16 on the house switch and port 5 on the remote switch - The last port on each switch is set to mirror port 2.   It gets normal house network traffic. Via port mirroring it also gets all (read-only) traffic from port 2 (the radio) of each switch.  The controller's LAN port connection is on the house network which can be on ports 4-15 if this your main switch or on the house main switch/router. I will likely replace the main house 16 port switch with the SG-116E switch, no need for 2 16 port switches in the same room.









