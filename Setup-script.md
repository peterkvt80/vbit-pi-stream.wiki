#!/bin/sh

#vbit streaming 
sudo apt-get update
sudo apt-get install git
git clone https://github.com/peterkvt80/vbit-pi-stream.git /home/pi/vbit
cd /home/pi/vbit
make

#pages
mkdir /home/pi/Pages
mkdir /home/pi/teletext
cd /home/pi/Pages
rm -f pages.zip
wget -O pages.zip https://www.dropbox.com/sh/ue14zczs71zemuh/AAC_8OPbgZQCLb9HT4XwtEC7a?dl=1
unzip -o pages.zip

#raspi-teletext transmission
git clone https://github.com/ali1234/raspi-teletext.git /home/pi/raspi-teletext-master/
cd /home/pi/raspi-teletext-master/
make clean
make

