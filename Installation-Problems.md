#getteletext doesn't get copied
When you try to load getteletext you get an error that might say "unable to establish ssl connection". This can be caused by a lack of internet connection. Type ifconfig. You should see a sensible address under wlan or eth0. If not you should try a wired connection or configure the WiFi settings.

If it has a proper IP address and the Pi can access websites but the script still does not load it could be a DNS problem. Your ISP may have a DNS problem. You can change nameservers to see if this fixes it.
edit

    sudo nano /etc/resolv.conf

and put this text in

    nameserver	8.8.8.8 
    nameserver	8.8.4.4

Some versions of Linux will overwrite resolv.conf so it won't work. In that case look up the procedure for your operating system.

#No Text?
What to do if you don't see any teletext?
1. You can not use a monitor because that will allow the Pi to run in the wrong resolution. Only use a TV. If you see the VBI dots at the top of the screen and it only goes about half way across the screen then you are in high resolution mode.

1. Can you see the Rasbian desktop? It is a giant Raspberry or a photo background? If not then try these things:
1. The SCART switch must be set to IN
1. The red plug should go into the Yellow socket on the SCART
1. The TV should be set to the correct AV channel. It should show the Rasbian desktop before you switch the TV to teletext mode. 