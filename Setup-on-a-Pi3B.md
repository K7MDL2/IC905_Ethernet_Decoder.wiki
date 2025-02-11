I did new install on a Pi 3B board following these steps.  They would be the same on a Pi4B. 

Connect Pi ethernet cable to mirrored port on the IC-905 VLAN switch - see other Wiki pages about this part
Optional - Connected a monitor and USB wireless keyboard to help watch setup and get my IP address.  You can get the addresses through other means such as your router's DHCP server listings.
Connected 5V power to the micro-USB port

On my PC 
I downloaded and installed the Raspberry Pi imager tool from https://www.raspberrypi.com/software/
Plugged in a 32GB micro SD card to the PC to write the OS image to.

Run the Pi Imager tool


Select the Device, Raspberry Pi 3 in my case

![{7D43CB3E-D8F4-4754-BDE8-E1A5D18ACC19}](https://github.com/user-attachments/assets/f5fa7e06-920c-47b4-8714-7fa324fd24e6)

Select Raspberry Pi OS (other)

![{68DDF76D-0C45-4FAA-9EB6-8AC719EC94F7}](https://github.com/user-attachments/assets/8a1fac04-5ddf-4d37-a4e3-3107b23c8a82)

Select Raspberry Pi OS Lite (64-bit) (bookworm)
![{BEE004C7-CEEF-46BD-8006-B95719D827EA}](https://github.com/user-attachments/assets/12a46341-9ba8-40ec-94e9-b5f8a8fb9daa)



Customize Settings -> Edit settings for log name and pwd
   ssh login name and pwd (I used password auth option - key option more secure but my Pi will be installed on an isolated VLAN with the 905 so not worried about it now.  That said the WiFi connection may be on the home LAN.)
   Wifi enabled
Save Settings

After SD card prepared, inset and booted up OK.
Accessed via keyboard with my login name
Ifconfig to get hte IP addresses for LAN (eth0) and WiFi (wlan0)
On a PC, opened a terminal windows and ran ssh <wifi-ip-address-of-Pi3b>

In ssh session 
Sudo apt update
Sudo apt upgrade
Python --version showed 3.11, > 3.10 so should be OK.
Sudo apt install pip
Sudo apt install python3-scapy
Sudo apt install python3-numpy (was already there)
Sudo apt install python3-RPi.GPIO
Sudo apt install git
git clone https://github.com/K7MDL2/IC905_Ethernet_Decoder.git
Cd IC905<TAB> <ENTER> to change directory to our project
Sudo pythonTCP905v2.py
