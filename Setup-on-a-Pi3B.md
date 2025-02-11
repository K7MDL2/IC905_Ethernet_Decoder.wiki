I did new install on a Pi 3B board following these steps.  They would be the same on a Pi4B. 

Connect Pi ethernet cable to mirrored port on the IC-905 VLAN switch - see other Wiki pages about this part
Optional - Connected a monitor and USB wireless keyboard to help watch setup and get my IP address.  You can get the addresses through other means such as your router's DHCP server listings.
Connected 5V power to the micro-USB port

On my PC 
I downloaded and installed the Raspberry Pi imager tool from https://www.raspberrypi.com/software/
Plugged in a 32GB micro SD card to the PC to write the OS image to.

Run the Pi Imager tool.   Shown here with my  selections already made.

![image](https://github.com/user-attachments/assets/cd3f27be-d072-4a35-9453-a58f26970fff)

Select the Device, Raspberry Pi 3 in my case

![{7D43CB3E-D8F4-4754-BDE8-E1A5D18ACC19}](https://github.com/user-attachments/assets/f5fa7e06-920c-47b4-8714-7fa324fd24e6)

Select Raspberry Pi OS (other)

![{68DDF76D-0C45-4FAA-9EB6-8AC719EC94F7}](https://github.com/user-attachments/assets/8a1fac04-5ddf-4d37-a4e3-3107b23c8a82)

Select Raspberry Pi OS Lite (64-bit) (bookworm)

![{BEE004C7-CEEF-46BD-8006-B95719D827EA}](https://github.com/user-attachments/assets/12a46341-9ba8-40ec-94e9-b5f8a8fb9daa)

Choose Edit Setting button

![{6BE520AC-C3BD-4B2D-BC46-72368C49A5C1}](https://github.com/user-attachments/assets/a6abeef8-f24d-45eb-b0da-1686b47f7f17)

On the General Tab

Edit settings for hostname, username and password, wireless LAN SSID and password, and your locale settings.

![{9D976FB4-6D67-4B45-A51B-61DD2707A3F6}](https://github.com/user-attachments/assets/212c167c-64db-4fe3-98a5-8794745ed440)

On the Service Tab

Check enable SSH
Choose one of the login auth methods

![{87D955B8-2C0C-42CC-BFB2-C40367644C60}](https://github.com/user-attachments/assets/960a9a83-4b7a-4369-b3b7-f19e9252e12f)

Press SAVE button.

Back on the 'Use OS customization?' dialog box, now press the YES button

You are now warned that the SD card you chose will be overwritten.  Make sure you chose the SD card and not your hard disk!

![{ABEB96BD-B38B-4ACD-BC9C-1EBCA64E2EDA}](https://github.com/user-attachments/assets/669922a3-6a63-46d1-9cec-f4a816632b59)

It then goes on with write and verify status display.
After your SD card is prepared, insert it into the Pi micro SD card slot.  Note the gold contacts will face up toward the PC board.
Turn on power to the Pi.  It should boot up after long scrolling setup messages are done.
Using my USB keyboard I logged in and ran the 'ifconfig' command to get the IP addresses for LAN (eth0) and WiFi (wlan0)

    ifconfig 

![{2CD2EA4A-6AAA-4C02-9D69-8C332E087B14}](https://github.com/user-attachments/assets/33e253b2-b659-4acc-b24a-3cc0f430e99f)

![{547E930B-4EBF-4868-9A72-4408F029B59A}](https://github.com/user-attachments/assets/82eadf14-1053-4ff4-8ed3-94d5bec0f31a)

interface 'eth0' is the wired LAN and will only listen to the IC-905 control head to RF unit TCP-IP traffic.
interface 'wlan0' is the WiFi connection we want to connect to the Pi remotely with next.  Write down that IP address.

On a PC, open a terminal window and run ssh <wifi-ip-address-of-Pi3b>
In the ssh session, run these commands to update the OS and set up our working environment

    sudo apt update
    sudo apt upgrade
    Python --version showed 3.11, > 3.10 so should be OK.
    sudo apt install pip
    sudo apt install python3-scapy
    sudo apt install python3-numpy (was already there)
    sudo apt install python3-RPi.GPIO
    sudo apt install git
    git clone https://github.com/K7MDL2/IC905_Ethernet_Decoder.git

    [ To be inserted here - instructions to auto start the program to run attended with no user login required. ]

    cd IC905_Ethernet_Decoder
    sudo python TCP905v2.py

You should see some initial GPIO pin init usage warnings

![{EA07AD3B-230C-4ED9-A37C-5F2500A8ABF0}](https://github.com/user-attachments/assets/987bd150-537a-473e-8e86-23d627f1544a)

Operating the radio, changing bands and pressing PTT a few times, here is what my screen looks like.

![image](https://github.com/user-attachments/assets/4152bf6a-5b74-43a8-b9b3-495d514ccc7d)

Press Ctl-C one or more times to exit the program.

Command history is saved so you can press the up cursor key to recall past comands.

