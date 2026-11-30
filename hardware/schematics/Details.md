# Safety emergency button

The interlock pins (4 and 17) needs to be connected to allow the laser to have an output. Lots of laser regulation requires an emergency stop button for each laser (for safety purposes). This one will be done by plugging an emergency button to those pins using a microphone cable. This way, the emergency button will be next to the laser operator at all time.
It should be on if nothing happens and disconnect if the button is pressed.

# Electronic logic
## DAC partition & pin out
16 bits 8 channels DAC costs a lot (more than 25€/u) so I decided to split the channels depending on their precision.
Position X & Y will have each a single 16bits channel high speed DAC.
The R,G,B and intensity channels will only be on 12 bits, as the human eye cannot see the difference between 4096 and 65 536 shades of each color. Moreover, most lasers aren't capable of rendering that much different colors. It will be handled by a single 4 channels 12bits DAC.

In total this project uses 4 DAC chips. Each chip will have the same MOSI (Data part of the SPI bus) and clock, but their chip select (either sync or CS) will be separated, each DAC having it linked to a different GPIO. The software on the µc will switch the chip select to send the proper data to each channel.

## Analog treatment - amplification
The DAC8830 outputs a voltage between 0 and VREF, however, the ILDA specifications needs 10V peak to peak (-5v to +5v) for the X and Y position

The MCP4822 outputs a voltage between 0 and 2.048v (4.096v with the 2 gain) whereas ILDA needs 5V for the RGB intensity channels

For the X and Y:
The DAC output will pass in a level shifting amplifier, to center it back to 0V. It will have a gain of 2 so the 0 -> 5v converts to -5v -> 5v. This will represent the positive signal (X+ / Y+). 
To obtain the negative channel, the X+ channel will just pass in an inverter amplifier to make it 5v -> -5v.

For the RGB intensity:
The DAC output is 4.096, so we need to amplify this unipolar signal by a gain G=1.22 to match the required 5v .

The positive signal will be on pins 5 (Red) 6 (Green) 7 (Blue) and 3 (Intensity).
For the negative signal, the pins 16 18 19 20 will be linked to a 50 Ohm resistor to GND to create a pseudo differential grounding




## Power electronics
The system is powered using a Neutrik powerCON® TRUE1 (220v).
Inside the casing of the DAC, we'll have a small PSU connected to the 220v to convert it to a stable 12v to be able to have the same voltage as the PoE alternative Then, we'll smooth it out using some LDO

The power will also be able to arrive from the Ethernet socket of the casing, using PoE. It will pass through a premade module that splits the data and a smooth 5v.

Those 2 12v source will then pass into a power ORing circuit to then pass into a small module that turns it to a bipolar +-15v

### Power OR ing
done with 2 schottky diodes
discrete ocmponent, low profile: SS34
Through hole, easier for breadboard prototyping and soldering: 1N5819
add tvs diode P4KE15A but can be replaced with SMT: SMBJ13A
add 100µF capacitor to prevent hot plug problems

### 12 bipolar converter
Morsun A1212S-2WR3 vs XP power IA1212S
almost the same IC but Morsun's cheaper
Capacitors following notice:
12v in -> 2.2µF for the input
+-12v out -> 1µF for each output
### Clean 5v rail
Buck converter followed by an LDO
Buck drops 12v to 6 and LDO flattens it to 5v
Buck IC:
AP63200WU-7
See documentation to find required schematic and values
LDO:  
MCP1826S-5002E/AB
Capacitors following notice: 4.7uF input, 10µF output
The ldo only drops 1v, at 1amp it's 1w to dissipate MAXIMUM
1v* Iout avg, so between 100 and 800 mW

## µC & Ethernet
If the desired µc doesn't have a built in ethernet socket, one will be needed.
For the prototype on STM32F407 evaluation board, a LAN8720 module will be used. 

# PCB & modularity of the MCU
The electronic of the DAC will be splitted into 3 distinct PCBs
The first one will be the signal + power layer, common for all MCU
This PCB will sit on a hat designed for different MCUs
Finally the hat will cover the MCU.

So we'll have for instance one hat for an esp32 p4 and one for a stm32f407, but the complex PCB with all the DACs and power design will be the same. 
This will allow the user to use the same electronic schematic for all of the MCUs

