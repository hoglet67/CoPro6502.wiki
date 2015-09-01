Welcome to the CoPro6502 wiki!

A family of designs for the Matchbox Co Pro for the BBC Micro.

For more details on the designs, see:

http://stardot.org.uk/forums/viewtopic.php?t=8852&f=44

For Jason's LX9 Hardware, see:

http://stardot.org.uk/forums/viewtopic.php?t=8932&f=8

## Branches
* master - this branch uses the Ed/Rich's original Tube code (with a few fixes). This relies on a SR-latch to implement the FIFO flag logic that spans the two clock domains. Some FPGAs (e.g. Spartan 6) do not have a native implementation of an SR-latch.
* **synctube - this branch uses replaces the FIFO flag logic with a more FPGA friendly synchronous design that only uses D-type registers.**
* tubeclken - this branch is parking some experimental code that is now obsolete.

**If building any of the Co Pro design, you should use the synctube branch.**

The intention is to merge the synctube branch back to master once sufficient feedback has been received from users, see:

http://www.stardot.org.uk/forums/viewtopic.php?f=3&t=9898

## Latest Xilinx firmware
The latest Xilinx firmware (built from the synctube branch) is:
LX9CoProCombined_20150901_1358_dmb.zip 

A binary build of the latest Xilinx firmware can be found here:
http://stardot.org.uk/forums/viewtopic.php?f=44&t=8852&p=120181#p120181

## Previous Xilinx firmware

The previous Xilinx firmware (built from the synctube branch) is:
LX9CoProCombined_20150819_1109_dmb.zip

A binary build of the previous Xilinx firmware can be found here:
http://stardot.org.uk/forums/viewtopic.php?f=44&t=8852&p=119297#p119297

## DIP Switch Settings

The above multi-boot firmware selects the CoPro design to boot as follows:

|  N | 1 2 3 4 |     |
|----|---------|-----|
|  0 | 0 0 0 0 | 4MHz 65C102 (512KB external RAM with paging extensions) |
|  1 | 0 0 0 1 | 8MHz Z80 ( 64KB external RAM) |
|  2 | 0 0 1 0 | 4MHz 6809 ( 64KB external RAM) |
|  3 | 0 0 1 1 | 16Mhz 80x86 (512KB external RAM) |
|  4 | 0 1 0 0 | BIST |
|  5 | 0 1 0 1 | Co Pro disabled |
|  6 | 0 1 1 0 | Co Pro disabled |
|  7 | 0 1 1 1 | 32MHz PDP-11 (62KB internal RAM, client version 0.21) |
|  8 | 1 0 0 0 | 32MHz 65C102 (64KB internal RAM, boot message shows speed) |
|  9 | 1 0 0 1 | 16MHz 65C102 (64KB internal RAM, boot message shows speed) |
| 10 | 1 0 1 0 | 8MHz 65C102 (64KB internal RAM, boot message shows speed) |
| 11 | 1 0 1 1 | 4MHz 65C102 (64KB internal RAM, boot message shows speed) |
| 12 | 1 1 0 0 | 112 MHz Z80 (64KB internal RAM, now using NextZ80 core) |
| 13 | 1 1 0 1 | 56 MHz Z80 (64KB internal RAM, now using NextZ80 core) |
| 14 | 1 1 1 0 | 32 MHz Z80 (64KB internal RAM, now using NextZ80 core) |
| 15 | 1 1 1 1 | 16 MHz Z80 (64KB internal RAM, now using NextZ80 core) |

Note about the above table:
- DIP switch (1) is furthest away from the tube connector
- DIP switch (4) is nearest the tube connector
- A "0" is generate when the DIP switch is ON (the corresponding input is connected by the switch to 0V)
- A "1" is generate when the DIP switch is OFF (the corresponding input pulled up to 3V3 through a resistor) 

There has been lots of confusion on the forum as to whether "0" is towards or away from the Xilinx. I think it's possible the DIP switch has not been mounted consistently. At least on my board, one side of the DIP switch is labelled "on"; that side corresponds to "0" in the above table.

## Switching Co Processors in Software

In version "LX9CoProCombined_20150901_1358_dmb", the ability to switch between Co Processors in was added, and disable the Co Processor was added.

To switch, use *FX 151,230,N (see above table) and then press Ctrl-Break.

If the DIP switches are changes on a running system, the Co Processor will be reconfigured on the next Break.
