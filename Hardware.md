We have used SkinnerTrax with different chamber and LED controller designs.  Here we give a brief overview of the design files for the chambers and LED controllers used in our upcoming paper "A functional division of _Drosophila_ sweet taste neurons that is value-based and task-specific."  The paper uses the term **SkinnerSys** to refer to the complete optogenetic stimulation system consisting of hardware and software.

## [Chambers](../blob/master/chambers/Mastercam)

We had our chambers made by Duke's Physics Shop based on hand-drawn sketches specifying the design.  The shop uses [Mastercam](https://www.mastercam.com/), and the [chambers directory](../blob/master/chambers/Mastercam) contains the shop's Mastercam files for the chambers and the chamber stand.  The chamber stand also holds the LED controller board and cameras.

<img src="img/SkinnerSys.jpg" width="400"/>
<!--- [[img/SkinnerSys.jpg]] -->

## [LED controller boards](../blob/master/boards/Disco)

The layout for our LED controller boards was done using Mentor Graphics (Siemens) [PADS](https://eda.sw.siemens.com/en-US/pcb/pads/).  The [boards directory](../blob/master/boards/Disco) contains schematic, layout, and Gerber files for our "Disco" board.  We had the boards assembled by [ProTronics](http://protronics-inc.com/) and had used [this page](http://yanglab.pbworks.com/PCB-Info) to communicate additional details on design and assembly.

For the code controlling the Disco board, see the [[Installation page|Installation#arduino-code]].
