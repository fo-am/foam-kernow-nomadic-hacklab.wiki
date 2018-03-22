Sometimes using a microcontroller is overkill - you can do a lot with a handful of basic components. Analogue circuits like these can be used for creating sound, controlling motors and sequencing lights without any programming required.

You can tweak these circuits using the browser based simulator in the links.

## Simplest oscillator

This is the simplest audio oscillator, (ab)using a digital chip (40106 hex inverter) to provide a square wave output by feeding an inverter into itself causing it to switch itself on and off. The resistor and capacitor provide a delay, and can be tuned for different frequencies. Use a light dependant resistor to make a light synth! Using the 40106, you can build 6 oscillators from one chip.

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/analogue/circuits/osc.png)

[Simulate this](http://www.falstad.com/circuit/circuitjs.html?cct=$+1+0.000005+10.20027730826997+50+5+43%0Ar+160+240+304+240+0+1000%0Ac+160+240+160+320+0+0.000009999999999999999+0.001%0Ag+160+320+160+352+0%0AO+304+192+352+192+0%0Aw+304+192+304+240+0%0Aw+160+192+160+240+0%0A183+160+192+304+192+0+0.5+1.66+3.33%0Ao+3+64+0+4098+5+0.1+0+1%0A)

More on [linking these together (using diodes) here](http://fluxmonkey.com/electronoize/40106Oscillator.htm).

## Low pass filter

Square waves can become boring, so to convert them into triangle waves we can remove some high frequencies with a low pass filter:

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/analogue/circuits/lowpass.png)

[Simulate this](http://www.falstad.com/circuit/circuitjs.html?cct=$+1+0.000005+10.20027730826997+50+5+43%0Ar+144+224+224+224+0+1000%0Ac+224+224+224+336+0+0.000009999999999999999+0.001%0AR+144+224+96+224+0+2+40+5+0+0+0.5%0Ag+224+336+224+368+0%0Aw+224+224+368+224+0%0AO+368+224+416+224+0%0Ao+2+64+0+4098+5+0.025+0+2+2+3%0Ao+5+64+0+4098+5+0.1+1+1%0A)

## High pass filter

A high pass filter removes the low frequencies from a signal and allows the high frequencies (the sudden changes) to pass, when given a squarewave input it results in a different wave form like this:

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/analogue/circuits/highpass.png)

[Simulate this](http://www.falstad.com/circuit/circuitjs.html?cct=$+1+0.000005+10.20027730826997+50+5+43%0Ar+224+336+224+224+0+1000%0Ac+224+224+144+224+0+0.000002+-2.802210958536943%0AR+144+224+96+224+0+2+40+5+0+0+0.5%0Ag+224+336+224+368+0%0Aw+224+224+368+224+0%0AO+368+224+416+224+0%0Ao+2+64+0+4098+5+0.025+0+2+2+3%0Ao+5+64+0+4098+10+0.1+1+1%0A)

More DIY synth building explanations [on this YouTube channel](https://www.youtube.com/channel/UC0Hu_QzAeI-gEg1s0pCeV4w/videos).

## BEAM robotics

> a style of robotics that primarily uses simple analogue circuits, such as comparators, instead of a microprocessor in order to produce an unusually simple design. While not as flexible as microprocessor based robotics, BEAM robotics can be robust and efficient in performing the task for which it was designed. BEAM robots may use a set of the analog circuits, mimicking biological neurons, to facilitate the robot's response to its working environment.

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/analogue/beam/BEAMbot_067.jpg)

Analogue BEAM robot that moves around by harvesting solar power [more pics here](http://www.m27.com/projects/beam/)

[More here](http://solarbotics.net/)
