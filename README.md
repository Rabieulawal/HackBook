# Hackbook 

Hackbook is a platform to convert any SBC (single board computer) into a laptop.

<img width="920" height="650" alt="image" src="https://github.com/user-attachments/assets/c65345d8-840f-4bfb-b000-3c3b72e56605" />

## The features 

The motherboard contains the features required to run a SBC and also to run a laptop.

1.  USB-PD input
2.  USB-PD output
3.  USB HUB
4.  Battery charging curcuit
5.  Battery potection 
6.  Battery and charger power shifting
7.  Keyboard
8.  Programable MCU with LED output
9.  Battery and normal power monitoring
10. USB breakouts for external WiFi, Speakers and other outputs.
11. Keyboard with Custom Linux style keyboard layout.

## How things work

### Power

The laptop uses USB-C PD with support upto 20V to get power which is then directly used to power the charging for the battery with the BAT_5V rail.
The power is then converted into 12V using a Buck-Boost convertor with a O-Ring which will use USB-C or which to battery if it is absent automatically, the O ring uses Ideal diodes with mofsets to minimise voltage drop and increse effeiency.
The power is then converted into 5V to power the USB and an IC with an ingergrated Buck will power the USB-C power port which will give USB-PD out.
A buck will also be able to provide power at 5V with high current for SBCs which require that.

### Battery

The motherboard contains a battery protection circuit and IC and also a battery charging curcuit and IC. the power given to the battery for charging is given directly from the USB so in case the battery is being used it will not charge itslef and overheat. 

### USB hub

The usb hub supports USB 2.0 and breaks out 7 Ports 3 of which are exposed outside while the rest 4 are reserved for internal features.

### power monitoring

An IC monitors the current and voltage of the battery and the total load which is fed to the MCU which can provide output via LEDs arrording to the need.

### The rest

I cant explain everything here so you should look at the first page of the Schematic which will have a block diagram telling everything.

## images

<img width="1117" height="766" alt="image" src="https://github.com/user-attachments/assets/47c1539b-37ff-4716-8b43-b57ea9376f94" />

<img width="1087" height="441" alt="image" src="https://github.com/user-attachments/assets/22a70b8b-00da-424e-a0d1-7d3c62c8cf2b" />



## Ai usage

I used AI for reading datasheets and knowing about pinouts or selecting parts.

### last words

I really appricaite you for reading all of this. This project was made for hackclub which the worlds biggest cominity for teen builders and coders. I would like to tanks the people who helped me make this project and especicaly my parents support and there help in this project. 

**made with Love by Rabie ul awal Age 15 from Pakistan**

Byweeee


