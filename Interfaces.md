## Flight Software / ADCS
### ARM (Flight Computer)
* Main program: Main flight software housed on this microcontroller. Will need to communicate with / monitor status of various subsystems and spacecraft properties (temperature, deployment mechanisms, TT&C, power generation, payload).
* Reset: microcontroller will need to be connected to watchdog/some form of emergency reset (one internal to software as well as one hardware)
* Memory: will need to be able to read/write memory (tentatively the memory available in Compute Module 3).
#### Links to (Tx = ARM transmits to, Rx = ARM receives from):
1. Compute Module 3 (Tx, Rx)
* Will need to receive GPS data from Compute Module 3 for telemetry? Software can decide, but GPS will feed to Compute Module 3 and only has one Tx line.
2. ADCS Sensors (Rx, Power) - Coarse Sun Sensors most likely?
3. Magnetotorquers (Tx, Power?) - Will they be activated by switches? Depends on power draw and whether ARM can supply.
4. Burn wires (Tx) - Could monitor current out through port, when current drops the wire has been cut.
5. TT&C (Tx, Rx)
6. Memory (read/write to Compute Module 3)

### Raspberry Pi / Compute Module 3 (Data Computer)
* Memory: Software will need read/write access to module's memory (4 GB of memory), may use existing data lines between ARM and Compute Module 3 to send flight data to memory (for later transmission).
* Payload: Software on Compute Module 3 will operate the SDR. Activation of this software may be initiated by ARM, but the Compute Module 3 will be what actually operates the payload.
* GPS: Compute Module 3 will receive GPS data and add it to current sample data. Use to identify location later.
#### Links to:
1. ARM (Tx, Rx)
2. SDR (Tx, Rx, Power?) - Power would be Compute Module 3 flipping a power switch, power would be supplied by batteries.
3. GPS (Rx)

## Mechanical
### Deployment Mechanism
* Solar Array Wings: Only if additional power is required and wings are integrated.
#### Links to:
1. ARM (Rx, Power) - power only needed for initial deployment.
2. Batteries (Power) - charge batteries.
### Thermal Sensors
* Thermal Diodes: monitor internal temperature in various places? Unsure if this is required/if this falls under mechanical.
#### Links to:
1. ARM (Rx, Power)

## Payload:
### SDR
* Data: Transmit data to Compute Module 3
* Power: Powered by batteries, turned on/off via switch?
* Downlink: Use SDR for data downlink? 
#### Links to:
1. Raspberry Pi Zero (3) (5V PWR (controllable by MCU, 3.3V PWR, UART TX + RX, GPIO Enable)
2. Antenna (Tx?, Rx) - Tx only if using SDR to downlink.
3. Batteries (Power) - Powered by batteries directly due to power requirement. Power switch required?

### GPS
* Data: Transmit data to Compute Module 3
* Power: Could be powered by either Compute Module or directly by batteries.
#### Links to:
1. Compute Module 3 (Tx?) - Decide whether power supply coming from batteries or through Compute Module 3 ports.
2. Batteries (Power?)
### Raspberry Pi / Compute Module 3 (Shared with software?)
* Same details as explained in flight software section.


