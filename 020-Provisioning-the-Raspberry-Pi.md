_(Note: A [script](https://github.com/k3ng/acorn/blob/main/pi/pi.provisioning.script.sh) to automagically provision the Pi is in progress.)_


In order to prepare your Raspberry Pi for the Acorn hardware and software, you will need to complete the steps below.

Note that when file need to be edited, you can use the nano editor with `sudo nano`.  You can also use `vi`, but if you regularly use vi you know that already :-D

Install the following packages using apt:

    sudo apt install arduino avrdude and avrdude-docs arduino-mk libasound2-dev libfftw3-dev crony

Also install these packages.  Some of these may not be required. (TODO: verify whether these are needed)

    sudo apt install libpulse-dev libsox-fmt-pulse libpulsedsp lxplug-volumepulse pulse-module-gsettings

Copy required Arduino libraries:

    cp -r ~/acorn/avr-hardware/mainunit/required.libraries/* /usr/share/arduino/libraries/

TODO: Does WiringPi need to be installed?

Add this line in /etc/rc.local before exit 0:

    modprobe snd-aloop enable=1,1,1 index=1,2,3

In /usr/share/arduino/hardware/tools/avrdude.conf uncomment this section:

    programmer
      id    = "linuxgpio";
      desc  = "Use the Linux sysfs interface to bitbang GPIO lines";
      type  = "linuxgpio";
      reset = 4;
      sck   = 11;
      mosi  = 10;
      miso  = 9;
      ;


Disable serial console on GPIO serial in /boot/cmdline.txt.  Find the following text and remove it:

    console=serial0,115200


In /boot/config.txt make these changes:

    #dtparam=audio=on
    dtparam=i2c_arm=on
    dtparam=i2s=on
    enable_uart=1
    dtoverlay=audioinjector-wm8731-audio
    dtoverlay=i2s-mmap

When all this is completed, reboot:

    sudo reboot

Proceed to the [Software Installation](https://github.com/k3ng/acorn/wiki/025-Software-Installation) section.