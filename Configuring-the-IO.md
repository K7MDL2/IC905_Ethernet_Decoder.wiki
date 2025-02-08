The band decoder will activate GPIO.  Here are 2 examples.

1. Controlling 'PiHat' relay module

        Details coming

1. Direct connection to a BCD band decoder board 

   I have multiple Band Decoders of my own design here and most can use BCD input.  Several commercial decoders accept BCD as well.  In this example I will use my simple Remote BCD Decoder board from my 905 USB Band Decoder project.

   4 GPIO pins are set up.  3 as BCD encoded lines to select 1 of 6 BAND outputs on a remote decoder board. 1 pin signals PTT.  The decoder will route the PTT signal to one of the outputs based on the BAND selected.

        Details coming