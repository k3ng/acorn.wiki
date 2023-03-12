# Programming & Updating the Code on the AVR Chip

Compile and upload the software to the AVR chip:

    cd acorn/avr-hardware/mainunit
    ./build.and.upload.to.avr

Test the AVR chip:

    screen /dev/ttyS0 115200

Send a `p` (poll) command.  You should receive an identification string back.

Exit from screen by entering `CTRL-A k y`.

# Theory of Operation

AVRs are connected to the Pi via the serial GPIO interface running at 115200 baud.  We call it the AVR Bus as AVR chips can be daisy-chained like so:

                      +-------------+       +-------------+       +-------------+
            TX]------>|RX  AVR 1  TX|------>|RX  AVR 2  TX|------>|RX  AVR 3  TX|-----+ 
    Pi serial         +-------------+       +-------------+       +-------------+     |
            RX]<----------------------------------------------------------------------+


  If the first AVR receives a command it doesn't recognize, it simply sends it out its TX port
  for the next AVR to evaluate and act upon if it recognizes the command.  Note that this
  makes it required that commands are not duplicated between AVR units on the bus.

  The poll (p) command has special behavior as each AVR on the bus will respond to it.  An AVR 
  will append its identification and software version in the strong out its TX port to the next
  AVR to do the same.  So, for example, three AVRs like above would do something like this:

    Pi TX: p\r\n
    AVR 1 TX: pCW_Si5351_unit:202301161347$\r\n
    AVR 2 TX: pCW_Si5351_unit:202301161347$auto_tuner_unit:202303261500$\r\n
    AVR 3 TX: pCW_Si5351_unit:202301161347$auto_tuner_unit:202303261500$LCD_manager:202411091000$\r\n

  This allows the Pi to poll and discover whatever AVR units are on the bus.

The "main unit" AVR provides CW keyer functionality, controls the DDS unit via I2C, and measures analog voltages such as forward and reflected power from the SWR bridge.  I2C control of the DSS is implemented on the AVR rather than the Pi due to sound codec control taking over the Pi I2C port.

Additional AVRs will be added later to support other functions like an antenna tuner and I/O control pins for controlling antenna switches, rotators, amplifiers, etc.

# Code

Code for the main unit AVR is in ~/acorn/avr-hardware/mainunit/mainunit.ino.

Code compiled into acorn-server for accessing the AVR bus is in avr.c.

# AVR Commands

    a: set clock 0 frequency
    b: set clock 1 frequency
    c: set clock 2 frequency

    d: query dds status

    f: read forward power voltage
    r: read reflected power voltage

    p: poll the serial ring to identify devices

    TODO s: send CW string
    TODO w: change CW WPM
    TODO x: empty CW buffer
    TODO z: read paddle echo buffer
    TODO R: reverse paddle



