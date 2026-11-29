Here I will list the main questions (and hopefully the answers) to the specification of this project

# Hardware 
## Which µc to use ?
- ESP32 
- Teensy
- STM32
- Other (Arduino, RPi, ...)

ESP32 -> cheapest
-> ESP32 S3 ETH
STM32 -> Already some in stock (dev board with Ethernet port)
-> STM32 Nucleo Board, F4 series might be ok, F7 would be over killed
Prototype will be on a STM32F407 blackboard 



## Which DAC ?
Define the number of channels, precision, bit rate
2 channels for position (x-y), 3 for the colors (rgb), eventually 3 for cyan yellow deep blue but not really used anymore, and maybe one for intensity -> 8 Channels
Precision: ILDA spec are hard-coded on 16 bits integers -> 16 bits for position channels
For the colors, the official ILDA doc specifies that the color palette implements 256 colors. In this case, we'll use 12 bits precision per color canal
Bit rate: Collectifrog laser -> 15 kpps, most of low cost lasers are from 10 to 30, so a 30kHz DAC

-> Possibilities: DAC8568 From TI
Problem: each chip costs about 20€/u excluding taxes and transport

Idea: split the 8 channels between one dac for position and one dac for colors
either use 2 SPI buses, which complexifies a lot the software part (sync 2 DMA calls)
or daisy chaining 2 DACs ?
it doesn't reduce the price

Other solution: using a Chinese made chip: **TPC116S8** at 9€ on digikey
Problem: settling time of 14µs, so for higher end laser it will struggle.

Solution v1: good dac for X/Y, 16 bits 2 channels & low settling time, and a 4 channels 8 OR 12 bits dac for the colors & intensity
__DAC8830IDR__ for X/Y (1µs settling time, 7€/u, but 1 channel so need to use 2)

The shutter is simply a logical 0/1 so it will be driven by a random GPIO -> active high so that if the STM32 isn't on, the laser outputs nothing

**DAC7554** for the RGB intensity, 5µs settling time quad channel 12 bit DAC,
expensive, bad package (msop10) and not that much available

solution: 2 MCP4822 2 channel 12 bits dac 4.5µs settling time, but 20MHz spi clock


## Which PSU to choose ?
Need to check ILDA requirements to match the voltage, probably a cheap PSU only
Prototyping - debug with 5V USB + buck boost + LDO to filter ripple noise

Final product will be used with a simple PSU (220v to 5v ?)

## How to define the maximum rate of the laser ?
If we try to switch the galvos too fast, they will overheat and eventually break. The idea is to have a low limit (for instance 15kpps as it's the refreshing rate for the Collectifrog laser) and then if the user knows that the used laser is faster, allow the user to change this limit to something higher.
UDP transaction, with some kind of popup ?


## 3D printing the encasing ?
After the electronic design 
The encasing needs holes for:
- Ethercon socket
- Powercon socket
- DB25 pannel mount
- XLR socket for the interlock

## Custom PCB or protoboard ?
Prototyping on breadboard/perfboard, if results are concluding, design a custom PCB for the electronic part

# Software
## Which software to use to control lasers ?
- Madmapper 
- Touch Designer
- Resolume arena
- Or maybe even create our own software ?

The idea would be to be adaptative to all softwares

## What programming language to use ?
So the obvious choices are:
- C - C++
- Rust
- Python ?
Python is too heavy, Rust is complex for portability, so the choice is **C/C++**

# Upgrades
## Allow POE usage ?
Only after the first design
Should not be really complicated (small module that costs a few bucks)
but need to see if it could provide the voltage necessary for the op amps
Will be developed with the 220v input


## USB/SD card support for .ild show
small lcd screen with a few buttons to navigate and switch between usb/sd and live ilda stream


## Is it useful to make it battery powered ?
Heavy electronic architecture, good if we want something standalone with the USB/SD card
-> develop an "autonomous" version ?

## Host http server to get data back from the µc ?
Would be useful to diagnose eventual faults

## Add LEDs to the casing ?
State LEDs, for instance if it's powered, if the RJ45 is connected, if it receives PoE or 220v
The visual impact needs to be studied to avoid emitting too much light on the ceiling of a venue