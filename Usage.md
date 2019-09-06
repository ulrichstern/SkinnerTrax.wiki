# Usage

## [rt-trx.py](../blob/master/rt-trx/rt-trx.py) (SkinnerTrax)

### Setting up a new camera for tracking

:exclamation: This section will be added soon.

### Starting the tracker via the command-line

rt-trx.py can run in three different modes, depending on command-line options (use `-h` to see all):
* by default, it is a **real-time tracker** capturing and processing a video from a camera (or reading a prerecorded video)
* with `-s`, it runs as a **LED controller** TCP server
* with `--leds`, it runs as a **simple TCP client** sending commands to the LED controller

A separate real-time tracker process is run for each camera.  E.g., this is the command we used on one of our tracking machines to run the tracker for camera 1:

```
python rt-trx.py -v c1 --shw --htl --th 35 --xo 20 -w
```

E.g., `--htl` specifies that our high-throughput chambers are used, which are shown in the screenshot on the [[Home page|Home]].  `-w` specifies that data files are written; otherwise, no record is kept of the experiment.

As discussed on the [[Home page|Home]], one also needs to start a process for the LED controller TCP server.  On the same tracking machine, we did this with

```
python rt-trx.py -s
```

Finally, to test the LED controller (hardware and TCP server), one can use the `--leds` option.  E.g., this command turns on all LEDs controlled by the LED controller at 25% intensity for 3 seconds:

```
python rt-trx.py --leds 25:3 --htl
```

In case more than one LED controller hardware is attached to the machine, one can run all the commands described so far with `--atp` to use the alternate TCP port.

### GUI keyboard commands

The "GUI" is minimal and only supports these keyboard commands:
* **m** (mode): toggles the right half of the screen between background image, 5-min running heatmaps, and heatmaps for the current training session.
* **q** (quit): quits the real-time tracker prematurely.  The tracker quits by itself when the experiment is done.
* **e** (exposure): change exposure.  After pressing 'e', the current exposure value is displayed for some time, and during that time one can change it with '+' and '-'.  For the keyboard commands to change other camera settings, see the [code](../blob/v1.0.2/rt-trx/rt-trx.py#L1614).  (The camera settings are saved in file __cameraControls when the tracker quits and restored from this file when it starts, so the camera settings typically need to be modified only when a new camera is set up for tracking.)

## [analyze.py](../blob/master/rt-trx/analyze.py)

Like rt-trx.py, run analyze.py with `-h` to get a list of all command-line options.  analyze.py requires a subdirectory "imgs", where it stores various plots it generates.  (The code should probably create this directory if it does not exist, but this never became high enough priority.)

Here an example of how we used analyze.py to generate Figure 4F of our [Learning a Spatial Task by Trial and Error in _Drosophila_](https://doi.org/10.1016/j.cub.2019.06.045) paper:

```
python analyze.py -v '/media/Synology3/Uli/2019-01-09/c5[1-4]_*,/media/Synology3/Uli/2019-01-08/c6[1-4]_*,/media/Synology3/Uli/2019-01-1[02]/c6[1-4]_*,/media/Synology3/Uli/2019-01-1[14]/c5[1-4]_*|/media/Synology3/Uli/2019-01-09/c6[1-4]_*,/media/Synology3/Uli/2019-01-08/c5[1-4]_*,/media/Synology3/Uli/2019-01-1[02]/c5[1-4]_*,/media/Synology3/Uli/2019-01-1[14]/c6[1-4]_*' --gl '0273>CsC, 13F02>ACR1|0273>CsC'
``` 
