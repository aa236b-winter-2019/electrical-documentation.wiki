**February 4th**


**January 10th**  
1) Things to ask payload:   
1.1)What kind of processing are we planning on doing for the SDR   
1.2)What kind of power do you think you'll need?  

2) SDR Interface   
2.1)Pi will take in SDR data as well as GPS data and store it to its own memory   
2.2)Upon call from microcontroller, the SDR will downlink   
2.3)Satellite health and control will downlink through TT+C radio (SDR doesn't worry about it)
   
3) For class on Monday  
3.1) Verification requirements - Tane  
3.2) Interfaces - Dom  
3.3) Largest risks - Matt  
3.4) Equipment - Damian  
3.5) Update projects board with responsibilities and schedule - Andrew
***
**Meeting with Manchester**
* ARM microcontroller SAMD (same as arduino and other dev boards)
* If watchdog timer counts down without being reset, it resets the ARM
  * want the SAMD off the Adafruit Feather M4 express (the flash chip and the microprocessor)
  * worth having removable jumper on one line for debug purposes
* IMU has mag, gyro, uses interface called I-squared-C
  * Jumpers are set up on pins that are configurable
* Battery charging circuit regulates current coming from solar panels into batteries (not necessary)
  * Deals mismatch with solar panels' optimal voltage and wherever the batteries currently are
  * Difference is on the order of 10-20%, so on fence about usability
  * Most 18650 cells already have protection components built into them
  * probably rip it out and not worry about it
* 3.3 V regulator puts 8 V down to 3.3 
  * switching regulator duty cycles the power supply and then low pass filters (95% efficient)
  * also current sensor to measure how much current is coming out of batteries
  * Manchester sent us a 5V regulator on slack
* GPS Power is specialized circuit turns on power to GPS module
  * basically just a switch with a pair of resistors
  * we'd use the same circuit to turn on power to the payload
  * put 5 V regulator on there and have an enable pin
* Barrel jacks and connector
  * Don't necessarily need a microSD
  * Swap in Adafruit 2 MB flash chip for the MRAM (copy paste all the microcontroller)
* CubeSat spec
  * has to have switches that are pressed down when in PPOD and then turn off when it's ejected (foot switches)
  * ISS deployed CubeSats require 3 foot switches
  * we need screw terminals, the switches themselves are on the outside of the satellite (obvi)
  * need diode to protect usb connection when charging and programming at the same time
* JTAG connector is low level programmer for the ARM chips
  * Need JTAG to flash the bootloader on the board (hard reflash)
* No sensor modules
* HopeRF radio (need at 5 V rather than 3.3 V) 
* GPS Module (don't need to worry about it because it's payload's problem)
* Burn wire circuits
  * Legacies from PhoneSat
  * uses different transistors than the one we showed him (they have different footprints but are similar)
  * power relay is a switch that's activated by a electromagnet (so we have extra layer of safety to make sure we want to turn the burn wires on
* Solar panel connectors
  * swap them out because they only have 3 pins (need 5), and we need the magnetorquer output 
* Test points
  * very nice to have various points in critical lines for debugging

