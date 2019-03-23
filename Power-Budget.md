The following power budget is based on manufacturer data. True power consumption in each mode should be calculated once the cubesat is assembled and software is uploaded. See PowerBudget.xlsx document for complete breakdown and sources.

***

There are 11 planned operating modes for PandaSat. The operating modes and associated components are described below. Calculations assume 20% power contingency and a 90% power efficiency (inefficiencies in battery discharge, voltage regulators, etc.). Differences in average power consumption and max draw are due to duty cycling.

1. Launch: All components will be off during launch and while in storage. Power consumption is negligible in this time period.

2. Hold: The microcontroller will boot and begin position + attitude determination using the IMU and GPS receiver. In this stage the microcontroller (boot mode), IMU (low-power mode), transceiver (receiving mode), GPS antenna (low gain mode), and GPS receiver (acquisition mode) will be on. The average power consumption is expected to be 0.29W in this mode, with a max draw of 0.42W.

3. Deploy: The microcontroller will activate the burn wires; the duration of this stage should be on the order of seconds as the burn wire does not take long to work. The microcontroller (typical mode), IMU (full normal mode), transceiver (receiving mode), GPS antenna (low gain mode), and GPS receiver (acquisition mode) will be on. The average power consumption is expected to be 14.1W in this mode (with the same max draw). The large value is due to the high current requirement of the two burn wires.

4. Sleep: The spacecraft's typical standby mode that seeks to minimize power expenditure. The microcontroller (typical mode), GPS Receiver (acquisition mode), GPS Antenna (low gain mode) will be on; the GPS componenets will operate at low duty cycles to periodically update position for the microcontroller, which is why the GPS receiver is operating in acquisition mode rather than tracking mode. The average power consumption is expected to be 0.04W in this mode, with a max draw of 0.23W.

5. Detumble: The spacecraft will gain control of its attitude using the embedded magnetorquers. The microcontroller (max mode), IMU (full normal mode), transceiver (receiving mode), GPS receiver (tracking mode), GPS antenna (typical gain), and magnetorquers (active mode) will be on. The average power consumption is expected to be 1.45W in this mode, with a max draw of 1.68W. The magnetorquer power estimate is based on data for rev A solar panel boards.

6. Beacon: The spacecraft will transmit its location to establish communication and tracking with the ground station. The microcontroller (typical mode), IMU (full low mode), memory (active write mode), transceiver (Tx mode), GPS receiver (tracking mode), and  GPS antenna (typical gain mode) will be on. The GPS receiver and antenna will operate at 100% duty cycle to ensure that the beacon mode has a continuously updated location to transmit. The average power consumption is expected to be 4.15W in this mode (with the same expected max draw). This mode will alternate with mode 7 (Listen).

7. Listen: The spacecraft will periodically exit mode 6 (Beacon) and listen for signals from the ground station. The microcontroller (typical mode), IMU (full low mode), memory (standby), transceiver (Rx mode), GPS receiver (tracking mode), and  GPS antenna (typical gain mode) will be on. The GPS receiver and antenna will operate at a lower duty cycle to save power, as location is not as critical in this mode. The average power consumption is expected to be 0.25W in this mode, with a max draw of 0.45W.

8. Uplink: The spacecraft will receive commands from the ground station in this mode. The microcontroller (typical mode), IMU (full low mode), memory (active write mode), transceiver (Rx mode), GPS receiver (tracking mode), and GPS antenna (typical gain mode) will be on. The GPS receiver and antenna will operate at a lower duty cycle to save power, as location is not as critical in this mode. The average power consumption is expected to be 0.45W in this mode, with a max draw of 0.65W.

9. Downlink: The spacecraft will transmit data to the ground station in this mode. The microcontroller (typical mode), IMU (full low mode), memory (active read mode), transceiver (Tx mode), GPS receiver (tracking mode), and GPS antenna (typical gain mode) will be on. The average power consumption is expected to be 4.63W in this mode, with a max draw of 4.83W.

10. Payload ON: The spacecraft will collect scientific data in this mode. The microcontroller (typical mode), IMU (full normal mode), memory (standby), transceiver (Rx mode), GPS receiver (tracking mode), GPS antenna (typical gain mode), Raspberry Pi 3 (load mode), and microSD (write mode) will be on. Location will be precisely tracked and logged to interpret the incoming data. The average power consumption is expected to be 6.05W in this mode, with a max draw of 6.19W.

11. Process Data: The spacecraft will process the raw science data in this mode. The microcontroller (typical mode), IMU (full low mode), memory (standby), transceiver (Rx mode), GPS receiver (tracking mode), GPS antenna (typical gain mode), Raspberry Pi 3 (max mode), and microSD (write mode) will be on. The calculations are expected to push the Raspberry Pi 3 to full capacity. The average power consumption is expected to be 5.58W in this mode, with a max draw of 5.92W.

