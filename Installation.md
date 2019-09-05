# Installation

SkinnerTrax was developed and is used on **Ubuntu** machines, and Linux is the only supported platform.  While SkinnerTrax is written in Python and hence pretty OS independent, the **real-time tracker** (rt-trx.py) -- the main part of SkinnerTrax -- currently uses Video4Linux (specifically [v4l2-ctl](http://manpages.ubuntu.com/manpages/bionic/man1/v4l2-ctl.1.html)) to control camera settings via UVC.  The **analysis code** (analyze.py) should work more easily on other operating systems, but Ubuntu was the main development platform for it, too.

The code was developed under **Python 2**.  We plan to update it to Python 3 before the support for Python 2 ends.

## Installation

We usually get rt-trx.py to work by repeatedly trying

```
python rt-trx.py -h
```

and installing required packages until rt-trx's help output appears.  (Same for analyze.py.)

Here our notes from a recent install on an Ubuntu 18.04 machine:
* Ubuntu packages installed
  * v4l-utils, subversion, python-pip, python-tk, python-qt4, libcanberra-gtk-module
* Python packages installed (via pip, with version numbers if an older package is required)
  * scipy, matplotlib, seaborn, shapely, pylru, Pillow, rdp, inflect, qimage2ndarray==1.6, blist, pyserial==2.5, lockfile
* OpenCV 3.4.6 install
  * followed [Installation in Linux](https://docs.opencv.org/3.4.6/d7/d9f/tutorial_linux_install.html), including optional Linux packages (and libv4l-dev)
    * notes
      * added repository to be able to install libjasper-dev, see [SO](https://stackoverflow.com/a/48326450/1628638)
      * additional cmake option: -D WITH_LIBV4L=ON
      * changed camera resolution to 1280x720 in cap_libv4l.cpp

## Configuration

Our LED controller is Arduino- or Teensy-based and connected to the tracking machine via USB, and the communication between the two is via "Serial over USB" (note the [pySerial](https://pythonhosted.org/pyserial/) install above).  To give the user account running rt-trx.py access to the serial port, we followed [SO](https://askubuntu.com/a/58122/388964).

## Arduino code

The [Arduino directory](../blob/master/Arduino) has the Arduino/Teensy code for three generations of our **LED controller hardware**:
* [RtTrx](../blob/master/Arduino/RtTrx/RtTrx.ino)
  * 4 independent channels
  * Arduino Uno performing PWM, CAT4104 chips as current controllers
* [RtTrx59711](../blob/master/Arduino/RtTrx59711/RtTrx59711.ino)
  * 24 independent channels
  * Arduino Uno, 2 TLC59711 chips for PWM and as current controllers
* [Disco](../blob/master/Arduino/Disco/Disco.ino)
  * 80 independent channels
  * Teensy 3.2, 8 TLC59711 chips for PWM and as current controllers, custom PCB

Note that we wrote our own [TLC59711 library](https://github.com/ulrichstern/Tlc59711/wiki) to improve on an existing Arduino library.  Some more details on the hardware are in [SkinnerTrax: high-throughput behavior-dependent optogenetic stimulation of _Drosophila_](https://www.biorxiv.org/content/10.1101/080614v1); the Disco board will be described in a journal version of this paper.