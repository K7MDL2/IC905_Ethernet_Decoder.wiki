Update May 30, 2026 : Program rev is now v3.1.  Added ptt_delay (per band) to config file, helps with amps and LNA switching. Default is 30msec.  Also added some data typing.

The main purpose of this program is to continuously monitor the RF Unit ethernet frequency and PTT events to operate IO pins that in turn operate antenna and radio equipment on band changes and transmit/receive events.  The program is written in Python and should run on several computer and OS combinations like Linux and Windows and will at minimum display on screen what it finds.  It needs some way to operate relays and such so IO pins are required.  

CPU boards like the Raspberry Pi run some form of Linux and have general purpose IO pins (GPIO) and are small and relatively low cost.  You could have i2c, serial, or USB connected IO if you add the code to operate them.  Depending on your equipment to be operated, the GPIO interface needs will vary.  GPIO is usually 3.3V or 5V with limited current handling and little or no noise or transient voltage protection.  You would not want to run it outside the house or any long distance unbuffered.

The code today will support GPIO on the Raspberry PI 4B and 3B with 2 examples provided here. More ways codl be provided in the future.

1. Use a small number of IO lines to control an external band decoder using BCD encoding where 3 wires can control up to 8 outputs.  If the wiring is short and protected it can probably be unbuffered.

1. Operate equipment like relays directly with the GPIO pins.  Some relay and coax switches are "TTL" compatible.  Others, including equipment located at a distance need to be buffered.

The first step is to decide on what gear you will operate and if they will be buffered or not. Buffering usually inverts the logic which affects the configuration values choices.  Many relay or optocoupler modules can be directly driven by 3-5V IO signals.  We can then assign the equipment to IO pins.  The RPi has a good amount of free GPIO pins.

__________________________

### Assign GPIO pins to bands

There are 2 tables with values you can customize to suit your particular needs.  

Freq_table:  

The Freq_table is located in the top of the TCP905v2.py file.

It has 5 key:value pairs for each of the 6 bands.  When a radio frequency is received the table is searched using the lower and upper edge values to map it into a known band. Here is what the 2M band portion looks like.

     Freq_table = { '2M': 
                    {
                      'lower_edge':144000000,
                      'upper_edge':148000000,
                          'offset':0,
                            'band':0b00000001,  #  0x01 or decimal 1
                             'ptt':0b00000001,
                    },
                    ...

When a band match is found, the offset value is added to the value received from the radio to get the dial frequency.

The band and ptt values here are shown in binary format with each bit representing a mapping to 1 of the 6 GPIO pins for band and also for ptt.  The Most Significant Bit is on the left, the Least Significant Bit on the right side.  8 bits are shown but we are only using the lower 6 bits so the upper 2 bits will always be 0.   The actual GPIO pin assignments are in a 2nd table.

The default configuration is 1 IO pin per band, both for band and ptt.  This is called a 1 of 6 pattern.  There is 1 and only 1 GPIO pin activated per band in this config.   

For BCD outputs the values will range from 0 to 5.  I have noted their values in the comment next to each value.  BCD will have 0-3 pins active per band.  PTT only uses a single PTT GPIO output pin.

Here is the full table.

    Freq_table = { '2M': {
                    'lower_edge':144000000,
                    'upper_edge':148000000,
                        'offset':0,
                          'band':0b00000001, # BCD will be 0 (same as 0b00000000)
                           'ptt':0b00000001, # BCD will be 1
                },
                '70cm': {
                    'lower_edge':231000000,
                    'upper_edge':251000000,
                        'offset':199000000,                  
                          'band':0b00000010, # BCD will be 1 (same as 0b00000001)
                           'ptt':0b00000010, # BCD will be 1
                },
                '23cm': {
                    'lower_edge':351000000,
                    'upper_edge':411000000,
                        'offset':889000000,
                          'band':0b00000100,# BCD will be 2 (same as 0b00000010)
                           'ptt':0b00000100,# BCD will be 1
                },
                '13cm': {
                    'lower_edge':562000000,
                    'upper_edge':712000000,
                        'offset':1738000000,
                          'band':0b00001000,# BCD will be 3 (same as 0b00000011)
                           'ptt':0b00001000,# BCD will be 1
                },
                '6cm': {
                    'lower_edge':963000000,
                    'upper_edge':1238000000,
                        'offset':4687000000,
                          'band':0b00010000,# BCD will be 4  (same as 0b00000100)
                           'ptt':0b00010000,# BCD will be 1
                },
                '3cm': {   # NOTE * for 10GHz these are only guesses until I connect my 10G transverter and test.
                    'lower_edge':2231000000,
                    'upper_edge':2251000000,
                        'offset':99989000000,
                          'band':0b00100000,# BCD will be 5  (same as 0b00000101)
                           'ptt':0b00100000,# BCD will be 1
                               #   76543210 <- bit position index.  Boits 6 and 7 will always be 0 and are ignored
                }
            }

For a custom pattern you put a '1' in the bit position matching the GPIO pin position you want activated. 10GHz is bit 5 (numbered 0 to 7 with 7 on the left) and 144Mhz is bit 0, the far right side bit. 

My Remote BCD Decoder board uses 3 wire BCD with input values 0-5. 1 wire input is for PTT.  It is 1of 8 decoder. All inputs are buffered so when all 3 inputs lines are high (logic 1) the first band output is active.  The matching PTT output will be active when the PTT goes high (logic 1). The 905 USB Decoder inverts all of it outputs so this in effects cancels that inversion making inversion irrelevant when programming the USB Decoder outputs. The Pi outputs may or may not need inversion depending on what IO device you elect to use.
________________________________

IO_table: 

The IO_table contains "key:value" pairs that assign a GPIO pin number for each of the 12 pins we need.  I have prepopulated the table but you can change them to any unused pin if needed.  The pin numbers I used apply to a Raspberry PI 4B.  I will soon test this on a Pi3B and update this if there are any changes needed.   Other model CPUs may require different pins, or you may have no IO pins at all and use serial output maybe (new code required).

By default, I have one and only one GPIO pin activated per band.  The ptt IO pin associated with each band is activated only when the radio is in transmit (PTT active).  This is the PTT breakout feature.

      IO_table = {     
                 0x01 : {
                      'band_pin':26,          # For 3-line BCD this is the A (lowest bit) line
                   'band_invert':False,       # set invert as needed for each pin.  Usually set to True for relay modules
                       'ptt_pin':21,          # For 3-line BCD this will be the single PTT out line
                    'ptt_invert':False,
                     'ptt_delay':30,          # delay before PTT activates in milliseconds for amps and LNAs 
                 },
                 0x02 : {
                      'band_pin':19,          # For 3-line BCD this is the B (middle bit) line                    
                   'band_invert':False,
                       'ptt_pin':20,          # For 3-line BCD set to 0
                    'ptt_invert':False,
                     'ptt_delay':30,
                 },
                 0x04 : {
                      'band_pin':13,          # For 3-line BCD this is the C (highest bit) line
                   'band_invert':False,
                       'ptt_pin':16,          # For 3-line BCD set to 0
                    'ptt_invert':True,
                     'ptt_delay':30,
                 },
                 0x08 : {
                      'band_pin':6,           # For 3-line BCD set to 0
                   'band_invert':False,
                       'ptt_pin':12,          # For 3-line BCD set to 0
                    'ptt_invert':False,
                     'ptt_delay':30,
                 },
                 0x10: {
                      'band_pin':5,           # For 3-line BCD set to 0
                   'band_invert':False,
                       'ptt_pin':1,           # For 3-line BCD set to 0
                    'ptt_invert':False,
                     'ptt_delay':30,
                 },
                 0x20 : {
                      'band_pin':0,          # For 3-line BCD set to 0
                   'band_invert':False,
                       'ptt_pin':7,          # For 3-line BCD set to 0
                    'ptt_invert':False,
                     'ptt_delay':30,
                }
            }

Logic inversion:

Buffering 'usually' inverts the signal.  If you buffer at the source and the destination then the 3 inversions cancel out.  If all of your outputs are buffered (inverted) only once, the pattern can be inverted to match by making 000100 into 111011.  There is an easier way provided though.  Simply set the values for 'band_invert' or 'ptt_invert' to 'True' for each pin that is inverted.  This way you still set the active pin to 1 and idle pins to 0 in the Freq_table as before.  It also allows for a mix of inverted and not-inverted outputs.

See this Wiki page for an full example of the config file

https://github.com/K7MDL2/IC905_Ethernet_Decoder/wiki/The-Config-File

_____________________________

### Controlling 'PiHat' relay module

A module that plugs onto the Pi board is called a 'Pi Hat' module.  The relays modules I tried has optocouplers and required the band_invert and ptt_invert be set to True.  The config is nearly identical to the BCD config details in the comments in the above example depending on what you want to do with the relays.

______________________________

### Configuring the program to run unattended

In normal practice the decoder will be in a remote location with no screen or keyboard, perhaps no remote access at all depending on the network and Wi-Fi connections available (not).  We need to set the program to start automatically on CPU startup and to auto-restart if it unintentionally stops.   The Decoder905_install.sh script setup the program under systemd to accomplish this.  You can use systemctl and journalctl commands to see the status, history, and stop/start/disable/enable the service.  CPU reboots are noted in the service log.  It is good to review this history to make sure it is running OK and not restarting due to faults.  The program consumes very little CPU memory or processor time, it sits near idle between radio events.  TCP905v2 has a memory leak. V3 replaced the offending module and seems to work even better now.

______________________________

### Configuring the temperature sensor

A DHT11 temperature and humidity sensor may be used to monitor external ambient temps.  This sensor data along with the CPU temp is appended to the existing printed event line which is stored in /tmp/Decoder905.log.

To use the DHT11 sensor, wire it up 5V, GND and 1 GPIO pin on the Pi board.  I used pin 15 on a Pi 3B. The Decoder905_install.sh install script has a DHT11_PIN='15' variable setting at the top.  Change this number if you use a different pin.  Rerun the script to update the /boot/firmware/config.txt file so the OS can read the pin.  A reboot is required to take effect.

