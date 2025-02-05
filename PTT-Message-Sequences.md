##PTT sequence 

### SSB - No split - vfoB on same band also SSB

e8 01 RX

e8 00 TX start when Ptt pushed - like a trigger maybe

e8 01 get this after TX starts

fc 00 ...

f8 00 maybe get this in middle

fc 00 .... many until RX..    fc 00 streams with occasional f8 00 in middle

e8 00 TX End - trigger PTT change, now RX

d8 01 frequency update

50 03 NMEA data - sometimes

e8 01 RX idle


### CW - No split

e8 01 RX

e8 00 TX start when Ptt pushed - like a trigger maybe

e8 01 get this after TX starts

...PTT down... ( no key applied)

e8 00 TX END, Now RX

d8 01 frequency info

50 03

e8 01 RX idle



### SSB - Split On - vfoB on same band also SSB

e8 01 RX

e8 00 TX start when Ptt pushed - like a trigger maybe

e8 01 get this after TX starts

fc 00 ...

f8 00 maybe get this in middle

fc 00 .... many until RX..    fc 00 streams with occasional f8 00 in middle

e8 00 TX End - trigger PTT change, now RX

d8 01 frequency update

50 03 NMEA data 

e8 01 RX idle

### SSB - Split ON, VFO b on different band, also SSB (may have been in CW on VFOB recheck)

e8 01 RX

e8 00 TX start when Ptt pushed - like a trigger maybe

e8 01 get this after TX starts

fc 00 ... many until RX..    fc 00 streams with occasional f8 00 in middle

e8 00 TX End Now in RX

d8 00 frequency update

50 03 

e8 01 RX

### FM - duplex 2M 

e8 01 RX

e8 00 TX start when Ptt pushed - like a trigger maybe

d0 00 TX start for some mix of conditions.  Not for split

e8 01 get this after TX starts

fc 00 ... 

f8 00  1x

fc 00 many until RX..    fc 00 streams with occasional f8 00 in middle

e8 00 TX End

d8 00 frequency update

30 03 NMEA string follows un-key likely for position and time update

e8 01 RX Idle
