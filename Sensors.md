Sensors are for finding out about the world and providing human input and control.

## Digital sensors

These provide digital signals - on/off all like a simple switch. They need 'pull up resistors' to work properly with digital inputs on your microcontroller or Raspberry Pi.

* Pushbutton switch - connects when pressed
* Toggle switch - can be latched
* Microswitch - v sensitive, for e.g. robotics
* Reed switch - simple magnetic switch
* Hall effect sensor - detects polarity of magnetic field
* Vibration sensor
* Tilt switch

## Analogue sensors

All these vary resistance across two pins - use with analogue inputs to read em. You can use these to control things directly, or threshold them to trigger events. Sometimes these will need calibrating to get usable data.

* Potentiometer/variable resistor (Pots) - come in rotary or slider forms
* Pressure sensor 
* Bend/force sensor
* Light Dependant Resistor (LDR)
* Photo-diode (kinda the reverse of an LED)
* Thermistor 
* Stretch sensor
* Galvanic skin response (GSR) - like lie detectors in the movies and the CIA

## Complex sensors

These require serial communication and contain their own processors - not super complicated as a lot of examples online you can use.

* Digital thermometer
* Accelerometer
* Digital compass
* GPS
* Realtime clock - uses a battery to keep the time when the device is powered down.
* Heardrate monitor
