Welcome to the vbit-pi-stream wiki!

NOTE: VBIT2 supersedes vbit-pi-stream. New installations should use the instructions in the
[VBIT2 Wiki](https://github.com/peterkvt80/vbit2/wiki)

Carry on if you want to use vbit-pi-stream instead. It will still work.

# What is vbit-pi-stream?

It is a teletext system for Raspberry Pi. If you want to relive the days of teletext on your old TV then this is for you.

VBI stands for Vertical Blanking Interval, 

T stands for Teletext,

Stream is how VBIT delivers teletext.

The stream is fed into raspi-teletext and the result is a teletext embedded into the composite video output of the Raspberry Pi.

# Installation
Install Rasbian from NOOBS or as directed on the Raspberry Pi site.
Get your Pi online. Use a network cable into your router. If you have WiFi then select it from the menu and configure it with your WiFi passcode.
* Open a console window
* `cd ~`
* `wget -N https://raw.githubusercontent.com/peterkvt80/vbit-pi-stream/master/getteletext`
* `sudo chmod +x getteletext`
* `./getteletext`
If everything goes according to plan vbit is now installed along with two sets of pages

./go
will start the system. If you have just done a new install then reboot now so that your Pi will boot in SDTV mode. 

## Time offset
Raspberry Pi uses UTC (GMT) which is not always what you want. You can set your local time. Select Menu->Preferences. Raspberry Pi Configuration. Localisation. Set Timezone. Then set Europe/London or whereever you happen to be.

## Pages source
To choose what directory of pages vbit will use, edit the `go` script to change the `PAGESDIRECTORY` variable
For example to use the _Teefax_ pages downloaded by the install script the line should read `PAGESDIRECTORY=$HOME/teletext`. `PAGESDIRECTORY=$HOME/Pages` for the ITV Teletext example pages.
 
The system should be showing a selection of archive pages from ITV. To continue installing the Teefax service, please select the Teefax wiki page.

## Service configuration
On startup VBIT looks for a config file `vbit.conf` in the active page files directory. `example-vbit.conf` has examples of each setting to get you started and is copied to `vbit.conf` by the installation script. If no config file is found, or a setting is not specified, VBIT will use the built in default settings for the teletext service.