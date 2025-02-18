There are a few prerequisites that need taken care of for your build environment.

### Hardware

Network - a more detailed Wiki page will be created later

I used a TP-Link TL-SG116E (or TL-SG108E) managed switch in the house.  The IC-905 control head plugs into this.  The cable running out towards the RF unit also plugs in.  These 2 ports are set up in an isolated VLAN.  Port Mirroring enabled on a 3rd switch port where our PC or Pi CPU will plug in to read-only monitor the radio IP traffic.  Enable mirroring on one of the 2 radio ports, I used both directions (ingress and egress, aka bidirectional).

The RF Unit requires a POE++ connection at 70W or more for power.  The ethernet cable running out to the RF unit from the house needs to plug into a POE++ inserter, 90W recommended.  I connect the house cable to an 8-port managed switch where I have a VLAN setup as well.  This is an extension of the house VLAN.  The non-VLAN ports connect the house to my other unrelated ethernet connected equipment outside.  A POE++ output port in the VLAN runs out to the RF Unit.   If the 905 is the only equipment on the outside cable then you can leave off the remote switch.   

CPU

I used a Pi4B for dev but plan to run it on a Pi3B.  I use the built-in RealVNCserver to access the headless Pi board desktop remotely using the RealVNCViewer app on my Windows machine.  You can use a local screen and keyboard to get started but eventually this will get installed in a box possibly on or near your RF Unit which could be on a tower or in a tree for some of us who live in a HOA restricted world.  There are other remote access methods that will work as well. The status output is simple 1 line text.  For the installed band decoder I plan to just use SSH and command line.
  
IO - You will use GPIO to operate relay or other devices.  I describe 2 scenarios:

 - Relays, in my case 3 relays on a "Pi Hat" board plugged onto the RPi board.
 - GPIO direct to a device.  I will use my Remote BCD Decoder board from my 905 USB band decoder project.  3 wires are BCD band info and 1 wire is PTT.  One wire for GND. The board requires 7-15V to operate. 

See this page for a Steb-by-step instruction to install and run on aPi 3B CPU

https://github.com/K7MDL2/IC905_Ethernet_Decoder/wiki/Setup-on-a-Pi3B


### Python 3.10 or higher
I tested on 3.12.3 using the virtual dev environment.  This lets you use multiple versions of Python more easily.   I later ran the finished program on a Pi 3B with Python 3.11 and no venv.

1. Install Python.  Consult online articles how to do this.

1. Set up the virtual dev environment.  I used this guide:
[Virtual Env Setup](https://www.geeksforgeeks.org/create-virtual-environment-using-venv-python/). 
   
   I used the name 'venv' for the target virtual environment so that is what you will see in my example command lines.  With venv active, you will see (venv) in front of your command line prompts.  

### Libraries
   
   You will need to install these external required libraries
   - tcpdump
   - python3-numpy
   - python3-rpi.gpio

### Code editing

Since I am using the Lite OS which has no desktop I used the built-in editor 'nano' but others will work.  

### Installing the program

See the Wiki Page at https://github.com/K7MDL2/IC905_Ethernet_Decoder/wiki/Setup-on-a-Pi3B

### Running the program manually 

Normally the program is started automatically in the background as a service.  To manually run it you first need to stop the service

    systemctl --user stop Decoder905.service
  

With the service shut down you can make code or config edits and test run the program manually.   Assuming you are inteh directory where your edited program lives run

    ./TCP905.py

Hit Ctl-C to quit.

If you want to retain the changes you made you can copy the program to /usr/local/bin and restart the service.  Or rerun the install script.  The modified program must be in the same folder with the install files and script.
   

### Configure for auto-start

The install script takes care of the auto-start configuration.  See this Wiki page for details

    https://github.com/K7MDL2/IC905_Ethernet_Decoder/wiki/Setup-on-a-Pi3B


