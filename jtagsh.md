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

# Discovery Mode

This mode is used to discover what devices are present, and select one to operate on.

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

Selects the device identified by _index_ and enters device mode. This is the zero-based chain position shown in the leftmost column of ``ls`` output.

# Device mode

This mode is used to send commands to a single TAP on the scan chain, or select one of several debuggable devices attached to the TAP.

Unless otherwise specified, all address and length values are hexadecimal, with no leading 0x prefix.

## arm-readmem _address_

Reads a 32-bit word from _address_ and prints it. The default RAM MEM-AP (generally AHB, sometimes AXI) is used.

## arm-readreg _address_

Reads a 32-bit word from _address_ and prints it. The default debug MEM-AP (generally APB for Cortex-A devices and the system AHB bus for Cortex-M devices) is used.

## erase

Performs a bulk erase of the entire device. TODO: add confirmation message, support for sector erase, etc

## exit

Exits device mode and returns to discovery mode.

## info

Prints various information about the selected device. The available information depends on the device class or classes implemented by the particular device.

Example:
```
jtag/device1> info
 1: ST STM32F411E (128 KB SRAM, 512 KB flash, stepping 0)
    Device is programmable
        Device is configured
    Device has unique serial number (96 bits long)
        Die (95, 84), wafer 16, lot 36Q2382
    Device has security bits
        Device is not read locked (extremely high confidence)
```

## lock

Enables read protection.

If no lock bits are supported on the active TAP, ``lock`` will fail with an error.

If multiple levels of read protection are present, ``lock`` activates the lowest level. ``lock`` will never activate irreversible protection mechanisms such as a JTAG-disable fuse. Use the (FIXME) command for activating permanent lock features.

Note that many protection schemes are far more complex than a simple Boolean read-protect bit. Additional vendor-specific commands may be added to support these.

Many devices require a reset or power cycle before the read protection will take effect.

## ls

Prints a list of debuggable targets attached to the current TAP. ``ls`` will fail with an error message if the active TAP is not a debugger interface of some sort (such as an ARM JTAG-DP)

Example:

```
jtag/device0> ls
     Index Description                                       
         0 ARM Cortex-M4 rev 0 mod 0 stepping 0    
```

## program _filename_

Loads _filename_ and programs it to the current device.

The format of the file is device dependent. Some devices may support multiple firmware image formats (for example ELF, Intel HEX, or raw binary).

## select _target_

Selects a debug target identified by the given zero-based index (from the left column of ``ls`` output) and enters debug mode.

## unlock

Disables read protection, if it is enabled. If no supported read protection mechanism is active, or the device is not protected, ``unlock`` will fail with an error.

In most devices, this command will trigger a bulk erase of all Flash memory. Use with caution!

Many devices require a power cycle or reset after unlocking before the device will be fully accessible.

## xilinx-readreg _name_

Reads register _name_ from a Xilinx FPGA. 

Example usage: ``xilinx-readreg CONFIG_CRC``

## xilinx-status

Prints status about a Xilinx FPGA.

Example: TODO

# Debug mode

This mode is used to control a single CPU.

## debug-dumpmem _address_ _length_ _fname_

Reads _length_ bytes from address _address_ and writes to to _fname_ as a raw binary file.

## debug-fpb disable

Disables the FPB.

## debug-fpb enable

Enables the Cortex-M Flash Patch/Breakpoint Unit (FPB). If no FPB is present, this command and all other ``debug-fpb`` commands will fail with an error.

This command should generally be the first ``debug-fpb`` command issued.

## debug-fpb info

Prints information about the FPB.

```
jtag/device0/target0> debug-fpb info
Cortex-M4 Flash Patch/Breakpoint rev 2.0.0
    FPB disabled
    Remap supported
    Remap table is at 0x20000000
    6 code comparators
    2 literal comparators
13.183 ms
```

## debug-fpb remap _slot_ _address_ _opcode_

Writes _opcode_ to slot _slot_ of the FPB remap table, and instructs the FPB to remap execution of address _address_ to this location.

This command currently uses code comparators only, and does not support literal comparators.

## debug-fpb setbase _address_

Sets the remap table location of the FPB to _address_.

## debug-halt

Halts the CPU immediately, in preparation for single-stepping, examining registers, etc.

## debug-readmem _address_

Reads a single 32-bit word of memory from _address_.

Example: 
```
jtag/device0/target0> debug-readmem 40020c10
*0x40020c10 = 0x00007120
```

## debug-regs

Prints out CPU registers. In some devices, this command may return invalid data unless the CPU is halted. (TODO: is there a way to detect this and print an error instead?)

Example:

```
jtag/device0/target0> debug-regs
            R0: 0000000a
            R1: 0000000a
            R2: 40020c00
            R3: 000000f0
            R4: 0000000e
            R5: 00000000
            R6: 00000000
            R7: 00000000
            R8: 00000000
            R9: 00000000
           R10: 00000000
           R11: 00000000
           R12: 00000150
            SP: 20000c3c
            LR: 0800263b
         DBGRA: 080028b8
          xPSR: 21000000
           MSP: 20000c3c
           PSP: 00000000
          CTRL: 04000000
```
## debug-resume

Resumes normal execution.

## debug-writemem _address_ _value_

Writes a 32-bit value to the requested address.

## exit

Exits debug mode and returns to device mode.

## info

Prints (CPU-specific) information about the current CPU.

Example:

```
jtag/device0/target0> info
ARM Cortex-M4 rev 0 mod 0 stepping 0
    Cortex-M4 Flash Patch/Breakpoint rev 2.0.0
        FPB disabled
        Remap supported
        Remap table is at 0x20000000
        6 code comparators
        2 literal comparators
```
