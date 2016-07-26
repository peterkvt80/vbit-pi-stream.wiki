Welcome to the vbit-pi-stream wiki!
# What is vbit-pi-stream?

It is a teletext system for Raspberry Pi.

VBI stands for Vertical Blanking Interval
T stands for Teletext
Stream is how VBIT delivers teletext.
The stream is fed into raspi-teletext and the result is a teletext embedded into the composite video output of the Raspberry Pi.

Install Rasbian from NOOBS or as directed on the Raspberry Pi site.
Get your Pi online. If you have WiFi select that from the menu and configure that.
* Open a console window
* sudo apt-get update
* sudo apt-get install git
* git clone https://github.com/peterkvt80/vbit-pi-stream.git /home/pi/vbit
* sudo nano /boot/config/txt, and enable this option: sdtv_mode=2
* cd ~
* wget http://www.teastop.co.uk/teletext/vbit/getteletext
* sudo chmod +x getteletext
* ./getteletext
Then
./go
will start the system 




Lots more stuff to follow including configuring your own Pi.
