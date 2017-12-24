Welcome to the Oil-Tank-Meter wiki!

Asked my wife to be in charge of heating oil, but she doesn't like going to the basement to check the level. Additionally, the gauge on the tank has poor resolution and accuracy. Goal is to get a more convenient, reliable, automatable way to get fuel level.  

Meter is an ultrasonic range sensor. The one used in this project is Arrela Hc-sr04. The sensor is embedded in a 2" pvc cleanout plug which replaces the manual gauge. 

The meter takes a few samples from the sensor, and if stable, records it to a sqlite3 database. This database is accessed by a python cgi script to display the webgui.



Resources:
https://www.modmypi.com/blog/hc-sr04-ultrasonic-range-sensor-on-the-raspberry-pi
http://raspberrywebserver.com/cgiscripting/rpi-temperature-logger/


