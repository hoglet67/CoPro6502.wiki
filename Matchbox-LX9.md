This is a very small matchbox sized second processor board based on a 144pin [XC6SLX9](http://www.digikey.co.uk/product-search/en?pv16=1223&k=XC6SLX9&mnonly=0&newproducts=0&ColumnSort=0&page=1&quantity=0&ptm=0&fid=0&pageSize=25) FPGA with 2MB of 32 bit wide fast SRAM using 2 [IS62WV51216BLL-55TLI](http://www.digikey.co.uk/product-search/en?pv16=1223&k=XC6SLX9&mnonly=0&newproducts=0&ColumnSort=0&page=1&quantity=0&ptm=0&fid=0&pageSize=25) devices.

The FPGA used in this design has a feature where multiple designs can be held in the serial SPI Flash chip that configures the FPGA at power on. This allows the FPGA to select one of many second processor designs based on the on-board 4 way DIP switch or by entering a command on the host computer and restarting it.

The board also has two [74LVC4245APW](http://www.digikey.co.uk/product-search/en?keywords=74LVC4245APW) level translating buffers to convert between the 5V logic levels of the Tube interface and the 3.3V Logic levels of the IO of the FPGA.

The board is supplied with 5V from the tube connector and the [LTC3419EMS](http://www.digikey.co.uk/product-detail/en/LTC3419EMS%23TRPBF/LTC3419EMS%23TRPBF-ND/1746103) switching regulator supplies the 3.3V and 1.2V power rails needed for the other devices.

For a complete history see [this](http://stardot.org.uk/forums/viewtopic.php?t=8932&f=8) Forum Thread.

Circuit Diagram (Schematic) and Layout [here](http://stardot.org.uk/forums/viewtopic.php?f=44&t=8852&start=120#p98780).