jtagsh is an interactive shell for talking to a [[jtagd]] via TCP sockets.

The shell has various operating modes and the legal commands vary depending on the active mode.

When the shell starts up, it is in discovery mode.

# Command Line Arguments

## Logging

jtagsh uses liblogtools for printing debug and status messages. Please see the [logtools wiki page](https://github.com/azonenberg/logtools/wiki/Arguments) for the arguments used to configure logging verbosity.

## Server Connection

### --server

DNS hostname or IP address of the [[jtagd]] to connect to.

### --port

TCP port number of the [[jtagd]] to connect to.

# Discovery Mode Commands

This mode is used to discover what devices are present and select one to operate on.

## autodetect

Scans the JTAG chain to determine what TAPs are present. This command may be issued multiple times if the chain configuration has been modified (by hot-plugging hardware, changing JTAG mux settings, etc).

The ``quiet`` argument instructs the autodetection algorithm to be less intrusive with probing. This has a lower (but still nonzero) chance of accidentally modifying system behavior, triggering security lockdowns, etc.

``autodetect`` is almost always the first command executed in a ``jtagsh`` session.

## ls

Prints the known TAPs on the JTAG chain, as well as basic information about them.

Example:
```
jtag> ls
     Index  IR len    ID code  Description                                                  Device capabilities                               
         0       4   4ba00477  ARM JTAG-DP rev 11                                           debuggable                                        
         1       5   06431041  ST STM32F411E (128 KB SRAM, 512 KB flash, stepping 0)        programmable, lockable, serial numbered, MCU      

NOTE: Capabilities listed are based on ID code scan only, and may be restricted by device security bits.
```

## select _index_

Selects the device identified by _index_. This is the zero-based chain position shown in the leftmost column of ``ls`` output.