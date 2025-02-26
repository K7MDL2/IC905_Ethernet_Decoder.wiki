Note: The below was from the first observations in January 2025.  The current TCP905.py program versions have the definitive list of events I am using.  For example, there are multiple PTT events and lengths depending on the band and mode combos and other updates discovered since this was written. Byte locations vary among the messages also.
____________________________

PTT events are found in the last byte of 306byte long messages which are issued for PTT and a number of other controls like RF Power. I have listed some that I have found below.  The Message ID is in Byte 1 and is 0xE8.  An Idle radio streams out 0x01 in the 2nd byte every second or so.  On every PTT transitions the 2nd byte flips to 0x00 for 1 message then back to 0x01 acting like a trigger event.  ID OxFC replaces the 0xE8 during transmission along with an occasional 0xF8. Depending on the mode and features like duplex, split, cross band split, FM, there are additional message types.  For example, in FM mode you will get GPS data messages and also see GPS data tacked on to a normally short message.  See https://github.com/K7MDL2/IC905_Ethernet_Decoder/wiki/Message-ID-and-their-Functions for message flow examples.  If in a repeater band, duplex is ON, using the same byte as Split except that VFOB is replaced by the repeater TX frequency.  I handle this in the program so that when transmitting, the relays will be on the right band.  The 905 can transmit cross band.  I will activate the IO outputs to follow the TX frequency during TX and the RX frequency during RX periods.  TX may be on a different band than receive.

I have a Pi4B connected to a mirrored port on a managed switch to read-only monitor the comms between the RF unit and controller.  I use the tcpdump command and alter the filters as needed.  

While there is now a Python program the below shows some simple packet exploration methods I started with using standard utility apps like tcpdump running on the Pi or a PC.  I also used WireShark initially.  The TCP905v2 program has capability now to show message IDs or full hex dumps for any TCP message.

Here it is looking for port 50004 messages that are 306 bytes long and then filtering it further with grep to show only the last line of data in the packet.  I pipe the output to a Python program to further process and then eventually 
 activate GPIO for each PTT or Band change.

    sudo tcpdump -n -l -i eth0 -A -x dst port 50004 and length == 306 | grep --line-buffered "0x0120:" | stdbuf -oL strings -n10

------------------

These events generate 306 byte long messages. There may be more. I have not tried all the controls yet.   Many of the status bytes are in other packets waiting to be found.  And there is more than just PTT in the packets.  Some I found are listed below.

### PTT
0x0123 (last byte)
TX = 01
RX = 00
 
These status bytes are also in this packet ID 0x18

### RF Power
0x0120 and 0x0049 - change with RF Power for a range of 00 to FF.  
0x0044 changes with other values.  If TX Pwr Limit is hit then there are no 306 byte messages issued.  Did not check for other sizes yet.
 
### Compression
0x0121 (and another byte) changes with Compression. This byte matches the displayed compression level on the screen. The other byte(s) do not.
 
### VFOA (or maybe selected VFO)
0x00EF is MSB for 4 bytes
0x00F0 is Mode (7=FM, 1 = USB, likely same as in CI-V)
 
### VFOB (or unselected VFO maybe)
0x00FB is MSB for 4 bytes
0x00FC is Mode 
 
### Update on event messages captured

After this was written I have found bytes for Split/Duplex, Preamp, Attenuator, Mode, Filter, Datamode, an In-Menu flag, and identified message ID, Message ID attribute, spectrum messages and more. Many are now printed on the screen.  Importantly, some messages can change length, they can also change content. I have identified bytes to validate some key status packet content to week out the bad stuff for a now reliable monitoring o radio state.  That includes reading an init packet at radio startup.   If we startup up after the radio, we may not have frequency knowledge until a radio event causes a message to be sent.  Touching certain screen buttons, VFO knob, changing bands, many thigs cause a message to be sent and we can usually use that information.  We only really need frequency, POTT and split.

Probably more...
