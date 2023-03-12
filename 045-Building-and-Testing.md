# Method of Procedure

As of this writing, the Acorn is in a pre-alpha state.  As with most projects the Acorn can be built in stages and the functionality of each stage tested.  This has the benefit of confirming the proper operation of each component and also gives the builder some satisfaction along the way, and encouragement to continue on.

The digital portion consisting of the AVR main unit, the DDS unit, and the codec can be assembled on a breadboard.  An audio amplifier module should be connected to the codec sound output.  Audio from an existing amateur radio receiver, preferably set for the widest receive bandwidth can be connected to the codec input.

With this in place, the server (acorn-server) and client (currently acorn-gtk-client) can be run, and signals will be heard and the spectrum display will function.

The DDS can be connected to a frequency counter or oscilloscope.  The DDS output frequency should change with frequency changes in the user interface.

The AVR can be manually controlled via telnet.  Issuing the `a`,`b`, and `c` commands will change the frequency of the three outputs on the DDS.

Acorn-server can be manually controlled by telnet by running:

    telnet localhost 8888

You can exit from telnet by entering `^]quit`.

Commands as of this writing include:

		  stat:tx=                                         // query tx status
		  r1:freq=<frequency>
		  r1:mode=<LSB,CW,CWR,2TONE,FT8,PSK31,RTTY,USB>
		  txmode=<LSB,CW,CWR,2TONE,FT8,PSK31,RTTY,USB>     // switches filtering around
		  record=<on,off>
		  tx=<on,off>
		  tx_gain=#
		  tx_power=#
		  r1:gain
		  r1:volume
		  r1:high
		  r1:low
		  r1:agc=<OFF,SLOW,MED,FAST>
		  sidetone=# (0 =< # <= 100)
		  mod=<MIC,LINE>
		  tx_compress=#
		  fft start finish

These commands are defined in sdr.c ( search for `int sdr_request(` )  Note that the commands are all going to be rewritten, so check the code for the current list of commands.

It should be noted that total control of the the SDR radio can be had without using acorn-gtk-client, and just issuing commands via telnet.