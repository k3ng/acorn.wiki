# Introduction

# Specifications

- 160 m to 70 cm
- Si5351 VFO
- Raspberry Pi core, with commercially-available touch screens supported
- An Atmel AVR interfaced with the Pi to provide keyer functionality, Si5351 DDS I2C, and analog readings like forward and reverse power.  AVR firmware will be updateable by the Pi in-circuit.
- Provisions to add additional AVRs for future functionality, like an autotuner
- 10 watts TX, with a very clean output and interfacing suitable for driving external linear amplifiers
- "Transverter friendly"
- *Superb* full QSK CW performance
- I and Q Outputs
- Access to Pi GPIO for external interfacing
- K1EL Winkey emulation implemented in the Pi
- Interfacing with Linux programs like FLDIGI
- Modular design with core control and SDR functionality in one software component and GUI functions in another component.  This will allow "headless" operation and easy development of alternative GUIs.  IP socket based API between GUI and core.
- Ethernet and USB ports, as provided by the Pi, and of course the entire Pi ecosystem of hardware and enhancements available
- Beyond the DDS, AVR, and audio codec chips, use all discrete commonly-available components to avoid supply chain and unobtanium parts issues in the future.
- "Human readable" core API communications and Pi/AVR communications