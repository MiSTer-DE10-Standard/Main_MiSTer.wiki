## Welcome to the DE10-Standard Edition of MiSTer - Main_MiSTer!

**MiSTer Cores including VIP versions ported to Altera DE10-Standard FPGA Board** (Cyclone V) 

DE10-Standard is a rich hardware to run MiSTer Menu and VIP version Cores including scandoubler, which means you just need a micro SD card and no need for any memory expansion or vga/audio daughter boards.

This port leverages all built-in hardware capabilities of the board:
* integrated 64mb SDRAM
* VGA Output
* Audio output
* 2x Standard USB connectors

All ported and tested cores for DE10-Standard will be available under this Wiki main index page.

![MiSTer-DE10-Standard](https://user-images.githubusercontent.com/48863050/55107010-8e294600-50d0-11e9-8718-ee592f3e6f1a.jpg)

![MiSTer-DE10-Standard-pinout](https://user-images.githubusercontent.com/48859672/55236479-50dbca00-5230-11e9-9db0-d009b119f8e2.jpg)

DE10-Standard is a large FPGA, big systems can be created. It's also possible to add support from ARM side. For example TZX tape format can be parsed on ARM and then send to FPGA. Firmware is not limited by code size or available RAM. It'e even possible to emulate some parts of system on ARM which is not available in FPGA (so-called hybrid emulator).

DE10-Standard port of MiSTer scales original video resolution to a standard VGA resolution (usually 1280x720p60), so you don't need to look for some ancient low HZ monitor. (you will have to enable scaler mode in MiSTer.ini)

## How does it work?

**1. You need to set the dip switches on the board to the following position**

You can find the dip switches on the bottom-left corner:

<img width="762" alt="MiSTer-DE10-Standard-DIP-switches1" src="https://user-images.githubusercontent.com/48863050/55109151-6ab4ca00-50d5-11e9-8bab-938d6fcbe436.png">
 
 

Zoomed dip switch status:

<img width="330" alt="MiSTer-DE10-Standard-DIP-switches2" src="https://user-images.githubusercontent.com/48863050/55109216-93d55a80-50d5-11e9-976a-3ac99f1fdc87.png">

If you miss this step your board is not able to boot-up from the SDCard and not able to load the menu.rbf file and your video output will be blank.

**2. Slide Switches to high position**


You need to set to high / up position all slide switches:


<img width="750" alt="Slide-Switches" src="https://user-images.githubusercontent.com/48859672/55659688-01366900-5803-11e9-8dfb-a2b4f4a51acb.PNG">



**3. Micro SD card for the project**

Tested cards: Kingston/Sandisk 8/12/32gb micro sd.

**4. Download SD-Installer-Win64_MiSTer latest release and install to the SD Card**

[SD-Installer-Win64_MiSTer](https://github.com/MiSTer-DE10-Standard/SD-Installer-Win64_MiSTer)

**5. Configure /media/fat/config/MiSTer.ini**

You have to configure the basic things, at least vga scaler mode in order to see picture on a standard VGA monitor and volumectl, otherwise the sound volume will be too high and it will cause audio distortion for Wolfson audio chip on DE10-Standard.

[Recommended DE10-Standard MiSTer.ini](https://github.com/MiSTer-DE10-Standard/Main_MiSTer/blob/master/MiSTer.ini)

[MiSter.ini wiki page](https://github.com/MiSTer-DE10-Standard/Main_MiSTer/wiki/Configuration-Files)


**6. Download Menu_Mister (Boot Menu) and copy to the memory card / overwrite existing menu.rbf file**

Download the latest [Menu Core](https://github.com/MiSTer-DE10-Standard/Menu_MiSTer) to the MiSTer_Data windows partition of your Micro SD card and rename the release file for example menu_20XXXXXX.rbf filename format to simply menu.rbf and overwrite existing menu.rbf file on the SD Card.

**7. Download the wished DE10-standard compatible Cores and copy to the memory card partition**

You can find core list on the right sidebar box.

[DE10-Standard ported Cores](https://github.com/MiSTer-DE10-Standard/Main_MiSTer/wiki/_Sidebar)


This project brought to you by
http://www.modernhackers.com