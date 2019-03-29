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

Due to a larger FPGA, bigger systems can be created. It's also possible to add more support from ARM side. For example TZX tape format can be parsed on ARM and then send to FPGA. Firmware is not limited by code size or available RAM. It'e even possible to emulate some parts of system on ARM which is not available in FPGA (so-called hybrid emulator).

DE10-Standard port of MiSTer scales original video resolution to a standard VGA resolution (usually 1280x720p60), so you don't need to look for some ancient monitor low HZ monitor. (you will have to enable scaler mode in MiSTer.ini)

## How does it work?

**1. You need to set the dip switches on the board to the following position**

You can find the dip switches on the bottom-left corner:

<img width="762" alt="MiSTer-DE10-Standard-DIP-switches1" src="https://user-images.githubusercontent.com/48863050/55109151-6ab4ca00-50d5-11e9-8bab-938d6fcbe436.png">
 
 

Zoomed dip switch status:

<img width="330" alt="MiSTer-DE10-Standard-DIP-switches2" src="https://user-images.githubusercontent.com/48863050/55109216-93d55a80-50d5-11e9-976a-3ac99f1fdc87.png">

If you miss this step your board is not able to boot-up from the SDCard and not able to load the menu.rbf file and your video output will be blank.

**2. Micro SD card for the project**

Tested cards: Kingston/Sandisk 8/12/32gb micro sd.

**3. Download SD-Installer-Win64_MiSTer latest release and install to the SD Card**

[SD-Installer-Win64_MiSTer](https://github.com/MiSTer-DE10-Standard/SD-Installer-Win64_MiSTer)

**4. Configure /media/fat/config/MiSTer.ini**

You have to configure the basic things, at least vga scaler mode in order to see picture on a standard VGA monitor and multimedia, otherwise the sound volume will be too high and it will cause audio distortion for Wolfson audio chip on DE10-Standard.

The following is a recommended DE10-Standard MiSTer.ini config:

`[MiSTer]`

`key_menu_as_rgui=0     ; set to 1 to make the MENU key map to RGUI in Minimig (e.g. for Right Amiga)`

`forced_scandoubler=1   ; set to 1 to run scandoubler on VGA output always (depends on core).`

`ypbpr=0                ; set to 1 for YPbPr on VGA output.`

`composite_sync=0       ; set to 1 for composite sync on HSync signal of VGA output.`

`vga_scaler=1           ; set to 1 to connect VGA to scaler output.`

`hdmi_audio_96k=0       ; set to 1 for 96khz/16bit HDMI audio (48khz/16bit otherwise)`

`keyrah_mode=0x18d80002 ; VIDPID of keyrah for special code translation (0x23418037 for Arduino Micro)`

`volumectl=1            ; enable audio volume control by multimedia keys`

`vscale_mode=0          ; 0 - scale to fit the screen height.`
                       `; 1 - use integer scale only.`
                       `; 2 - use 0.5 steps of scale.`
                       `; 3 - use 0.25 steps of scale.`
`vscale_border=0        ; set vertical border for TVs cutting the upper/bottom parts of screen (1-99)`

`;bootscreen=0          ; uncomment to disable boot screen of some cores like Minimig. `

`;mouse_throttle=10     ; 1-100 mouse speed divisor. Useful for very sensitive mouses`

`rbf_hide_datecode=0    ; 1 - hides datecodes from rbf file names. Press F2 for quick temporary toggle`

`;menu_pal=1             ; 1 - PAL mode for menu core`

`; USER button emulation by keybaord. Usually it's reset button.`

`; 0 - lctrl+lalt+ralt (lctrl+lgui+rgui on keyrah)`

`; 1 - lctrl+lgui+rgui`

`; 2 - lctrl+lalt+del`

`; 3 - same as 0 (lctrl+lalt+ralt on keyrah)`

`reset_combo=0`

`dvi_mode=0             ; set to 1 for DVI mode. Audio won't be transmitted through HDMI in DVI mode.`

`; 0 - 1280x720@60`

`; 1 - 1024x768@60`

`; 2 - 720x480@60`

`; 3 - 720x576@50`

`; 4 - 1280x1024@60`

`; 5 - 800x600@60`

`; 6 - 640x480@60`

`; 7 - 1280x720@50`

`; 8 - 1920x1080@60`

`; 9 - 1920x1080@50`

`;10 - 1366x768@60`

`;11 - 1024x600@60`

`;`
`; custom mode: hact,hfp,hs,hbp,vact,vfp,vs,vbp,Fpix_in_KHz`

`;video_mode=1280,110,40,220,720,5,5,20,74250`

`;video_mode=1`

`; set to 1-10 (seconds) to display video info on startup/change`

`;video_info=10`

`; Set to 1 for automatic HDMI VSync rate adjust to match original VSync.`

`; Set to 2 for low latency mode (single buffer).`

`; This option makes video butter smooth like on original emulated system.`

`; Adjusting is done by changing pixel clock. Not every display supports variable pixel clock.`

`; For proper adjusting and to reduce possible out of range pixel clock, use 60Hz HDMI video`

`; modes as a base even for 50Hz systems. `

`;vsync_adjust=2`

`; These parameters have the same format as video_mode.`

`; You need to supply both PAL and NTSC modes if you want vsync_adjust to switch between`

`; predefined modes as a base. This will reduce the range of pixel clock.`

`;video_mode_ntsc=0`

`;video_mode_pal=7`


**5. Download Menu_Mister (Boot Menu) and copy to the memory card / overwrite existing menu.rbf file**

Download the latest [Menu Core](https://github.com/MiSTer-DE10-Standard/Menu_MiSTer) to the MiSTer_Data windows partition of your Micro SD card and rename the release file for example menu_20XXXXXX.rbf filename format to simply menu.rbf and overwrite existing menu.rbf file on the SD Card.

**6. Download the wished DE10-standard compatible Cores and copy to the memory card partition**

You can find core list on the right box.

[Minimig-AGA_MiSTer](https://github.com/MiSTer-DE10-Standard/Minimig-AGA_MiSTer)

[SNES_MiSTer](https://github.com/MiSTer-DE10-Standard/SNES_MiSTer)

This project brought to you by
http://www.modernhackers.com