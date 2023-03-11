# Welcome to the Acorn.

## What is this project?

The Acorn is a Raspberry Pi based Software Defined Radio.  It is derived from and inspired by the sBitx by VU2ESE.

## Current Status

The project is in a pre-alpha state.

### Hardware Status

The digital portion of the radio is in design.  The WM8731 which was used by the sBitx has been replaced by an [IQAudio Codec Zero](https://www.sparkfun.com/products/17740) for development.  I had too many problems try to get the WM8731 to work consistently and reliably.  The intention is to make the code work with several codecs to give the user a choice based on cost and availablity.

The RF design has not been started yet.  For development purposes a basic receiver and transmitter chain will be developed and posted.

[Current Schematics](https://github.com/k3ng/acorn/tree/main/hardware/schematics).

### Software Status

The server core (acorn-server) is mostly functional as it was based on the core sBitx code.

One client application (acorn-gtk-client) is in progress.  It is basically the graphical GTK user interface code from the sBitx.


