# Installation

The **real-time tracker** (rt-trx.py) was developed and is used on **Ubuntu**, and Linux is the only supported platform.  While it is written in Python and is hence pretty OS-independent, it currently uses Video4Linux (specifically [v4l2-ctl](http://manpages.ubuntu.com/manpages/bionic/man1/v4l2-ctl.1.html)) to control camera settings via UVC.  The **analysis code** (analyze.py) should work more easily on other operating systems, but Ubuntu was the main development platform for it, too.

We usually get rt-trx.py to work by repeatedly trying

```
python rt-trx.py -h
```

and installing required packages until the help appears.  (Same for analyze.py.)