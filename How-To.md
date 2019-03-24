
### Editing Flightboards
All CAD files for the Flightboards can be found [here](https://github.com/aa236b-winter-2019/FlightBoards) at the Flightboards repository.
These can be edited using EagleCAD, which can be downloaded [here](https://www.autodesk.com/education/free-software/eagle).

### Ordering Flightboards
Before Flightboards are ordered, design rule checks should be performed. This is done by navigating to Tools>DRC.. in EagleCAD. 
When the flightboard passes all Design Rule checks, generate gerber files by navigating to File>Generate CAM data. The current gerber files can be found in the Flightboards repository, with the [motherboard gerbers here](https://github.com/aa236b-winter-2019/FlightBoards/tree/master/Motherboard/Gerbers) and the [solar panel gerbers here](https://github.com/aa236b-winter-2019/FlightBoards/tree/master/Solar%20Panel/gerbers).
The gerber files can then be verified using an online gerber viewer [here](http://www.gerber-viewer.com/).
To ensure the design adheres to the manufacturer’s tolerances, upload the zipped gerber files to Bay Area Circuit’s instant DFM site found [here](http://instantdfm.bayareacircuits.com/).
The motherboard can be ordered using Bay Area Circuits student special, but Bay Area circuits will not manufacture board designs that include interior cutouts. As such, a Chinese manufacturer is used for the solar panel board designs.

### Populating the motherboard
It is recommended to use the reflow oven to populate the majority of the components on the motherboard. All surface mount components have been successfully reflowed except for the radio module, the microSD card holder, the reset button and D3, the diode on the underside of the motherboard. The remaining components are fairly straightforward to populate by hand soldering components.

### Populating the solar panels
The solar cells are populated on the solar panel boards using low temperature solder paste and a hot plate. Set the hot plate to 200 degrees Celsius to reflow the solar cells without overheating them. The protection diodes can be hand soldered. Due to spacial restrictions, the connector on the bottom side of the solar panels is not populated, rather the wires of the wire strip are split and soldered directly to the pads on the board. Epoxy should be used to ensure the solder does not have to supply mechanical support. In order to test the Solar Panels are functioning correctly, a solar lamp and multimeter can be used to measure the voltage output of the panel itself.

### Motherboard Components
The current motherboard BOM is found in this repository [here](https://github.com/aa236b-winter-2019/electrical-documentation/blob/master/FlightBoardBOM_RevB.xlsx). This includes enough components for one single board edition. Links to each component can be found in the BOM, with all components able to be ordered from either Mouser or Digikey.

### Solar Panel Components
The only components required for the solar panels are [large](https://www.digikey.com/product-detail/en/ixys/SLMD121H04L/SLMD121H04L-ND/3463124&?gclid=Cj0KCQjwj9LkBRDnARIsAGQ-hUcX3hozRWM55pCS2OceK7YHvPqS1T9CCEorwjLydyHuhmkHZX7dh0gaAvteEALw_wcB) and [small](https://www.digikey.com/product-detail/en/ixys/KXOB22-12X1F/KXOB22-12X1F-ND/4840079) solar cells and protection diodes. These diodes are the same as D3 in the motherboard BOM.

### Antenna Construction + Installation
Our Antennas are V-Dipoles constructed from spring steel Tape Measure tape. Our Frequency of operation is 435MHz so each antenna element should be ~6.5 inches. Cut each element to be slightly longer than that to have the ability trim it later. On one end of the element punch a hole so that the it can be attached to the Z solar panel board. Using a dremel remover the plastic coating where the element will attach to the PCB. Place Solder paste on the pads and them bolt on each element before reflowing with a heat gun. After installing check the impedance/return loss [S11] of the antenna. 

### Loading the bootloader

The boot loader for the motherboard micro controller is found in the Flightboards repository [here](https://github.com/aa236b-winter-2019/electrical-documentation/blob/master/Firmware/bootloader-feather_m4-v2.0.0-adafruit.9.bin). This can be loaded onto the ATSAMD51 micro controller via a JTAG programmer using [Atmel Studio](https://www.microchip.com/mplab/avr-support/atmel-studio-7).

Once you have downloaded Atmel Studio connect the board to the JTAG programmer (SWD). (Note: The board must be powered externally as the JTAG does not provide power). At this point you should be able to Open Atmel Studio and go to Tools->Device Programming (Ctrl+Shift+P) and have the JTAG appear under tools. Select ATSAMD51J19 under Device nad if the processor is running you should be able to read the device signature, if this fails check that the SAMD51 IC is properly soldered/powered. To load the bootloader you first have to go to the Memories Menu under Tool Information. Next Erase the Chip using the "Erase now" option. Once this is done use the previously mentioned Bootlader binary (.bin) under the "Flash" Menu" and hit Program. You will be told if the device was properly flashed. 

Once the boot loader is loaded, the board should be placed into boot mode by double clicking the Reset button. When this is done successfully, a USB drive should pop up called FEATHERBOOT. This indicates the micro controller is ready to be flashed with a program.

### Programming the Motherboard with Arduino IDE

To program using Arduino IDE, download the [latest Arduino version](https://www.arduino.cc/en/Main/Software) Arduino version and follow the instructions [here](https://learn.adafruit.com/add-boards-arduino-v164/setup) to add the Adafruit board Feather M4 to the Board Manager (this is the Adafruit development board that uses the ATSAMD51. Once this is done successfully, Arduino IDE should recognise the motherboard as the ATSAMD51 board.

An altered variant.cpp file (found [here](https://github.com/aa236b-winter-2019/electrical-documentation/blob/master/Firmware/variant.cpp)) was developed to correctly map pins of the ATSAMD51 microcontroller to the pins used by the board manager. Replace the existing variant.cpp file with this file. The directory for the variant.cpp file is below

Ubuntu:
~/.arduino15/packages/adafruit/hardware/samd/1.2.9/variants/feather_m4/

Windows:
C:\Users\[YourNameHere]\AppData\Local\Arduino15\packages\adafruit\hardware\samd\1.2.9\variants\feather_m4\


A library for PandaSat can be found [here](https://github.com/aa236b-winter-2019/electrical-documentation/tree/master/Panda%20Code/libraries/Panda) in the Flightboards repository which includes a header file that names all useful pins of the micro controller on the motherboard. This should be included in any Arduino example code. A select few examples can be found [here](https://github.com/aa236b-winter-2019/electrical-documentation/tree/master/Panda%20Code).

With all of the above completed, Arduino code can be flashed onto the motherboard using Arduino IDE.

### Programming with Circuit Python
General instructions for installing circuit python can be found [here](https://learn.adafruit.com/welcome-to-circuitpython/installing-circuitpython). However, instead of using the firmware provided by Adafruit, use the file provided [here](https://github.com/aa236b-winter-2019/FlightBoards/tree/master/Test_Code/Bootloader). Once installed, the board should show up on the computer as a drive called "CIRCUITPY" and can be programmed using the instructions provided [here](https://learn.adafruit.com/welcome-to-circuitpython/creating-and-editing-code). Some example CircuitPython programs for the PandaSat board can be found [here](https://github.com/aa236b-winter-2019/FlightBoards/tree/master/Test_Code/CircuitPython). In order to use the IMU, also copy the "lib" folder from the linked directory to the CircuitPython drive to install the required libraries. 
