The installation process is the same as the Pi 3B.  Follow that Wiki for step-by-step instructions.
https://github.com/K7MDL2/IC905_Ethernet_Decoder/wiki/Setup-on-a-Pi3B.  After it was running on the SD card image, I used the Rpi image utility to image an attached NVMe SSD then changed the boot order.  The boot/firmware/config.txt and rpi-eeprom need changes for this to boot and is well documented online.

Once the OS is installed the only difference so far is that the Pi 5 is using rpi-lgpio library instead of the rpi.gpio library.  They are used the same way inside the program, you just install the appropriate library for the model Pi board you are using.

The install script checks the model number (cat /proc/device-tree/model) and if it is '5' then it installs rpi-lgpio instead of the other library.

I have 4 relays on a PI HAT to control a coax switch for 3 bands. I use the 4th relay to switch 28V power to the POE++ inserter so I can remotely power cycle the RF unit.  I put a line 

    gpio=16=op,dh

into the /boot/firmware/config.txt to turn on the 28V when Pi boots up.  I can then manually use the following 2 commands to control the power.   
    
    pinctrl set 16 op dh
    pinctrl set 16 op dl

I find this sometimes helps when the controller has trouble connecting with the RF Unit after a disconnect.

Here is what my assembly looks like

![20250226_185834](https://github.com/user-attachments/assets/7edf78a2-b871-4082-ad2b-b41116220115)

![20250226_185858](https://github.com/user-attachments/assets/8a60b02e-4d9a-4c81-97f9-b609e83d361d)

![20250226_190148](https://github.com/user-attachments/assets/be288286-3d33-4a0e-952f-56c52a5161ab)

![20250226_190209](https://github.com/user-attachments/assets/f6d56f52-b10a-4783-a3bb-ba6d2fefe5f9)
