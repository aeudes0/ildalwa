
****ILDA*** -> International Laser Display Association
International standard pin out for analog laser projectors. Uses differential signals (±5V) for scanner axes and single-ended signals (0–5V) for laser color modulation.

****Kpps*** -> Kilo points per second
Scanning speed of the mechanical mirror galvos. Measures the number of discrete coordinates targeted per second while meeting standardized ILDA geometric test patterns (e.g., 15 kpps, 30 kpps).

****Galvos*** -> Galvanometers
High-speed, limited-rotation rotary motor fitted with a small mirror to steer the laser beam along the X or Y axis.

****DAC*** -> Digital to Analog Converter
Goal of this project, to convert Digital data (laser control software output) to analog signal (on the DB25 connector)

****DB25*** -> D-subs connector with 25 pins
Connector widely used to convey analogical data for lasers. Its pin out is the following:

![ILDA Pinout](assets/ilda_pinout.png)


****µC**** -> Microcontroller
Chip used to get the digital data and make them usable for a DAC

****SPI**** -> Serial Peripheral Interface
Type of synchronous communication protocol used for short distance - high speed transfer

****PHY*** -> Physical layer
Chip that translates the signal on the Ethernet cable to clean values usable by the µc
Can be an external chip, for example the LAN8720 module

****MAC**** -> Media Access Control
Internal STM32 hardware that handles the digital side of Ethernet and frames UDP packets
_Please note that the MAC is only available on certain STM32 such as the F4/F7/H7 families. If your µc doesn't have MAC, you can use an external chip that implements both the PHY and the MAC_

****RMII**** -> Reduced Media Independent Interface
9 pin data bus between STM32 MAC and LAN8720 PHY
