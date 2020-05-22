### Affordable wireless mobile photo printing booth for personal/commercial purpose.

Works on a windows tablet like - [pipo](https://www.pipo-store.com/buy-pipo-tablet.html)
![](https://github.com/vanarova/PrintAPic-Minimal-Photo-Printing-kiosk/blob/master/Documentation/crc.jpg)

## Data flow diagram -
![](https://github.com/vanarova/PrintAPic-Minimal-Photo-Printing-kiosk/blob/master/Documentation/arch-1.jpg)

***

As shown in above diagram, The starred boxes are part of PrintAPic software consisting - a router, a webpage & a desktop application.

![](https://github.com/vanarova/PrintAPic-Minimal-Photo-Printing-kiosk/blob/master/Documentation/12.jpg)

# Demo Videos
[![Watch the video](https://i.imgur.com/vKb2F1B.png)](https://youtu.be/vt5fpE0bzSY)
![Watch the video](https://www.youtube.com/watch?v=3HFFzt7I3hc)
<iframe width="560" height="315" src="https://www.youtube.com/embed/3HFFzt7I3hc" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Configuring Raspberry PI as a router

# Steps to install headless PI zero + raspap + configure

1. download pi lite 
https://www.raspberrypi.org/downloads/raspbian/
2. Burn image with win32DiskImager to an SD card for Raspberry
3. make a file named : wpa_supplicant.conf inside boot directory, & paste below text

country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="[Your WIFI Name]"
    psk="[passphrase]"
}

4. create a file named ssh in same directory.
5. Open "Wireless network watcher" find ip of raspberry pi. (Wireless network watcher is a free app, can be downloaded for PC)
6. open putty (putty is a free S/W for PC) and connect to raspberry ip address.
7. Run: sudo apt-get update
8. To install raspap (Raspap is a open source application for Raspberry pi), Run : wget -q https://git.io/voEUQ -O /tmp/raspap && bash /tmp/raspap
9. Now connect raspwebui wifi and open 10.3.141.1 in browser, login: admin/secret, CHange wifi name and password to PrintAPic & 12345678 (Use some name & password here)
9. open file > etc/dnsmasq.conf by command > sudo nano dnsmasq.conf OR sudo vim dnsmasq.conf
Paste below lines --

domain-needed
interface=wlan0
dhcp-range=10.3.141.50,10.3.141.255,255.255.255.0,12h
address=/printapic.in/10.3.141.61
dhcp-host=[your computer's name],10.3.141.61

Note: In above lines, dhcp range is complete range of your intranet IP, see the last 3 numbers are used for range (50-255)
Note: for redirection all ips write address=/#/10.3.141.61, here change IP to your PC IP.

After performing above steps, Raspberry will route all traffic to your computer, if there is a IIS website hosted on your PC, you will be able to browse website, from any system/device which is connected with router. To test it, just connect your mobile with router and try to browse website.