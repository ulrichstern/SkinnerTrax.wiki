:exclamation: We are currently working on this page.

# SkinnerTrax

High-throughput behavior-dependent optogenetic stimulation of _Drosophila_.

## Background

SkinnerTrax allows tracking the positions of fruit flies (_Drosophila_) in real-time and then illuminate the flies depending on their positions and actions.  Flies can be genetically manipulated so that such illumination is, e.g., a strong reward for them, and hence SkinnerTrax can automatically perform reinforcement learning experiments, see our paper [Learning a Spatial Task by Trial and Error in _Drosophila_](https://doi.org/10.1016/j.cub.2019.06.045).  For more engineering details on SkinnerTrax, see [SkinnerTrax: high-throughput behavior-dependent optogenetic stimulation of _Drosophila_](https://www.biorxiv.org/content/10.1101/080614v1).

## Features

The good
* it was written in pure Python to make the code more accessible.
* care was taken to make SkinnerTrax fast
  * this allows a large number of flies to be handled on a single machine (**high throughput**).  E.g., one of our tracking machines uses 24 cameras tracking 2 flies per camera and another machine uses 4 cameras tracking 20 flies per camera.
  * this also makes the tracker more likely to actually achieve **real-time** response on "regular" (non-real-time) machines.  E.g., we run it on Ubuntu machines, and checked that...
* real-time heatmaps

The bad
* our focus was primarily on fast, correct, highly reliable, and feature-rich code (and doing experiments), but not on making SkinnerTrax easily usable without any coding skills
  * e.g., the stimulation rule is directly coded in Python, so adjustments require code change.  (We typically save the real-time tracker code with the experiment to have a record what code ran the experiment.)
* also, most of SkinnerTrax's features are command-line options; the main purpose of the GUI is to look at the experiment
