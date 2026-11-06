This is the first draft of the ILDAc frog
# Context: ILDA
To begin, ILDA stands for International Laser Display Association.
The idea is to be able to control any laser that is ILDA compatible. Most of lasers implements both DMX, Bluetooth and ILDA. However, the DMX handling can be quite tricky, and it doesn't allow the user to do everything. On the other hand, the Bluetooth option allows more creative options, but is laggier and less professional. The idea is to use the ILDA norm.
Most of the time, the transport path of ILDA is a DB25 connector, over twisted pairs. Sometimes though, it can be sent over an Ethernet cable.

![DB25 connectors](assets/db25.jpg)*image of male and female DB25 connectors*

![ILDA Pinout](assets/ilda_pinout.png)
*usual pinout for ILDA over DB25*

# Context: Collectifrog
The DB25 carries an analog signal so it's not good to make it really long. Moreover it's hard to find long DB25 cables. The idea is to be able to use standard RJ45 cables to send the data to the DAC from the computer in FOH or backstage. This DAC will then transform the digital flux into an analog one. A buffer stage will be needed, as this protocol needs +-5V rails, which a single µc can't produce. This DAC needs to be small enough to be installed near the laser (either on it, near it or maybe in it ?), with a small DB25 cable (<1m).

All the interrogations will be written and answered in the [[Main questions]] note. Some specific subjects might need their own notes in the future.

# Inspirations
Of course this project has some inspirations from other DACs, open source or not.
- Pangolin FB3 - FB4
Standalone DAC, very functional but few problems:
Need to use their own software (Quickshow)
Really pricey (500€ ish for the FB3, more than 1k for the FB4)
The FB3 is only a USB DAC, so it'll have the same limitations as the DB25 cable (small to medium range)

- ILDAWaveX16 (And V2)
link to documentation:
https://stanleyprojects.com/projects/ildawavex16v2
good start but more on the DIY side, not really robust for live events

