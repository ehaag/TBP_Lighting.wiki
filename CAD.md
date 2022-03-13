# CAD Files
This is just a quick description of the various files that are found in the pcb directory.



## PDFs
These are provided for convenience. Otherwise, KiCad and OpenOffice can open the actual design files.

* TBP_Protection_BOM.pdf -- Bill of materials for the project. It's broken up into three lists: protection board parts, other control unit parts, and lamp parts.

* TBP_Protection_FAssy.pdf -- Assembly drawing for the protection board. Shows which component goes where.

* TBP_Protection_Sch.pdf -- Schematic drawing for the protection board.



## CAD directory
These are the KiCad design files for the protection board. NOTE: These were created with KiCad 6.x, and cannot be opened with version 5.x or earlier. Note that there may be issues with missing footprints and/or symbols. If you run into this, open an issue and I'll try to help.

* TBP_Protection_Gerbs.zip -- If all that's needed is a new protection board, this is the easiest way to get one. Any board house will accept Gerbers.

* TBP_Protection.kicad_pcb -- PCB layout

* TBP_Protection.kicad_sch -- Schematic



## LTSpice directory
The main interesting thing in here is TBP_Protection_Sim.asc, which is an LTspice simulation of the protection board. The other files are just various libraries needed to run the simulation. 