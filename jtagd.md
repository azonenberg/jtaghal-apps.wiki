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

    Interface 1: Digilent Adept USB Device B
        Serial number:  210279760222B
        User ID:        210279760222B
        Default clock:  10.00 MHz
```

The ``--list`` output will show, for each supported libjtaghal cable API, what adapters are present. Note that (as in the example above) some adapters may be supported by more than one API, and thus show up multiple times.

Make a note of the serial number and API for each device; this information is necessary when launching jtagd in server mode.

# Command line arguments

## Logging

## Device selection

### --api

This (required) argument is used to specify which API the JTAG adapter uses. Legal values are ``digilent`` (for integrated programmers on Digilent development boards) and ``ftdi`` (for FTDI MPSSE based adapters).

### --serial

This (required) argument specifies the serial number of the JTAG adapter to use. Example: ``--serial 210279760222A``

For the FTDI API, if the device is based on a chipset with multiple channels (for example FT2232H), append ``A`` to the serial number to select the first channel, a ``B`` to select the second, and so on.

## Network configuration

### --port

Specifies the TCP port for the server to listen on. Example: ``--port 50100``

If unspecified, or left at zero, the server will pick a random free TCP port. The port number is printed to stdout and written to a file called ``jtagd-port.txt`` in the current directory.

## Miscellaneous

### --help

Prints a help message and exits.

### --list

Prints a list of supported adapters and exits. (See the "usage" section above).

# Protocol

The current TCP stream uses a custom binary protocol. The longer term plan is to replace it with protobufs, so there are no plans to write any significant documentation on the legacy protocol.