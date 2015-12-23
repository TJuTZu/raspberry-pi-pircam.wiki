raspberry-pi-pircam

## Raspberry Pi motion detection IR Camera with IR lights

raspberry-pi-pircam-xlight.py is for controlling Raspberry Pi camera module
with PIR motion detector with external IR Lights

[[http://tjutzu.kapsi.fi/wp/wp-content/uploads/2015/10/RaspCam10.jpg]]

Camera shoot video as long movement is detected and take image every 10 minutes.
On application settings is set the reserved free disk space and software takes care it is keps free by removing old recordings.

### Requirement

* Raspberry Pi
* [Raspberry Pi noir camera] (https://www.raspberrypi.org/products/pi-noir-camera/)
* HC-SR501 Adjust Pyroelectric Infrared IR PIR Motion Sensor Detector
* 48 LED illuminator IR Infrared Night Vision

### Schema

Currently this git doesn't contain the description of electronics needed to run 12V IR light.

[[https://github.com/TJuTZu/raspberry-pi-pircam/blob/master/raspberry-pi-pircam-xlight.png]]

Schematic can be found also from my [web page] (http://tjutzu.kapsi.fi/wp/raspberry-pi-pircam-2/).

### Note!

Recordings are stored in /var/www on default configuration, change it if web server is not used

### Installation

Instructions and how to install Depian on SD card can be found from [raspberrypi.org] (https://www.raspberrypi.org/downloads/) pages

In this installation I am using _Rasbian Jessie Lite (2015-11-21)_

In this image SSH is enable by default so no Keyboard or display is needed for configuration which can be done directly by connecting Raspberry Pi through SSH.

SSH to raspberrypi, user pi, password raspberry

Configure Raspberry Pi (copy following command if you are not using English keyboard layout, finding "-" could be difficult if you don't know where it is on English keyboards)

    sudo raspi-config

On configuration part 5 use your own settings.

* 1: Expand filesystem
* 2: Change User Password: "New password"
* 5: Internationalization Options
 * I1: Change Locale: fi-FI.UTF-8 and set it as default
 * I2: Change TimeZone: Europe : Helsinki
 * I3: Change Keyboard Leyout: Generic 103-key : Other : Finnish : Finnish :Right Alt (AltGr) : No compose key 
* 6: Enable Camera: Enable
* 9: Advanced Options
 * A2: Hostname: raspcam
 * A4: SSH: Enable
*  Finish - Yes - reboot

It is good to update Raspberry Pi before installing additional componets
    
    sudo apt-get update
    sudo apt-get upgrade -y

Install picamera

    sudo apt-get install python-picamera -y

Application uses MP4Box to convert recorded .h264 files to .mp4
Install MP4Box:

    sudo apt-get install gpac -y

To be able to see recorded files trough web apache is needed Install apache:

    sudo apt-get install apache2 -y

Currently application saves recorded files by default in /var/www which is created during apache install.

I am using [Encode Explorer] (http://encode-explorer.siineiolekala.net/) to be able to access recorded files with web browser. To be aobe to use Encode Explorer PHP and PHP image processing needs to be installed.

Install PHP:

    sudo apt-get install php5 libapache2-mod-php5 -y


Install PHP image prosessing:

    sudo apt-get install php5-gd -y


Restart apache

    sudo service apache2 restart

Copy encode-explorer into /var/www/cam directory

Get [Encode Explorer] (http://encode-explorer.siineiolekala.net/) directly from git, remove index.html from www root since it is no longer needed

    wget https://github.com/marekrei/encode-explorer/archive/master.zip
    unzip master
    sudo cp encode-explorer-master/index.php /var/www/html/
    sudo rm /var/www/html/index.html
    rm master.zip

modify index.php according to instructions given on [Encode Explorer] (http://encode-explorer.siineiolekala.net/) pages

    sudo nano /var/www/index.php

If you would like to get access log first create empty log file

    sudo nano /var/www/html/.log.txt

and set it writable for all

    sudo chmod 766 /var/www/html/.log.txt

### Get raspberry-pi-pircam

    wget https://github.com/TJuTZu/raspberry-pi-pircam/archive/master.zip
    unzip master.zip
    rm master.zip
    cd raspberry-pi-pircam-master

edit raspberry-pi-pircam settings

    nano raspberry-pi-pircam-xlight.ini
press ctril-x, Yes and Enter to save changes

Test if everything works

    sudo python raspberry-pi-pircam-xlight.py

### Make application start automatically on RPi startup

Edit RC.local

    sudo nano /etc/rc.local

Before **exit 0** add 

    # Start raspberry-pi-pircam.py
    python /home/pi/raspberry-pi-pircam-master/raspberry-pi-pircam-xlight.py &

and reboot

    sudo reboot

I am also using [[cron|crontab]] to update dynamic address periodically and [[samba share|samba-share]]