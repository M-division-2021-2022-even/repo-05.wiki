
 ## Image
![o clock ](https://blog.arduino.cc/wp-content/uploads/2022/04/F7J33XXL17V6TJS-1536x1152.jpg)

# How Does it work ?
After coming to the conclusion that the traditional analog clock just isn’t enough and the digital clock is too boring, Hans Andersson decided to make his own version that integrates both RGB LEDs and fiber optics to show the current time in a far more entertaining manner. Rather than moving a set of three hands around in a circle or toggling a bunch of digits, the “O-Clock” lights up a series of 60 slits in a hollow ring in red, green, and blue, as well as many other colors, to indicate the hour, minute, and second.

The O-Clock is composed of six segments that each have 10 cutouts. Underneath each one, a strand of side-emitting fiber optic filaments was run that carries the light from the WS2812B LED on the inside of the ring to the top and outer edge, which has the added benefit of diffusing the light in a clean way. Time is kept with the help of the ubiquitous DS3231 RTC module and it feeds the current time via I2C to an Arduino Nano, which also controls the LED strip. Instead of having an ugly button protrude from the clock, Andersson implemented a photoresistor that tells the Arduino when to change the animation based on ambient light level.

This clock uses side glow fiber optics to tell the time in a colorful way.
## COMPONENTS 
Side glow optic fiber 3 mm, 5m
WS2812 RGB LED strip, 60 LED/m, 1m
Arduino nano
DS3231 Real Time Clock Module
Resistor 330 Ω
Resistor 10 KΩ
Photo resistor (GL5539, 10 Lux:50-100 KΩ)
Electrolytic Capacitor 100uf
5V power cable with DC plug 5.5x2.1mm
Power supply 5V/2A
Screws and nuts M3x12mm, 12 pcs
Wires
Heat-shrink tubes
Hot glue

# MECHANISM 

Red/Green/Blue = Hour/Minute/Second.

The light comes från an LED strip that makes the fiber glow. But it also emits light at the ends and projects it on the wall.

A light sensor senses the ambient light in the room and automatically adjusts the intensity of the LEDs. The light sensor also doubles as a button where you can select which animation you want to use to display the time.

The clock is powered by an Arduino nano and it uses a ds3231 RTC to keep the time<br>
# VIDEO LINK  https://youtu.be/ZZIBVo69F24