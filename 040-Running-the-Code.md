# Basic Operation

There are two main software components, the server and the client.  The server does not have a graphical component.  It can be run in a terminal window as so:

    sudo ~/acorn/acorn-server

The server can be run within regular SSH session and does not have to be run from the Raspberry Pi X-Windows GUI.

Currently there is one client in development, the GTK client.  Run it in a terminal window in the Rapsberry Pi GUI:

    ~/acorn/acorn-gtk-client

Note that error messages will be displayed in the terminal windows via STDOUT and STDERR for both applications.

# Debugging

All the code has a significant amount of debugging messages that can be activated via the command line with the -d switch.  For example:

    sudo ~/acorn/acorn-server -d 8

The debugging level can be from 0 (no debugging messages) to 255 (everything). Debug level 8 will give you most everything you would want to know.  Above that level the messaging can be like a firehose and impact application performance.

The debug level can also be hard-coded at compile time for both acorn-server and acorn-gtk-client by editing the `acorn-server.h` and `acorn-gtk-client.h` files, respectively.  Uncomment and edit the following line:

    #define HARDCODE_DEBUG_LEVEL 8

Of course, [the GNU debugger](https://manpages.org/gdb) `gdb` can also be used. 