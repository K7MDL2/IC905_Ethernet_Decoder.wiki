PTT events are found in the last byte of 306byte long messages which are issued for PTT and a number of other controls like RF Power. I have listed some that I have found below.

I have a Pi4B connected to a mirrored port on a managed switch to read-only monitor the comms between the RF unit and controller.  I use the tcpdump command and alter the filters as needed.  

Here it is looking for port 50004 messages that are 306 bytes long and then filtering it further with grep to show only the last line of data in the packet.  I pipe the output to a Python program to further process and then eventually 
 activate GPIO for each PTT or Band change.

    sudo tcpdump -n -l -i eth0 -A -x dst port 50004 and length == 306 | grep --line-buffered "0x0120:" | stdbuf -oL strings -n10

------------------

These events generate 306 byte long messages. There may be more. I have not tried all the controls yet.

### PTT
0x0123 (last byte)
TX = 01
RX = 00
 
### RF Power
0x0120 and 0x0049 - change with RF Power for a range of 00 to FF.  
0x0044 changes with other values.  If TX Limit is hit then there are no 306 byte messages issued.  Did not check for other sizes yet.
 
### Compression
0x0121 (and another byte) changes with Compression. This byte matches the displayed compression level on the screen. The other byte(s) do not.
 
### VFOA (or maybe selected VFO)
0x00EF is MSB for 4 bytes
0x00F0 is Mode (7=FM, 1 = USB, likely same as in CI-V)
 
### VFOB (or unselected VFO maybe)
0x00FB is MSB for 4 bytes
0x00FC is Mode 
 
Probably more...
