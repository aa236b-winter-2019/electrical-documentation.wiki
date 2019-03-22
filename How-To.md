
### Editing Flightboards
All CAD files for the Flightboards can be found here at the Flightboards repository.
These can be edited using EagleCAD, which can be downloaded here.

### Ordering Flightboards
Before Flightboards are ordered, design rule checks should be performed. This is done by navigating to Tools>DRC.. in EagleCAD. 
When the flightboard passes all Design Rule checks, generate gerber files by navigating to File>Generate CAM data. The current gerber files can be found in the Flightboards repository here.
The gerber files can then be verified using an online gerber viewer here.
To ensure the design adheres to the manufacturer’s tolerances, upload the zipped gerber files to Bay Area Circuit’s instant DFM site found here.
The motherboard can be ordered using Bay Area Circuits student special, but Bay Area circuits will not manufacture board designs that include interior cutouts. As such, a Chinese manufacturer is used for the solar panel board designs.

### Populating the motherboard
It is recommended to use the reflow oven to populate the majority of the components on the motherboard. All surface mount components have been successfully reflowed except for the radio module, the microSD card holder, the reset button and D3, the diode on the underside of the motherboard. The remaining components are fairly straightforward to populate by hand soldering components.

### Populating the solar panels
The solar cells are populated on the solar panel boards using low temperature solder paste and a hot plate. Set the hot plate to 200 degrees Celsius to reflow the solar cells without overheating them. The protection diodes can be hand soldered. Due to spacial restrictions, the connector on the bottom side of the solar panels is not populated, rather the wires of the wire strip are split and soldered directly to the pads on the board. Epoxy should be used to ensure the solder does not have to supply mechanical support.

### Motherboard Components
The current motherboard BOM is found in this repository here. This includes enough components for one single board edition. Links to each component can be found in the BOM, with all components able to be ordered from either Mouser or Digikey.

### Solar Panel Components
The only components required for the solar panels are large and small solar cells and protection diodes. These diodes are the same as D3 in the motherboard BOM.

### Loading the bootloader

The boot loader for the motherboard micro controller is found in the Flightboards repository here. This can be loaded onto the ATSAMD51 micro controller via JTAG using Atmel Studio...

Once the boot loader is loaded, the board should be placed into boot mode by double clicking the Reset button. When this is done successfully, a USB drive should pop up called FEATHERBOOT. This indicates the micro controller is ready to be flashed with a program.

### Programming the Motherboard with Arduino IDE

To program using Arduino IDE, download the latest Arduino version and follow the instructions here to add the Adafruit boards to the Board Manager. Once this is done successfully, Arduino IDE should recognise the motherboard as the ATSAMD51 board.

An altered variant.cpp file (found here) was developed to correctly map pins of the ATSAMD51 microcontroller to the pins used by the board manager. Replace the existing variant.cpp file with this file. The directory for the variant.cpp file is below
Ubuntu:
~/.arduino15/...
Windows:


A library for PandaSat can be found here in the Flightboards repository which includes a header file that names all useful pins of the micro controller on the motherboard. This should be included in any Arduino example code. A select few examples can be found here.

With all of the above completed, Arduino code can be flashed onto the motherboard using Arduino IDE.

### Programming with Circuit Python





