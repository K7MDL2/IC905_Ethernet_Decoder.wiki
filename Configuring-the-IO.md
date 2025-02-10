The main purpose of this program is to continuously monitor the RF Unit ethernet frequency and PTT events to operate IO pins that in turn operate antenna and radio equipment on band changes and transmit/receive events.  The program is written in Python and should run on several computer and OS combinations like Linux and Windows and will at minimum display on screen what it finds.  It needs some way to operate relays and such so IO pins are required.  

CPU boards like the Raspberry Pi run some form of Linux and have general purpose IO pins (GPIO) and are small and relatively low cost.  You could have i2c, serial, or USB connected IO if you add the code to operate them.  Depending on your equipment to be operated, the GPIO interface needs will vary.  GPIO is usually 3.3V or 5V with limited current handling and little or no noise or transient voltage protection.  You would not want to run it outside the house or any long distance unbuffered.

The code today will support GPIO on the Raspberry PI 4B and 3B with 2 examples provided here. More ways codl be provided in the future.

1. Use a small number of IO lines to control an external band decoder using BCD encoding where 3 wires can control up to 8 outputs.  If the wiring is short and protected it can probably be unbuffered.

1. Operate equipment like relays directly with the GPIO pins.  Some relay and coax switches are "TTL" compatible.  Others, including equipment located at a distance need to be buffered.

The first step is to decide on what gear you will operate and if they will be buffered or not. Buffering usually inverts the logic which affects the configuration values choices.  Many relay or optocoupler modules can be directly driven by 3-5V IO signals.  We can then assign the equipment to IO pins.  The RPi has a good amount of free GPIO pins.

__________________________
 
This part is being redesigned to support BCD and custom outputs patterns.  It will change soon

## Assign GPIO pins to bands

This table is located in the top of the TCP905v2.py file and is populated with pin assignments for the Raspberry PI 4B.  I will soon test this on a Pi3B and update this if there are any changes needed.   Other model CPUs may require different pins, or you may have no IO pins at all and use serial output maybe.

The table has 2 "key:value" pairs for each of the 6 bands the 905 supports today.  One band_pin which will be activated when the associated band is active.  The ptt_pin associated with each band is activated when the radio is in transmit (PTT active) on a given band.  This is the PTT breakout feature.

To assign a GPIO pin simply change the band_pin or ptt_pin values for each of the 6 bands in this table or use my defaults.

       #  These band edge values are based on the radio message VFO
       #    values which have no offset applied
       #  We use this value then once we know the band we can add the
       #    fixed offset and then display the actual dial frequency
       #  The 10G band values in this table are just dummy values until
       #    the 10G transverter is hooked up to observe the actual values

       Freq_table = { '2M': {
                    'lower_edge':144000000,
                    'upper_edge':148000000,
                        'offset':0,
                      'band_pin':26,
                   'band_invert':false
                       'ptt_pin':21,
                    'ptt_invert':false,
                },
                '70cm': {
                    'lower_edge':231000000,
                    'upper_edge':251000000,
                        'offset':199000000,
                      'band_pin':19,
                   'band_invert':false
                       'ptt_pin':20,
                    'ptt_invert':false,
                       
                },
                '23cm': {
                    'lower_edge':351000000,
                    'upper_edge':411000000,
                        'offset':889000000,
                      'band_pin':13,
                   'band_invert':false
                       'ptt_pin':16,
                    'ptt_invert':false,
                },
                '13cm': {
                    'lower_edge':562000000,
                    'upper_edge':712000000,
                        'offset':1738000000,
                      'band_pin':6,
                   'band_invert':false
                       'ptt_pin':12,
                    'ptt_invert':false,
                },
                '6cm': {
                    'lower_edge':963000000,
                    'upper_edge':1238000000,
                        'offset':4687000000,
                      'band_pin':5,
                   'band_invert':false
                       'ptt_pin':1,
                    'ptt_invert':false,
                },
                '3cm': {
                    'lower_edge':2231000000,
                    'upper_edge':2251000000,
                        'offset':99989000000,
                      'band_pin':0,
                   'band_invert':false
                       'ptt_pin':7,
                    'ptt_invert':false,
                }
            }
 
Consider logic inversion.  Buffering 'usually' inverts the signal.  If you buffer at the source and the destination then the inversions cancel out.  In the code below the table you find "class OutputHandler:".  This section of the code is called to operate any IO we have.   It uses the above key:value pairs for each band.  At startup we can specify the initial state, high or low as seen in the function below.  GPIO.setup has "initial=GPIO.LOW" specified.   It can be HIGH or LOW as you need.

    #  __________________________________________________________________
    #    
    #  GPIO outputs for Band and PTT
    #  __________________________________________________________________
    #
    
    class OutputHandler:     
    
      def gpio_config(self):
          GPIO.setmode(GPIO.BCM)
          for __band_name in Freq_table:
              # Found a band match, set io pins to output mode
              GPIO.setup(Freq_table[__band_name]['band_pin'], GPIO.OUT, initial=GPIO.LOW) 
              GPIO.setup(Freq_table[__band_name]['ptt_pin'],  GPIO.OUT, initial=GPIO.LOW)
          print("GPIO pin mode setup complete")
  
To invert the pin logic state set band_invert and ptt_invert values to true or false as needed.  Each pin is independent of the others.  



### Controlling 'PiHat' relay module

       Details coming


### Direct connection to a BCD band decoder board 

   I have multiple Band Decoders of my own design here and most can use BCD input.  Several commercial decoders accept BCD as well.  In this example I will use my simple Remote BCD Decoder board from my 905 USB Band Decoder project.

   4 GPIO pins are set up.  3 as BCD encoded lines to select 1 of 6 BAND outputs on a remote decoder board. 1 pin signals PTT.  The decoder will route the PTT signal to one of the outputs based on the BAND selected.

        Details coming