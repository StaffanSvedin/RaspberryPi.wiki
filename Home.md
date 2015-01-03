Welcome to my RaspberryPi heat pump wiki!  


Project description:
====================  
My first project is to build a replacement for  
the broken gsm-inceterface on my heat-pump (hp).  

Milestone 1: buy hardware, install s/W platform  
Milestone 2: search net for similar projects  
Milestone 3: decide language & db  
Milestone 4: decide update plan for platform  
Milestone 5: design s/w, implement & test  


Milestone 1: buy hardware, install s/W platform
------------
hardware:
=========  
buy pi+cabinet+4GB - check 2013-10-22  
install os  - check 2013-10-22 (first reboot after NOOBS install failed, power off-on, ok)  
boot w display, kbd & mouse - check 2013-10-22  
boot w wired network - check 2015-01-01
update os - check 2015-01-02
  format SD card:
    sdcard.org formatter downloaded and installed on mac
    4GB card quick formatted
  copy noob to card:
    downloaded noob torrent
    downloaded and installed bit torrent client on mac (utorrent)
    downloaded noob
    copied noob to sdcard (761,9 MB)
  finalize installation (@first boot on raspberry pi)
    low on memory after update (only possible to install raspbian, very low on memory on 4GB card)
update os on 8GB card - check 2015-01-03

boot w wlan - ?  
buy I/O board - check 2014-xx-xx 
connect i/o-board  
test function of outputs  

connect with huawei E1750 (Telia prepaid)  
http://shkspr.mobi/blog/2012/07/3g-internet-on-raspberry-pi-success/  
http://raspberry.arctics.se/2013/03/30/ansluta-ett-3g-usb-modem-till-raspberry-pi/  

battery powered ups  



Milestone 2: search net for similar projects
------------ 
started 2015-01-01
found "i also install gammu, when i run gammu getallsms i saw all the incoming messages frommy dongle."
in post by azzurogr » Fri Dec 26, 2014 8:06 pm
sounds like something worth looking into...
Google for 'python read sms gammu' gives heaps of results


Milestone 3: decide language & db  
------------
started 2015-01-01
Aiming at a high level language, after browsing the web for a while, for RaspberryPi
it seems natural with Python.
A useful library to include for managing SMS from Huawei E1750 is Gammu.
Gammu manual:
http://wammu.eu/docs/manual/#

DB to incorporate with Raspbian, Python and Gammu: MySQL, PostgreSQL? (need a small implementation).

by ben_nuttall » Tue Jun 10, 2014 5:29 pm
I've written a usage guide for getting started with Python: http://www.raspberrypi.org/documentation/usage/python


Milestone 4: decide update plan for platform  
------------
installed   2013-10-22
updated     2015-01-02   low on memory after upgrade on 4GB
updated     2015-01-03   changed to old 8GB SD-HC card
next planned update 2015-07-01


Milestone 5: design s/w, implement & test  
------------
Milestone 5 consists of several phases.  
Each phase should be developed and tested separately.  

phase 1: Connect with GSM unit  
phase 2: Send SMS to GSM unit  
phase 3:   -"- and receive it into db  
phase 4: Send SMS from GSM unit  
phase 5:   -"- take data from db  
phase 6: Activate relay outputs  
phase 7:   -"- according to received SMS  


The interface should:  
 - have relay switches to be able to control the hp settings:  
    - power-on/off  
    - different operating modes (10 degrees or normal temperature)  
 - have a/d-inputs to facilitate the connection of temperature sensors  
 - have digital inputs to facilitate connection of:  
    - humidity sensor  
    - sensors for manually override of  
       - water pump  
       - water heating  
       - outdoor illumination  


Software:
=========  
db to store sms addresses and logged data  
log power-fail  
log power back to normal  
log temperature indoor  
log temperature outdoor  
log temperature water  
log humididty indoor  
turnon/log hp +20C  
turnon/log hp +10C  
 turnoff/log hp off  
turnon/log waterpump  
turnoff/log waterpump  
turnon/log heated water  
turnoff/log heated water  
turnon/log outdoor illumination  
turnoff/log outdoor illumination  