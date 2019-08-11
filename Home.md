:exclamation: We are currently working on this page.

# SkinnerTrax

High-throughput behavior-dependent optogenetic stimulation of _Drosophila_.

## Background

SkinnerTrax allows tracking the positions of fruit flies (_Drosophila_) in real-time and then illuminate the flies depending on their positions and actions.  Flies can be genetically manipulated so that such illumination is, e.g., a strong reward for them.  Hence SkinnerTrax can automatically perform reinforcement learning experiments (it is named after [B. F. Skinner](https://en.wikipedia.org/wiki/B._F._Skinner)), see our paper [Learning a Spatial Task by Trial and Error in _Drosophila_](https://doi.org/10.1016/j.cub.2019.06.045).  For more engineering details on SkinnerTrax, see [SkinnerTrax: high-throughput behavior-dependent optogenetic stimulation of _Drosophila_](https://www.biorxiv.org/content/10.1101/080614v1).

## Features

The good
* SkinnerTrax was written in pure Python to make the code more accessible.
* care was taken to make SkinnerTrax fast
  * this allows a large number of flies to be handled on a single machine (**high throughput**).  E.g., one of our tracking machines uses 24 cameras tracking 2 flies at 320x240 pixels per camera and another machine uses 4 cameras tracking 20 flies at 1280x720 pixels per camera.
  * this also makes the tracker more likely to actually achieve **real-time** response on "regular" (non-real-time) machines.  E.g., we run it on Ubuntu machines, and checked that...
  * compared to [Ctrax](http://ctrax.sourceforge.net/) 0.5.6, a popular Python-based non-real-time tracker, SkinnerTrax was about 8x faster on one of our sample videos.  (SkinnerTrax can also be used on prerecorded videos.)
* SkinnerTrax has several features to make handling many cameras easier
  * continue
* SkinnerTrax offers low-latency communication with the LED controller and the LED controller can be shared among several cameras
  * continue
* SkinnerTrax is multithreaded, which makes coding stimulation rules relatively easy
  * continue
* real-time heatmaps

The bad
* our focus was primarily on fast, correct, highly reliable, and feature-rich code (and doing experiments), but not on making SkinnerTrax easily usable without any coding skills
  * e.g., the stimulation rule is directly coded in Python, so adjustments require code change.  (We typically save the real-time tracker code with the experiment to have a record what code ran the experiment.)
  * similarly, while we have used the template matching code for 4 different chamber types, it may requires changes for a new chamber type.
* also, most of SkinnerTrax's features are accessible via command-line option only; the main purpose of the (minimal) GUI is to look at the ongoing experiment.
