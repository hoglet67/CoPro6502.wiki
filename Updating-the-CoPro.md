The HDL plus other assets is held on a Flash chip on the board.
Do you have a 6 pin right-angle JTAG header on your Co Pro? If not, you'll need to add one.

With the Xilinx Programmer was a cable that allows the connections to be made individually. I use this cable.

The order is:
- 0V (Orange wire) (nearest to board edge)
- 3V3 (Red wire)
- TDO (White wire)
- TMS (Green wire)
- TCK (Yellow wire)
- TDI (Blue wire) (nearest to the Xilinx chip)

Please double check the connections, are correct, especially the 0V and 3V3. 