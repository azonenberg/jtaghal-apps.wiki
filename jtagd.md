jtagd is a bridge from a JTAG adapter to TCP sockets.

A minimal system consists of a single jtagd connected to a single JTAG adapter, with client applications ([[jtagsh]], [[jtagclient]], or custom end user code) connecting to the jtagd. Larger systems may have many jtagd instances running on different ports, connecting to many JTAG adapters.

# Usage

To discover what JTAG adapters are present on a system, run `jtagd --list`.

Example output:
```
JTAG server daemon [git rev TODO] by Andrew D. Zonenberg.

License: 3-clause ("new" or "modified") BSD.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Digilent API version: 2.12.3
    Enumerating interfaces... 1 found
    Interface 0: Zybo
        Serial number:  SN:210279760222
        User ID:        Zybo
        Default clock:  10.00 MHz

FTDI API version: libftd2xx 1.1.8
    Enumerating interfaces... 2 found
    Interface 0: Digilent Adept USB Device A
        Serial number:  210279760222A
        User ID:        210279760222A
        Default clock:  10.00 MHz
```

# Command line arguments



# Protocol

The current TCP stream uses a custom binary protocol. The longer term plan is to replace it with protobufs, so there are no plans to write any significant documentation on the legacy protocol.