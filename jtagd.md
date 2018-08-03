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

jtagd uses liblogtools for printing debug and status messages. All of the arguments in this section are standard logtools arguments.

There are five possible verbosity levels: error, warning, notice, verbose, and debug. The default level is "notice".

### -q, --quiet

Decreases logging level. Can be specified once to reduce log level to "warnings", or twice to reduce log level to "errors only". Errors cannot be hidden.

### --verbose

Increases logging level to "verbose".

### --debug

Increases logging level to "debug".

### -l, --logfile _filename_

Records a copy of all log messages to _filename_.

### -L, --logfile-lines _filename_

Same as --logfile, but output is line buffered.

### --trace _class_

Enables extremely verbose debug trace output for _class_. Requires ``--debug``.

Example: ``--debug --trace ARMDebugMemAccessPort``.

### --stdout-only

Makes all console logging go to stdout, regardless of severity. (By default, error/warning messages go to stderr while notice/verbose/debug/trace messages go to stdout).

## Device selection

### --api

This (required) argument is used to specify which API the JTAG adapter uses. Legal values are ``digilent`` (for integrated programmers on Digilent development boards) and ``ftdi`` (for FTDI MPSSE based adapters).

### --serial

This (required) argument specifies the serial number of the JTAG adapter to use. Example: ``--serial 210279760222A``

For the FTDI API, if the device is based on a chipset with multiple channels (for example FT2232H), append ``A`` to the serial number to select the first channel, a ``B`` to select the second, and so on.

Note that some poorly designed FTDI adapters do not have a serial number EEPROM, or did not program it. Pass an empty string as the serial number to select these devices (``--serial ""`` if only one channel, or ``--serial A`` to select the first channel of a multichannel device, etc). If multiple FTDI adapters with no serial number are present, which one jtagd connects to is undefined.

### --ftdi_layout

This argument specifies the pin configuration for adapters based on the FTDI chipset. It is required when passing ``--api ftdi`` and is ignored for other APIs.

Legal values:

* ``jtagkey`` (GPIOL0 is active-low output enable, GPIOH0 is (unimplemented) TRST_N, GPIOH2 is (unimplemented) active-low output enable for TRST_N)

  Example devices: Amontec JTAGkey, Bus Blaster with jtagkey-compatible buffer

* ``hs1`` (GPIOL3 is active-high output enable)

  Example devices: Digilent JTAG-HS1, Digilent JTAG-SMT2, azonenberg usb-jtag-mini

## Network configuration

### --port

Specifies the TCP port for the server to listen on. Example: ``--port 50100``

If unspecified, or left at zero, the server will pick a random free TCP port. The port number is printed to stdout and written to a file called ``jtagd-port.txt`` in the current directory.

## Miscellaneous

### --help

Prints a help message and exits.

### --list

Prints a list of supported adapters and exits. (See the "usage" section above).

# Common problems

If ``jtagd --list`` gives permission errors, chown the /dev/bus/usb files for your JTAG adapter to be read/write for your user. It may be helpful to create a udev rule to do this automatically.

If an FTDI adapter cannot be opened or does not show up in the list, try running ``rmmod ftdi_sio`` to disconnect the default USB-UART driver so that libusb can connect to it.

# Protocol

The current TCP stream uses a custom binary protocol. The longer term plan is to replace it with protobufs, so there are no plans to write any significant documentation on the legacy protocol.