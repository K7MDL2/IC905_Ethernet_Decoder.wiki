
With TCP905v2.py I have changed from packet length-based processing to using what I believe are the message IDs.

I created a list of all message IDs I have observed.  Once on the list, a message ID that matches an item in the list is routed to a function for processing.  

There are 2 special functions, unhandled() and dump().   

Unhandled() does nothing.   It is used to gracefully handle known messages that we either do not need, want, or know how to deal with.  There is no output or action when one arrives.

dump()simply dumps out the payload contents using hexdump().  This makes it easy to select known message IDs for inspection while the program continues processing other messages normally.

Then there are a limited number of operational functions to extract frequency and other radio status like mode or PTT.

If a message arrives and is not in the list, then it routes to the default case and will print on screen an alert message with the ID info.  You can then add the message ID to the list and likely assign it to unhandled function until we later know what it does.  At this point we can really ignore any unknown messages but for now, I am still looking at new ones to discover any hidden treasure.  Ideally, I would store this in an SD card file.  Someday maybe.  The message on screen looks like this today:

"Unknown message, ID = 0xa4020  Length = 684"

Here is the message list as of 7 Feb 2025.  This is pretty complete and straight out of the code.  You can always find the latest list in the code.   Before this list is called, the payload 2nd and 3rd bytes are combined to form the ID.

    # This is a list of observed message IDs.  
    # Turn on print in the switch_case() method to see all IDs routed through to this list
    # unhandled does nothing, squelches the known messages so we can see unknown messages easier
    # Replace any of these with dump() to do a hexdump and help identify what it does.
    # Lower the packet length filter size and you will see many more. Seems like they can be ignored.
    
    def switch(self, ID):
        match ID:
            #case 0xYY: dump,  # example of a message routed to hex dump function for investigation
            # These are IDs I have examined and a few are (reasonably) known.
            # A lot are marked with NMEA in the payload.. IT seems way too much to be intentional
            # I would make a guess that parts of these payloads are not used and have buffer 
            #    data left over from earlier and different packets.
            case 0x0000: self.unhandled(),  # 0x00 00 - 260 bytes  2nd message at startup
            case 0x0001: self.unhandled(),  # 0x00 01 - 264 bytes in DV mode next to 04 packets spectrum likely
            case 0x0002: self.unhandled(),  # 0x00 02 - 520 bytes on 2M SSB
            case 0x0401: self.unhandled(),  # 0x04 01 - 268 byte in DV mode, was all zeros
            case 0x0403: self.unhandled(),  # 0x04 03 - 780 byte in DV mode, was all zeros
            case 0x0801: self.mode(),       # 0x08 01 - 272 byte payload, show up on mode change around DV mode has freq, mode, filt all 
            case 0x0802: self.dump(),       # 0x08 02 - 528 byte was on 2M CW
            case 0x0803: self.unhandled(),  # 0x08 03 - 784 byte spectrum       on 2M and other bands SSB
            #case 0x0b: self.dump(),        # 0x0b xx - ??
            case 0x0c00: self.dump(),#self.mode(),  # 0x0c 00 - ?? byte unknown data, not freq, lots of them saw at satartup while in DV/FM mode
            case 0x0c01: self.unhandled(),  # 0x0c 01 - 276 byte on 23cm FM all 0s
            case 0x1001: self.unhandled(),  # 0x10 01 - 280 byte was on 2M CW
            case 0x1003: self.unhandled(),  # 0x10 03 - 792 byte spectrum maybe
            case 0x1401: self.unhandled(),  # 0x14 01 - 284 byte spectrum maybe
            case 0x1403: self.unhandled(),  # 0x14 03 - 796 byte unknown data, not freq, lots of them
            case 0x1800: self.unhandled(),  # 0x18 00 - 32 bytes continuous  unknown data
            
            # this usually has good data but on 23cm FM at least once it was all zeros
            case 0x1801: self.case_x18(),self.frequency(),   # 0x18-01 - 288 bytes for band chg, preamp, atten, likely more
            #  1801 on 5G afer PTT got a string of these but the data was half 0s and half NEA type data, not the usual radio settings data -  Is this G onlybehavior?
            case 0x1802: self.dump(),  # 0x18 02 - 544 bytes on 2M SSB
            case 0x1803: self.unhandled(),  # 0x18 03 - 800 bytes lots of 0s adn some GPS near end.  Surrounded by 30, 40, a d0, then 54 an 64 IDs. Was in DV/FM
            case 0x1c00: self.unhandled(),  # 0x1c 00 - 0x23 bytes NMEA has oocasional $GPGGA, slows or stops when squelch is open on good signal
            case 0x1c01: self.unhandled(),  # 0x1c 01 - 292 bytes was on 23cm FM
            case 0x1c03: self.unhandled(),  # 0x1c 03 - 804 bytes was on 2M CW
            case 0x2001: self.unhandled(),  # 0x20 01 - 296 bytes was on 23cm FM all 0s
            case 0x2002: self.unhandled(),  # 0x20 02 - 552 bytes was on 2N CW
            case 0x2003: self.unhandled(),  # 0x20 03 - 808 bytes was on 2N CW
            case 0x2400: self.unhandled(),  # 0x24 00 - 88 bytes NMEA data, slow intermittent
            case 0x2401: self.mode(),       # 0x24 01 - 300 bytes  get on filter change.  Has freq, mode, filt etc
            case 0x2403: self.dump(),       # 0x24 03 - 812 bytes on 2M SSB
            case 0x2801: self.mode(),       # 0x28 01 - 304 bytes  get on filter change in SSB mode, mode changes to RTTY,  has freq, mode and all.
            case 0x2802: self.dump(),       # 0x28 02 - 560 bytes  on 2M SSB
            case 0x2803: self.unhandled(),  # 0x28 03 - 816 bytes  was n 5G FM doing PTT 
            case 0x2c00: self.unhandled()   # 0x2c 00 - 52 bytes follows PTT.  unknown data  NMEA during RX. 
            
            # this usually has good data but on 2M and 23cm FM at least once it was all zeros
            case 0x2c01: self.mode(),self.frequency(), # 0x2c 01 - 308 bytes get on mode change, has frequency data in it both vfos
            
            case 0x2c03: self.unhandled()   # 0x2c 03 - ?? bytes was in 2M FM got invalid Mode Filt, DataM values
            case 0x3001: self.unhandled(),  # 0x30 01 - 312 bytes NMEA data
            case 0x3002: self.unhandled(),  # 0x30 02 - 568 bytes was on 2M CW
            case 0x3003: self.unhandled(),  # 0x30 03 - NMEA data
            case 0x3400: self.unhandled(),  # 0x34 00 - 0x13 bytes $GNZDA NMEA data, usually 0s
            case 0x3401: self.unhandled(),  # 0x34 01 - 316 bytes was on 23cm FM
            case 0x3402: self.unhandled(),  # 0x34 02 - 572 bytes was on 2M CW
            case 0x3403: self.unhandled(),  # 0x34 03 - 828 bytes 70cm FM spectrum likely
            case 0x3800: self.unhandled(),  # 0x38 00 - 64 bytes NMEA data,like $GNZDA  mostly 0s, msg rate speeds up in TX
            case 0x3801: self.unhandled(),  # 0x38 01 - 320 bytes was on 23cm FM
            case 0x3802: self.unhandled(),  # 0x38 02 - 576 bytes was on 2M CW
            case 0x3c00: self.unhandled(),  # 0x3c 00 - 68 bytes NMEA, $GPGGA, $GNZDA, $GLGSV  Fast rate during TX
            case 0x3c02: self.unhandled(),  # 0x3c 02 - 580 bytes was on 2M CW
            case 0x3c03: self.unhandled(),  # 0x3c 03 - 836 bytes on 70cm FM spectrum likley
            case 0x4000: self.unhandled(),  # 0x40 00 - 72 bytes NMEA data. On PTT and on band change
            case 0x4001: self.unhandled(),  # 0x40 01 - 328 bytes was on 23cm FM
            case 0x4003: self.unhandled(),  # 0x40 03 - 840 bytes 70cm FM spectrum likely
            case 0x4400: self.unhandled(),  # 0x44 00 - 0x4b bytes NMEA data shows on startup of radio
            case 0x4401: self.unhandled(),  # 0x44 01 - 332 bytes was on 23cm FM
            case 0x4402: self.unhandled(),  # 0x44 02 - 332 bytes was on 2M CW
            case 0x4403: self.unhandled(),  # 0x44 03 - 844 bytes Looks like spectrum data, was in RTTY switched to AM and 23cm to RTTY could be initial screen draw as happens on band change
            case 0x4801: self.unhandled(),  # 0x48 01 - 336 bytes  FM and DV mode on 2.3G  all 0s
            case 0x4802: self.unhandled(),  # 0x48 02 - 584 bytes  on 2M CW
            case 0x4803: self.unhandled(),  # 0x48 03 - 848 bytes  Unknkown, was in FM and DV\FM, issued on switch from DV to SSB and back to DV
            case 0x4c01: self.unhandled(),  # 0x4c 01 - 356 bytes was in DV/FM all 0s   Spectrum in AM mode  Can visualize teh APRS bursts in the middle of the data range.
                                            #  when spectrum ref is lowered, data becomes 0s and then stops.  Only strong sugs burst packets
            case 0x4c02: self.unhandled(),  # 0x4c 02 - 596 bytes  USB 2.4G  all zero quiet band
            case 0x4c03: self.unhandled(),  # 0x4c 03 - 852 bytes  DV\FM, likely spectrum
            case 0x5000: self.unhandled(),  # 0x50 00 - 88 bytes NMEA data
            case 0x5001: self.unhandled(),  # 0x50 01 - 344 bytes Showed up in DD mode on 2G, also on 2M SSb a0s
            case 0x5003: self.unhandled(),  # 0x50 03 - 856 bytes 1 time on TX start, lots of 0 ending with NMEA data
            case 0x5401: self.unhandled(),  # 0x54 01 - 348 bytes NMEA data in DV/FM mode
            case 0x5402: self.unhandled(),  # 0x54 02 - 604 bytes spectrum likely 70cm FM
            case 0x5801: self.unhandled()   # 0x58 01 - 352 bytes was in FM on 5GHz and 2M jsut spectrum or similar
            case 0x5802: self.unhandled(),  # 0x58 02 - 608 bytes was in FM and SSB spectrum likely
            case 0x5c01: self.unhandled(),  # 0x5c 01 - 356 bytes was in DV/FM all 0s
            case 0x5c02: self.unhandled(),  # 0x5c 02 - 612 bytes in AM mode, looks like spectrum  also  on 70cm FM
            case 0x6000: self.unhandled(),  # 0x60 00 - 104 bytes NMEA data
            case 0x6001: self.unhandled(),  # 0x60 01 - 360 bytes was on 23cm FM
            case 0x6002: self.unhandled(),  # 0x60 02 - 616 bytes spectrum likely on 70cm FM
            case 0x6400: self.unhandled(),  # 0x64 00 - 108 bytes NMEA data
            case 0x6401: self.unhandled(),  # 0x64 01 - 364 bytes NMEA data - burst of packets
            case 0x6402: self.unhandled(),  # 0x64 02 - 620 bytes NMEA data - burst of packets
            case 0x6800: self.unhandled(),  # 0x68 00 - 112 bytes NMEA data.Zeros in DV/FM
            case 0x6801: self.unhandled(),  # 0x68 01 - 220 bytes was on 23cm FM
            case 0x6802: self.unhandled(),  # 0x68 02 - 624 bytes ?? 
            case 0x6c00: self.unhandled(),  # 0x6c 00 - 116 bytes NMEA data
            case 0x6c01: self.unhandled(),  # 0x6c 01 - 372 bytes was on 23cm FM
            case 0x7000: self.unhandled(),  # 0x70 00 - 120 bytes NMEA on RX, 0s on TX
            case 0x7001: self.unhandled(),  # 0x70 01 - 376 bytes Was on 23cm FM
            case 0x7400: self.dump(),       # 0x74 00 - 124 bytes ??
            case 0x7401: self.unhandled(),  # 0x74 01 - 380 bytes All 0s
            case 0x7402: self.unhandled(),  # 0x74 02 - 636 bytes On 2M CW
            case 0x7800: self.unhandled(),  # 0x78 00 - 128 bytes NMEA data 
            case 0x7801: self.unhandled(),  # 0x78 01 - 120 bytes NMEA on RX, 0s on TX
            case 0x7c00: self.unhandled(),  # 0x7c 00 - 132 bytes NMEA data
            case 0x7c01: self.unhandled(),  # 0x7c 01 - 388 bytes was on 23cm FM
            case 0x8000: self.unhandled(),  # 0x80 00 - NMEA data
            case 0x8001: self.unhandled(),  # 0x80 01 - 392 bytes was on 23cm FM
            case 0x8002: self.unhandled(),  # 0x80 02 - 648 bytes was on 70cm changing modes
            #case 0x84: self.dump(),       # 0x84 xx - ?? bytes ??
            case 0x8800: self.unhandled(),  # 0x88 00 - 144 bytes mostly 0s
            case 0x8801: self.unhandled(),  # 0x88 01 - 400 bytes was on 23cm FM
            case 0x8c01: self.unhandled(),  # 0x8c 01 - 404 bytes was on 23cm FM all 0s
            case 0x8c02: self.dump(),       # 0x8c 02 - 660 bytes spectrum maybe
            case 0x9001: self.unhandled(),  # 0x90 01 - 408 bytes spectrum on 2.4G
            case 0x9401: self.unhandled(),  # 0x94 01 - 412 bytes Looks like spectrum on 2.4G SSB
            case 0x9402: self.unhandled(),  # 0x94 02 - 668 bytes Looks like spectrum
            case 0x9801: self.unhandled(),  # 0x98 01 - 416 bytes on 23cm FM mostly 0s
            case 0x9802: self.unhandled(),  # 0x98 02 - 672 bytes spectrum while in 2M FM quiet band
            case 0x9c00: self.unhandled(),  # 0x9c 00 - 164 bytes saw in DV/FM. nearly all zeros,  rare message.  
            case 0x9c01: self.unhandled(),  # 0x9c 01 - 420 bytes was on 23cm FM 
            case 0xa000: self.unhandled(),  # 0xa0 00 - 168 bytes was on 23cm FM
            case 0xa002: self.unhandled(),  # 0xa0 02 - 680 bytes Spectrum likely in AM 
            case 0xa400: self.unhandled(),  # 0xa4 00 - 172 bytes shows in DV/FM mode. Looks like GPS data.  Codl just be gps mixed in
            case 0xa401: self.unhandled(),  # 0xa4 01 - 428 bytes shows in DV/FM mode. All 0s 
            case 0xa406: self.unhandled(),  # 0xa4 06 - 1448 bytes go in 2M at radio startup - first message maybe has startup stuff we need
            case 0xa800: self.time_sync(),  # 0xa8 00 - 176 bytes Date and time from the GPS.
            case 0xa801: self.unhandled(),  # 0xa8 01 - 488 and 432 bytes shows in DV/FM when ref level raised and APRS signal and on 2.4G
            case 0xa802: self.unhandled(),  # 0xa8 02 - 688 and 432 bytes shows in DV/FM when ref level r
            case 0xa803: self.frequency(),  # 0xa8 03 - 944 bytes shows in FM afer a radio restart  3rd startup message
            case 0xac00: self.unhandled(),  # 0xac 00 - 180 bytes All 0s
            case 0xac01: self.unhandled(),  # 0xac 01 - 436 bytes on 2M USB
            case 0xac02: self.dump(),       # 0xac 02 - 692 bytes 2M FM spectrum likely
            case 0xb000: self.unhandled(),  # 0xbo 00 - 184 bytes was on 23cm FM
            case 0xb001: self.unhandled(),  # 0xbo 01 - 440 bytes was on 23cm FM
            case 0xb002: self.unhandled(),  # 0xbo 02 - 696 bytes on 5G FM/ or DV 
            case 0xb003: self.unhandled(),  # 0xbo 03 - 952 bytes shows on radio startup, mostly zero filled
            case 0xb400: self.unhandled(),  # 0xb4 00 - 188 bytes  was on 2M CW all 0s
            case 0xb401: self.unhandled(),  # 0xb4 01 - 444 bytes was pon 23cm Al l0s
            case 0xb402: self.unhandled(),  # 0xb4 02 - 700 bytes  spectrum maybe on 2M FM after startup
            case 0xb403: self.unhandled(),  # 0xb4 03 - 956 bytes  spectrum maybe on 2M FM after startup - 5th startup msg
            case 0xb800: self.unhandled(),  # 0xb8 00 - 192 bytes  On 2M SSB
            case 0xb801: self.unhandled(),  # 0xb8 01 - 448 bytes  2.4G band SSB all zeros quiet band, same for 23cm FM
            case 0xb802: self.unhandled(),  # 0xb8 02 - 704 bytes  spectrum likely
            case 0xbc00: self.unhandled(),  # 0xbc 00 - 196 bytes  was on 2M CW
            case 0xbc01: self.unhandled(),  # 0xbc 01 - 452 bytes  was on 23cm FM all zeros
            case 0xc000: self.unhandled(),  # 0xc0 00 - 200 bytes  was on 23cm FM
            case 0xc001: self.unhandled(),  # 0xc0 01 - 488 bytes  was in DV/FM msotly 0s nmea data
            case 0xc002: self.unhandled(),  # 0xc0 02 - xx bytes  was in DV/FM msotly 0s nmea data
            case 0xc003: self.unhandled(),  # 0xc0 02 - 788 bytes  was on 2M CW
            case 0xc400: self.unhandled(),  # 0xc4 00 - 204 bytes  RTTY spectrum/GPS maybe
            case 0xc401: self.unhandled(),  # 0xc4 01 - 460 bytes  On 2M SB
            case 0xc402: self.unhandled(),  # 0xc4 02 - 716 bytes  was in DV/FM mostl;y 0s, some nmea
            case 0xc800: self.unhandled(),  # 0xc8 00 - 208 bytes  RTTY on 23cm spectrum maybe
            case 0xc801: self.unhandled(),  # 0xc8 01 - 464 bytes  was in DV/FM mosty all zeros, maybe spectrum
            case 0xcc00: self.unhandled(),       # 0xcc 00 - 212 bytes  was on 23cm FM all 0s mostly
            case 0xcc01: self.unhandled(),  # 0xcc 01 - 468 bytes  was on 23cm FM all 0s mostly
            case 0xcc02: self.unhandled(),  # 0xcc 02 - 724 bytes  2M FM  spectrum
            case 0xd000: self.unhandled(),  # 0xd0 00 - 216 bytes ???PTT start event???, freq at 0xb8 for current VFO.  Works on simplex, duplex, no split, no VFOb data
            case 0xd001: self.unhandled(),  # 0xd0 01 - 472 bytes 5G DD mode   all 0s
            case 0xd400: self.case_xD4(),   # 0xd4 00 - 220 bytes get Split msg on d4-00 has frequency but this is short msg
            case 0xd401: self.unhandled(),  # 0xd4 01 - 476 bytes Mostly zeros, came after a PTT event
            case 0xd402: self.unhandled(),  # 0xd4 02 - 732 bytes Mostly zeros on 70cm switching FM to SSB folowing d400 mode change
            case 0xd800: self.frequency(),  # 0xd8 00 - 224 bytes data for freq, mode and more
            case 0xd801: self.unhandled(),  # 0xd8 01 - 480 bytes All zeros on 23cm FM
            case 0xdc00: self.unhandled(),  # 0xdc 00 - 228 bytes rarely shows, has NMEA data in it showed when ref level raised on 2.4G
            case 0xdc01: self.unhandled(),  # 0xdc 01 - 484 bytes was on 2M FM
            case 0xe000: self.unhandled(),  # 0xe0 00 - 232 bytes was on 23cm FM
            case 0xe001: self.unhandled(),  # 0xe0 01 - 488 bytes in FM spectrum on band change to 23cm
            case 0xe002: self.unhandled(),  # 0xe0 02 - 744 bytes in DV/FM spectgrum+GPS data - 4th startup message
            case 0xe400: self.unhandled(),  # 0xe4 00 - 236 bytes was on 23cm FM
            case 0xe401: self.unhandled(),  # 0xe4 01 - 492 bytes shows when activity on spectrum was in DV
            case 0xe402: self.unhandled(),  # 0xe4 02 - 748 bytes was on 2M CW
            case 0xe800: self.ptt(),        # 0xe8 00 - ?? bytes tx/rx changover trigger, e801 normal RX or TX state.  PTT is last byte but may be in others also. Byte 0xef is PTT state
            case 0xe801: self.unhandled(),  # 0xe8 01   ?? bytes is spectrum data on RX when enabled 0
            case 0xe802: self.unhandled(),  # 0xe8 02   752 bytes was on 2.4G FM
            case 0xec00: self.frequency(),  # 0xec 00 - 244 bytes occurs on data-mode (digital mode) change
            case 0xec02: self.unhandled(),  # 0xec 02 - 0x133 bytes filled with zeros and blocks of gps data
            # the 04, 54, 64 f4, fc ID showed up when there was a signal in DV/FM listeing to packet.  Filled with 0s.  WIl lalso show up when a signal is off freq
            case 0xf000: self.unhandled(),  # 0xf0 00 - 248 bytes was in DV mode. Looks like spectrum.  had squelch on in FM
            case 0xf001: self.unhandled(),  # 0xf0 01 - 504 bytes was in DV mode. Looks like spectrum.  had squelch on in FM
            case 0xf002: self.unhandled(),  # 0xf0 02 - ??bytes was in DV mode.
            case 0xf400: self.unhandled(),  # 0xf4 00 - 252 bytes NMEA data shows up when a large signal was on teh spectgrum and the ref line was < 0 which squelces f4 02 in DV mode.
            case 0xf402: self.unhandled(),  # 0xf4 02 - 764 bytes NMEA data at end, looks like spectrum in DV mode.  Stops when ref line <0
            case 0xf800: self.unhandled(),  # 0xf8 00 - 255 bytes shows up periodically in middle of TX streams and other times
            case 0xf801: self.unhandled(),  # 0xf8 01 - 512 bytes was on 2M CW
            case 0xfc00: self.unhandled(),  # 0xfc 00 - 260 bytes Looks like spectrum/NMEA data.  Saw in many palces, during TX, in FM to SSB transition, DV/FM            
            
            case _: self.case_default()   # anything we have not seen yet comes to here
