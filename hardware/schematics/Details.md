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
The DAC only outputs a voltage between 0 and 3.3V OR 5V #TODO , centered on 2.5V, however, the ILDA specifications needs:
- 10V peak to peak (-5v to +5v) for the X and Y position
- 5V for the RGB intensity channels

For the X and Y:
The DAC output will pass in a level shifting amplifier, to center it back to 0V. It will have a gain of 2 so the 0 -> 5v converts to -5v -> 5v. This will represent the positive signal (X+ / Y+). 
To obtain the negative channel, the X+ channel will just pass in an inverter amplifier to make it 5v -> -5v.

For the RGB intensity:
The DAC output is 5V #TODO and centered on 2.5v, it's already what the laser needs.
However, to make it more robust, we'll just pass the DAC output in a following amplifier, allowing the signal to have a lower impedance.
The positive signal will be on pins 5 (Red) 6 (Blue) 7 (Green) and 3 (Intensity).
For the negative signal, the pins 16 18 19 20 will be linked to a 50 Ohm resistor to GND to create a pseudo differential grounding




## Power electronics
The DAC is powered using a Neutrik powerCON® TRUE1 (220v).
Inside the casing of the DAC, we'll have a small PSU connected to the 220v to convert it to a stable ???v #TODO Then, we'll smooth it out using some LDO

The power will also be able to arrive from the Ethernet socket of the casing, using PoE. It will pass through a premade module that splits the data and a smooth 5v.

## µC & Ethernet
If the desired µc doesn't have a built in ethernet socket, one will be needed.
For the prototype on STM32F407 evaluation board, a LAN8720 module will be used. 
