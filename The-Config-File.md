There is now a configuration file to specify GPIO pins and patterns, DHT11 sensor parameters and pin.   This Wiki page shows an example of the file.  See the Configuring IO Wiki page for an explanation of the individual fields.  

The config file is a plain text file located in user's home directory.   If this file is not found, or is missing any parameters, programmed default values will be used.  At program startup, the config file is read, parsed, and valid values are used to overwrite default values.  IO pins are then initialized, and the program starts processing messages.

After editing ~/Decoder905.config, I suggest you make a backup of the file.   Each time you get an update from GitHub and run the install script, this file will be overwritten.  You can prevent this in various ways, one is by making it read-only.  This will however cause an error when the install script is run.  The new file may have additional parameters needed by the new program version so you should look at what has changed.

Comments may be used, they must be on a line of their own and start with # in the first column

Here is an example of the Decoder905.config as of 24 Feb 2025:

    #------------------------------------------
    # User settings
    #------------------------------------------

    # These are working values
    # enables a DHT11 temp/humidity sensor.  If false CPU still logged.
    DHT11_ENABLE=True
    
    # set how often the temps will be measured and recorded
    DHT11_TIME=300
    
    
    #----------------------
    # This is a dummy value waiting for coding
    #-----------------------

    # sets the gpio pin number for the install script to use in /boot/firmware/config.txt
    DHT11_PIN=14
    
    
    # --------------------------------
    # list of all band and ptt pin assignments, patterns and inversions   
    # 
    #  The values are integer and may be specified as decimal or hex format.
    # --------------------------------
    
    BAND_2M=0x01
    PTT_2M=0x01
    
    BAND_70cm=0x01
    PTT_70cm=0x01
    
    BAND_23cm=0x01
    PTT_23cm=0x01
    
    BAND_13cm=0x02
    PTT_13cm=0x01
    
    BAND_6cm=0x04
    PTT_6cm=0x01
    
    # Untested with 10GHz.  Position should not matter.  0 shuts off many SPxT coax switches
    BAND_3cm=0x00
    PTT_3cm=0x01
    
    
    # ---------------------------------
    # One or more pins may be mapped to one band so they are simply numbered
    #
    # The values are in decimal format.  Here I assigned all unused GPIO to a value of 0 which is the unused GPIO pin 0.
    # In this example no PTT pin are used and only 3 band pins are used corresponding with the 3 relays I am using at the 
    # moment.
    # ---------------------------------
    
    GPIO_BAND_0_PIN=5
    GPIO_BAND_0_PIN_INVERT=False
    GPIO_PTT_0_PIN=0
    GPIO_PTT_0_PIN_INVERT=False
    
    GPIO_BAND_1_PIN=6
    GPIO_BAND_1_PIN_INVERT=False
    GPIO_PTT_1_PIN=0
    GPIO_PTT_1_PIN_INVERT=False

    GPIO_BAND_2_PIN=13
    GPIO_BAND_2_PIN_INVERT=False
    GPIO_PTT_2_PIN=0
    GPIO_PTT_2_PIN_INVERT=False
    
    GPIO_BAND_3_PIN=0
    GPIO_BAND_3_PIN_INVERT=False
    GPIO_PTT_3_PIN=0
    GPIO_PTT_3_PIN_INVERT=False

    GPIO_BAND_4_PIN=0
    GPIO_BAND_4_PIN_INVERT=False
    GPIO_PTT_4_PIN=0
    GPIO_PTT_4_PIN_INVERT=False

    GPIO_BAND_5_PIN=0
    GPIO_BAND_5_PIN_INVERT=False
    GPIO_PTT_5_PIN=0
    GPIO_PTT_5_PIN_INVERT=False
