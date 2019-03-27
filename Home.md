## Welcome to the DE10-Standard Edition of MiSTer - Main_MiSTer!

**MiSTer Cores ported to Altera DE10-Standard FPGA Board** (Cyclone V) 

DE1-Standard is a rich hardware to run MiSTer and Cores, which means you just need a micro SD card and no need for any memory expansion or vga/audio expansion board.

This port leverages all built-in hardware capabilities of the board:
* integrated 64mb SDRAM
* VGA Output
* Audio output
* 2x Standard USB connectors

All ported and tested cores for DE10-Standard (other hw in progress) will be available under this Wiki

![MiSTer-DE10-Standard](https://user-images.githubusercontent.com/48863050/55107010-8e294600-50d0-11e9-8718-ee592f3e6f1a.jpg)

Due to a larger FPGA, bigger systems can be created. It's also possible to add more support from ARM side. For example TZX tape format can be parsed on ARM and then send to FPGA. Firmware is not limited by code size or available RAM. It'e even possible to emulate some parts of system on ARM which is not available in FPGA (so-called hybrid emulator).

MiSTer scales original video resolution to a standard HDMI resolution (usually 1280x720p60), so you don't need to look for some ancient monitor with VGA input supporting non-standard resolution and frame rates. For purists VGA is still available and it outputs original video resolution.

## How does it work?

This project brought to you by
http://www.modernhackers.com