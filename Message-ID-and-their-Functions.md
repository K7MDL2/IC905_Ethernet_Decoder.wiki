
With TCP905v2.py I have changed from packet length-based processing to using what I believe are the message IDs.

I created a list of all message IDs I have observed.  Once on the list, a message ID that matches an item in the list is routed to a function for processing.  

There are 2 special functions, unhandled() and dump().

Unhandled() does nothing.   It is used to gracefully handle known messages that we either do not need, want, or know how to deal with.  There is no output or action when one arrives.

dump()simply dumps out the payload contents using hexdump().  This makes it easy to select known message IDs for inspection while the program continues processing other messages normally.

If a message arrives and is not in the list, then it routes to the default case and will print on screen an alert message.  You would then add the message ID to the list and likely assign it to unhandled function until we later know what it does.   Ideally I would store this to a SD card file.  Someday maybe.  The message on screen looks like this today:

Unknown message, ID =  0xa4020   Length =  684

Here is the message list as of 5 Feb 2025.  This is straight out of the code you can always find the latest there.  here we might use space to comment on the details more.

    #0xYY: dump,  # example of a message routed to hex dump function for investigation
    0x10: unhandled,
    0x14: unhandled,
    0x18: case_x18,   # preamp and atten, likely more
    0x1c: unhandled,
    0x20: unhandled,
    0x24: unhandled,
    0x28: unhandled,
    0x2c: unhandled,
    0x30: unhandled, # 0x3003 is NMEA data
    0x34: unhandled,
    0x3c: unhandled,
    0x40: unhandled,
    0x48: unhandled,
    0x4c: unhandled,
    0x50: unhandled,
    0x54: unhandled,
    0x58: unhandled,
    0x5c: unhandled,
    0x60: unhandled,
    0x64: unhandled,
    0x68: unhandled,
    0x90: unhandled,
    0xb4: unhandled,
    0xb8: unhandled,
    0xbc: unhandled,
    0xc0: unhandled,
    0xc4: unhandled,
    0xc8: unhandled,
    0xcc: unhandled,
    0xd0: unhandled,
    0xd4: case_xD4,   # Split
    0xd8: frequency,  # D8 00 - comes in 2 lengths, one short and one with NMEA data added on.
    0xdc: unhandled,
    0xe0: unhandled,
    0xe4: unhandled,
    0xe8: ptt,        # e8 00 tx/rx changover trigger, e801 normal RX or TX state.  PTT is last byte but may be in others also. Byte 0xef is PTT state
    0xf0: unhandled,  # fc 00 heartbeat message during TX
    0xf4: unhandled,
    0xf8: unhandled,  # f8 00 shows up periodically in middle of fc00 TX streams
    0xfc: TX_on,
