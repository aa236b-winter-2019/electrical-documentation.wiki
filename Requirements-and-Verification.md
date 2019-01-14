# Motherboard Requirements:

| Designation | Requirement | Verification |
| --- | --- | --- |
| MB-1 | The spacecraft motherboard shall conform to the mechanical specifications in the PC/104 Specification v2.6. | The final motherboard will be inspected to verify it satisfies all specifications listed in PC/104 Specification v2.6 section 2. |
| MB-2 | Materials used shall be compliant with the outgassing specifications in the CubeSat Design Specification rev. 13. | The final motherboard will be inspected to verify that all materials it contains comply with the specifications listed in CubeSat Design Specification rev. 13 section 3.1.8. |
| MB-3 | The spacecraft motherboard shall have connectors for six solar panels. | The final motherboard shall be inspected to verify that it includes connectors for six solar panels. |
| MB-4 | The spacecraft motherboard shall accommodate four 18650 battery cells in through-hole or surface-mount battery holders. | The final motherboard shall be inspected to verify that it includes either a through-hole or surface-mount battery holder for at least four 18650 battery cells. |
| MB-5 | The spacecraft motherboard shall include a solar battery charging circuit. | The final motherboard will be tested to verify that the attached batteries can be charged via the solar panels. |
| MB-6| The spacecraft motherboard shall be capable of monitoring battery voltage and charging current. | The final motherboard shall be tested to verify it can accurately measure battery voltage and charging current. The battery voltage and current will be measured directly using a multimeter and compared with the values measured by the MCU. This requirement is satisfied if the MCU values are within 10% of the multimeter measurements.|
| MB-7 | The spacecraft motherboard shall include 3.3 volt and 5 volt power regulators capable of supplying at least 1 amp of current. | The final motherboard shall be tested to verify the 3.3 and 5 volt power rails remain within 10% of their specified voltage while supplying currents 0-1 amp. |
| MB-8 | The spacecraft motherboard shall include an ARM microcontroller capable of running CircuitPython. | The final motherboard shall be inspected to verify that it includes an ARM microcontroller documented online as being compatible with CircuitPython. |
| MB-9 | The spacecraft motherboard shall include a 3-axis gyroscope. | The final motherboard shall be inspected to verify that it includes a 3-axis gyroscope capable of sending measurements to the MCU. |
| MB-10 | The spacecraft motherboard shall include a 3-axis magnetometer. | The final motherboard shall be inspected to verify that it includes a 3-axis magnetometer capable of sending measurements to the MCU. |
| MB-11 | The spacecraft motherboard shall include two burn-wire circuits. | The final motherboard shall be inspected to verify that it includes at least two burn-wire circuits. These circuits will be tested to ensure they can reach sufficient temperatures to melt the chosen tie-down material while operating from battery power. |
| MB-12 | The spacecraft motherboard shall include three H-bridge circuits capable of driving magnetic torque coils. | The final motherboard shall be inspected to verify that it includes three H-bridge circuits. These circuits will be tested to verify they can supply power to the torque coils in both polarities. |
| MB-13 | The spacecraft motherboard shall include a Telemetry & Command radio capable of transmitting and receiving in the 70 cm band with a TX power of at least 500 mW. | The final motherboard shall be inspected to verify that it includes a radio that according to its datasheet is capable of transmitting and receiving in the 70 cm band with a TX power of at least 500 mW. |
| MB-14 | The spacecraft motherboard shall include externally accessible ports for charging and programming. | The final motherboard shall be inspected to verify that it includes charging and programming ports that will be accessible once the CubeSat is fully assembled. |
| MB-15 | The spacecraft motherboard shall provide power and data interfaces to the payload. | The final motherboard shall be inspected to verify that it includes power and data interfaces for the payload. The power interface shall be tested to ensure it provides sufficient voltage and current according to payload electrical requirements. |

# Solar Panel Requirements:

| Designation | Requirement | Verification |
| --- | --- | --- |
| SP-1 | Solar panels shall be mounted to all six external faces of the spacecraft. | The final solar panels will be inspected to verify that they can be mounted to all six external faces of the CubeSat. |
| SP-2 | Materials used shall be compliant with the outgassing specifications in the CubeSat Design Specification rev. 13. | The final solar panels will be inspected to verify that all materials they contain comply with the specifications listed in CubeSat Design Specification rev. 13 section 3.1.8. |
| SP-3 | Each solar panel shall have an open-circuit voltage of at least 8.4 volts. | The open-circuit voltage of each solar panel will be measured at panel's output port. This requirement is satisfied if the measured open-circuit voltage is equal to or greater than 8.4 volts when the panel is illuminated by the sun or similar sun simulating light source. |
| SP-4 | Each solar panel shall provide a peak power of at least 1 Watt. | The peak power output of each solar panel will be measured at the panel's output port. This requirement is satisfied if the measured peak power output is equal to or greater than 1 Watt when the panel is illuminated by the sun or similar sun simulating light source. |
| SP-5 | Each solar panel shall include bypass and reverse-protection diodes. | The final solar panels will be inspected to verify that all panels include bypass and reverse-protection diodes. |
| SP-6 | Each solar panel shall include a magnetic torque coil. | The final solar panels will be inspected to verify that all panels include a magnetic torque coils. |
| SP-7 | Solar panels shall include burn wires and tie-downs for antenna deployment. | The final solar panels will be inspected to verify that there are sufficient burn wires and tie-down points to stow all antenna elements in launch configuration. |
| SP-8 | At least one solar panel shall include a GPS patch antenna. | The final solar panels will be inspected to verify that at least one panel includes a GPS patch antenna. |

# Antenna Requirements:

| Designation | Requirement | Verification |
| --- | --- | --- |
| ANT-1 | The antenna system shall accommodate both the T&C radio and the payload radio with matched 50 Ω connections. | The final antenna system shall be inspected to ensure it has ports for connecting both the T&C and payload radios. The inputs to the antenna system will be tested to ensure they provide 50 Ω ± 10% loads within the frequency range of operation. |
| ANT-2 | The antenna system shall conform to the mechanical specifications in the CubeSat Design Specification rev. 13 in its launch configuration. | The final antenna system will be inspected to ensure it satisfies all mechanical specifications listed in CubeSat Design Specification rev. 13 while in its launch configuration. |
| ANT-3 | Materials used shall be compliant with the outgassing specifications in the CubeSat Design Specification rev. 13. | The final antenna system will be inspected to verify that all materials it contains comply with the specifications listed in CubeSat Design Specification rev. 13 section 3.1.8. |
| ANT-4 | The antenna system shall be deployed using a burn-wire and tie-down arrangement. | The final antenna system shall be tested to verify all antennas can be fully deployed from launch configuration using a burn-wire and tie-down arrangement. |
| ANT-5 | The antenna system shall have an isotropic gain pattern. | The antenna system will be inspected to verify that all antennas have an isotropic gain pattern according to antenna design theory. |