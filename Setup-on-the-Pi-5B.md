The installation process is the same as the Pi 3B.  Follow that Wiki for step-by-step instructions.

The only difference so far is that the Pi 5 is using rpi-lopi library instead of the rpi.gpio library.  They are used the same way, you just install the appropriate library for the model Pi board you are using.

The install script checks the model number (cat /proc/device-tree/model) and if it is '5' then it installs rpi-lgpio instead of the other library.


