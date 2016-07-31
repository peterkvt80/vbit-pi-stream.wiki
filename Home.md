Welcome to the vbit-pi-stream wiki!
# What is vbit-pi-stream?

It is a teletext system for Raspberry Pi. If you want to relive the days of teletext on your old TV then this is for you.

VBI stands for Vertical Blanking Interval
T stands for Teletext
Stream is how VBIT delivers teletext.
The stream is fed into raspi-teletext and the result is a teletext embedded into the composite video output of the Raspberry Pi.

# Installation
Install Rasbian from NOOBS or as directed on the Raspberry Pi site.
Get your Pi online. If you have WiFi select that from the menu and configure that.
* Open a console window
* `sudo nano /boot/config/txt`, and enable this option: `sdtv_mode=2`
* `cd ~`
* `wget https://raw.githubusercontent.com/peterkvt80/vbit-pi-stream/master/getteletext`
* `sudo chmod +x getteletext`
* `./getteletext`
If everything goes according to plan vbit is now installed along with two sets of pages

./go
will start the system 

To choose what directory of pages vbit will use, edit the `go` script to change the `PAGESDIRECTORY` variable
For example to use the _Teefax_ pages downloaded by the install script edit the line to read `PAGESDIRECTORY=~/teletext`. This installation creates two sets of pages, ~/Pages is a selection of archive pages. ~/teletext is Teefax.
 
Lots more stuff to follow including configuring editing the vbit config file and configuring your own Pi.
