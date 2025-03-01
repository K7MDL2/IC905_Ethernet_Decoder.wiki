Note: (1 March 2025) More information on packet contents, sizes, and message IDs have been found since this was written.  The TCP905.py program is the authorative source now, this page is out of date but still useful to understand how some of this works.
____________________________

In the packet captures values for the 2 VFOs can be found.  They swap places when you swap VFOs and each tracks with the radio dials with 1Hz resolutions.  They are LSB first so in little-endian format in 4 hex bytes, not in 5 or 6 BCD little-endian bytes as with CI-V. 

On 2M band the values are exactly that of the dial.  On higher bands there is one offset assumed, then they also track to 1Hz.   VFO update (tuning) messages appear to be 290 bytes long (total packet length).

In CI-V speak the VFOA and VFOB maybe be termed the Selected and Unselected VFO.

More info.  I hooked up a headless RPi4B to the switch mirror port and used WiFi to access the desktop. 
 
My first goal was to activate a GPIO pin upon TX and RX.  Saving the GPIO part for later, I am just working on correctly detecting the events of interest for now.   I have that working but there is more qualification needed.  For example several events issue 306 byte messages so some byte mapping is required.
 
I created a 1-line tcpdump script to pipe into simple Python programs to further explore the IP messages.  The below script can be run on the command line and you will see the last line of the 306 byte long message.  Delete everything after the 306 to see the whole message.  Change the length from 306 to 290 or other lengths to see VFO events and more per the earlier emails.  

There are several TCP message sizes that contain the VFO values, so far it seems the selected VFO value is always at 0x00b8 and the unselected VFO is at 0x00c4 in each of these TCP port 50004 messages (this is relative to the start of the TCP payload data, not the total packet length which is 66 bytes longer).  I observed that when at least one of the VFOs is in CW mode, extra data is tacked onto the messages, probably for things like CW in sideband offsets and such.  Probably happens for other modes like DV as well.  
 
I called this script Cap905 (set it executable).  The script output is piped into Proc905.py.
 
sudo tcpdump -n -l -i eth0 -A -x dst port 50004 and length == 306 | grep --line-buffered "0x0120:" | stdbuf -oL strings -n10
 
These events generate 306 byte long messages.  There may be more.  I have not tried all the controls yet. 

PTT
0x0123 (last byte)
TX = 01
RX = 00
 
RF Power
0x0120 and 0x0049 - change with RF Power for a range of 00 to FF.  
0x0044 changes with other values.  If TX Limit is hit then there are no 306 byte messages issued.  Did not check for other sizes yet.
 
Compression
0x0121 (and another byte) changes with Compression. This byte matches the displayed compression level on the screen. The other byte(s) do not.
 
VFOA (or maybe selected VFO)
0x00EF is MSB for 4 bytes
0x00F0 is Mode (7=FM, 1 = USB, likely same as in CI-V)
 
VFOB (or unselected VFO maybe)
0x00FB is MSB for 4 bytes
0x00FC is Mode 

There are more such as time synch, mode, split, preamp, attenuator, data mode.  See the TCP905.py program.

For a band decoder what we care about the most is frequency and PTT.  The PTT value seems pretty reliable.  The frequency byte positions seem reliable even if it does not make sense for their values, as long as it is consistent then we know when we see certain value ranges it must be XX band.

---------------------------------

Here is some packet capture data for the VFO at the band edges to determine the range for each band we need to look for.

    144,000,000  =  8061 ca49 if tuning up form 5950.0Mhz
    144,000,000  =  0044 9508 =>144,000,000
    144,000,001  =  0144 9508
    148,000 ,000  =  004d d208 =>148,000,000

    Turn 1 Hz, hear the transition beep, dial is 430.000.000,
    430,000,000  =  c0c7 c40d => 231,000,000
    Turn 1Hz more
    430,000,000  =  c1c7 c40d => 
    449,999,999  =  bff4 f50e => 250,999,999
    450,000,000  =  c0f4 f50e => 251,000,000

    1240,000,000  =  c0d5 eb14 => 351,000,000
    1300,000,000  =  c05c 7f18 => 411,000,000

    2300,000,000  =  c05c 7f18 => 411,000,000

    2300,000,001  =  8170 7f21 => 562,000,001
    2450,000,000  =  0042 702a => 712,000,000  (+150Mhz)

    5650,000,000  =  c036 6639 => 963,000,000
    5760,000,000  =  40ae f43f => 1073,000,000 (+110)
    5925,000,000  =  8061 ca49 => 1238,000,000 (+275)

    5925,000,000  =  0044 9508 if tuning down 1Hz from 144.000Mhz

I did not have the 10G Xvtr hooked up when the above was determined.  I have since tested 10G. 

    1389000000  = 10.0GHz   = offset is 8611000000MHz
    1889000000  = 10.5GHz  

On the exact 1Hz transition between bands the 290 byte message may not occur or can still have an old number.  There may be another message that overrides it, I was not looking at all possible messages this time. 

With this data I can add frequency bands to the Python script along with the existing PTT events.  Then add GPIO to do something with that data.

If you swap VFOs the values swap positions in the 290 byte message.  Seems like many messages share the same base data like VFOs and mode, then tack on extras stuff at times.  If the selected VFO is in FM with duplex enabled then the unselected VFO will be the RX +/- the duplex offset, not the VFOB frequency.

As of 4 Feb 2025 I have replaced the scripts with a standalone Python program using scapy which is a Python extension of tcpdump and can use the same BPF packet filtering rules I used in the scripts.   I still use the tcpdump command line at times to review the full traffic and learn more about the messages.  There are several print lines in the Python program TCP905.py that detail packet and payload lengths, do a hex dump, or show other extracted data.  I also have various BPF filter rules commented out to explore different size messages.

Later in February 2025 scapy was replaced with tcpdump due to memory leak issues in scapy. Performance also improved.  Further, I have determined some packets can be different lengths, have message IDs, and may occur on some bands and mode combos and not others.   The current TCP905.py program accounts for all of this.
