The installation process is the same as the Pi 3B.  Follow that Wiki for step-by-step instructions.
https://github.com/K7MDL2/IC905_Ethernet_Decoder/wiki/Setup-on-a-Pi3B

The only difference so far is that the Pi 5 is using rpi-lgpio library instead of the rpi.gpio library.  They are used the same way, you just install the appropriate library for the model Pi board you are using.

The install script checks the model number (cat /proc/device-tree/model) and if it is '5' then it installs rpi-lgpio instead of the other library.

I have 4 relays on a PI HAT to control a coax switch for 3 bands. I use the 4th relay to switch 28V power to the POE++ inserter so I can remotely power cycle the RF unit.  I put a line 'gpio=16=op dh' into the /boot/firmware/config.txt to turn on the 28V when Pi boots up.  I can then manually use the following 2 commands to control the power.   
    pinctrl set 16 op dh
    pinctrl set 16 op dl

I find this sometimes helps when the controller has trouble connecting with the RF Unit after a disconnect.
