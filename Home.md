Welcome to the CoPro6502 wiki!

A family of designs for the Matchbox Co Pro for the BBC Micro.

For more details on the designs, see:

http://stardot.org.uk/forums/viewtopic.php?t=8852&f=44

For Jason's [LX9 Hardware](https://github.com/hoglet67/CoPro6502/wiki/Matchbox-LX9), see:

http://stardot.org.uk/forums/viewtopic.php?t=8932&f=8
and
http://www.xeropage.co.uk/shop/index.php?id_product=13&controller=product

User Survey:

http://www.stardot.org.uk/forums/viewtopic.php?f=3&t=9898

## Branches
* master - this is now the current branch again as of 15/11/2015**.
* synctube - this branch started 14/02/2015 and was merged back to master 15/11/2015 and is now obsolete. It was where we did the work to move from Ed/Rich's original Tube code (with a few fixes) to the new fully synchronous Tube design. The issue with the old code was that it relied on SR-latches to implement the FIFO flag logic that spaned the two clock domains. Some FPGAs (e.g. Spartan 6) do not have a native implementation of an SR-latch. The synctube work replaces the FIFO flag logic with a more FPGA friendly synchronous design that only uses D-type registers.
* tubeclken - this branch is parking some experimental code that is now obsolete.

**If building any of the Co Pro designs, you should use the master branch.

## Latest Xilinx firmware
The latest Xilinx firmware (built from the master branch) is:
[LX9CoProCombined_20151215_1004_dmb.zip](http://www.stardot.org.uk/forums/download/file.php?id=20312)

The is the point in the stardot thread where the latest firmware was released:
http://www.stardot.org.uk/forums/viewtopic.php?f=44&t=8852&start=990#p127604

## DIP Switch Settings

The above multi-boot firmware selects the CoPro design to boot as follows:

|  N | 1 2 3 4 |     |
|----|---------|-----|
|  0 | 0 0 0 0 | 4MHz 65C102 (512KB external RAM with paging extensions) |
|  1 | 0 0 0 1 | 8MHz Z80 ( 64KB external RAM, client version 1.21) |
|  2 | 0 0 1 0 | 4MHz 6809 ( 64KB external RAM, client version 0.50) |
|  3 | 0 0 1 1 | 16Mhz 80x86 (512KB external RAM, client version 1.01) |
|  4 | 0 1 0 0 | BIST |
|  5 | 0 1 0 1 | 8MHz 68000 Co Pro (512KB external RAM) |
|  6 | 0 1 1 0 | Null Co Pro |
|  7 | 0 1 1 1 | 32MHz PDP-11 (62KB internal RAM, client version 0.50) |
|  8 | 1 0 0 0 | 32MHz 65C102 (64KB internal RAM, boot message shows speed) |
|  9 | 1 0 0 1 | 16MHz 65C102 (64KB internal RAM, boot message shows speed) |
| 10 | 1 0 1 0 | 8MHz 65C102 (64KB internal RAM, boot message shows speed) |
| 11 | 1 0 1 1 | 4MHz 65C102 (64KB internal RAM, boot message shows speed) |
| 12 | 1 1 0 0 | 112 MHz Z80 (64KB internal RAM, using NextZ80 core) |
| 13 | 1 1 0 1 | 56 MHz Z80 (64KB internal RAM, using NextZ80 core) |
| 14 | 1 1 1 0 | 32 MHz Z80 (64KB internal RAM, using NextZ80 core) |
| 15 | 1 1 1 1 | 16 MHz Z80 (64KB internal RAM, using NextZ80 core) |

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