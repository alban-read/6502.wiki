# The F256Jr (65C02) Micro Computer from Foenix Retro Systems

_Note there is also a 6809 variant of this computer._

This computer is a 65C02 based micro, with a Foenix Retro Systems TinyVicky chipset implemented in the FPGA.

**Summary **

The computer includes
A 65C02 at 6.25Mhz, slots for 2x SID chips, a slot for an extra 256K ram, DVI, IEC, Serial, a USB debug port, a JTAG port.

TinyVicky provides multiple layers of graphics that overlap with transparency
The graphics layers can be enabled as required.

Including

* An 80x60 text mode
* 2 x 320x240 256 colour bitmap
* 64 x 32x32 256 colour sprites.
* 3 x Tile Layers, made of 256 colour tiles.
* Multiple colour lookup tables.

Sound

A Codec
2 x PSG

Additional useful features

* MMU control over the 256k RAM, 256K flash that can be mapped into the 64k CPU address space
* DMA rectangle fill and copy 
* An address calculator
* An integer maths block for multiplication and division


Updates to the FPGA are loaded using a USB blaster over the Mini-USB port.

Code can be cross developed using Assembler, or C, then quickly loaded and run over the USB DEBUG port.






