#getteletext doesn't get copied
When you try to load getteletext you get an error that might say "unable to establish ssl connection". This can be caused by a lack of internet connection. Type ifconfig. You should see a sensible address under wlan or eth0. If not you should try a wired connection or configure the WiFi settings.

If it has a proper IP address and the Pi can access websites but the script still does not load it could be a DNS problem. Your ISP may have a DNS problem. You can change nameservers to see if this fixes it.
edit

    sudo nano /etc/resolv.conf

and put this text in

    nameserver	8.8.8.8 
    nameserver	8.8.4.4

Some versions of Linux will overwrite resolv.conf so it won't work. In that case look up the procedure for your operating system.