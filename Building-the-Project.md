There are a few prerequisites that need taken care of for your build environment.

### Hardware

I used a Pi4B for dev but plan to run it on a Pi3B.  I use the built-in RealVNCserver to access the headless Pi board remotely using the RealVNCViewer app on my Windows machine.  You can use a local screen and keyboard to get started but eventually this will get installed in a box possibly on or near your RF Unit which could be on a tower or in a tree for some of us who live in a HOA restricted world.  There are other remote access methods that will work as well. The status output is simple 1 line text.
  
IO - You will use GPIO to operate relay or other devices.  I have 2 setups to choose from 

 - Relays, in my case 3 relay s on a "Pi Hat" board plugged onto the RPi board.
 - GPIO direct to a device.  I will use my Remote BCD Decoder board from my 905 USB band decoder project.  3 wires are BCD band info and 1 wire is PTT.  One wire for GND. The board requires 7-15V to operate. 

### Python 3.10 or higher
I tested on 3.12.3 using the virtual dev environment.  This lets you use multiple versions of Python more easily.   I later ran the finished program on a Pi 3B with Python 3.11 and no venv.

1. Install Python.  Consult online articles how to do this.

1. Set up the virtual dev environment.  I used this guide:
[Virtual Env Setup](https://www.geeksforgeeks.org/create-virtual-environment-using-venv-python/). 
   
   I used the name 'venv' for the target virtual environment so that is what you will see in my example command lines.  With venv active, you will see (venv) in front of your command line prompts.  

### Libraries
   
   You will need to install several required libraries
   - scapy.py
   - numpy
   - RPi.GPIO

### Code editing

   I used Geany but others will work.  Load TCP905v2.py into the editor to make any changes.  If no changes are needed you can skip this step.

### Run the program

1. Assuming you are in the directory where you placed the program TCXP905v2.py, on the venv command line run this

       sudo /home/pi/venv/bin/python ./TCP905v2.py

   In my case I need to run elevated, or I get a permission error.  I hope to remove that need in the future.  TO make things work right as sudo the full path is given to the venv version of Python vs. my normal version, whatever that may be.  Finally the './' in front of the TCP905v2.py says look in the current directory for TCP905v2.py

1. Configure for autostart

   Assuming you are installing this on a PI to be a dedicated band decoder then follow these steps

       Coming soon...
  
   



