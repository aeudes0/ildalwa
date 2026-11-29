Note:
For the final BOM, analyze the availability of each component 
take precise resistors for the opamps, as it will cause the laser to have an offset 

- ESP or STM32 or Teensy µc
- PSU
- Random electronic components
- DB25 cable and female plug
- 3d printed casing
- Emergency stop button

# Prototype

| Element | Name      | Qty | Price/u | Description           | Source | Datasheet (y/N) | Disponibility | Package |
| ------- | --------- | --- | ------- | --------------------- | ------ | --------------- | ------------- | ------- |
| µc      | STM32F407 | 1   |         | µc                    |        |                 |               |         |
| µc      | LAN8720   | 1   |         | Ethernet for µc       |        |                 |               |         |
| DAC     | DAC8830   | 2   |         | 1 channel 16bits DAC  |        | y               | ok            |         |
| DAC     | MCP4822   | 2   |         | 2 channels 12bits DAC |        | y               | ok            |         |
|         |           |     |         |                       |        |                 |               |         |
|         |           |     |         |                       |        |                 |               |         |
