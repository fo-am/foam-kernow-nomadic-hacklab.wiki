Sometimes using a microcontroller is overkill - you can do a lot with a handful of simple components. Analogue circuits like these can be used for creating sound, controlling motors and sequencing lights without any programming required. A lot of the time you can "tune" them to do what you need, simply by trying out different value components until you get the required result.

I've added links to an online circuit simulator for each of these so you can tweak them a bit without needing to build anything.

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

## Resonant low pass filter

Getting into acid techno sounds and more complex filtering - this uses an "op amp", a chip originally used to build analogue computers, and really common now for this sort of thing. If you like this sort of thing, you can find more DIY synth building explanations [on e.g. this YouTube channel](https://www.youtube.com/channel/UC0Hu_QzAeI-gEg1s0pCeV4w/videos). Also [this book on handmade electronic music](http://www.nicolascollins.com/handmade.htm).

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/analogue/circuits/resonantfilter.png)

[Simulate this](http://www.falstad.com/circuit/circuitjs.html?cct=$+1+0.000005+15.472767971186109+50+5+50%0AR+112+192+64+192+0+2+40+5+0+0+0.5%0Aa+256+176+368+176+0+15+-15+1000000+3.8727777493064526+3.872855011222551%0Aw+368+176+448+176+0%0Aw+256+96+256+160+0%0Ar+176+192+256+192+0+500%0Ac+176+192+176+240+0+0.0000010000000000000002+-5.813152528468354%0Ar+112+192+176+192+0+1000%0Aw+176+240+176+304+0%0Aw+176+304+368+304+0%0Aw+368+304+368+176+0%0Aw+368+176+368+96+0%0Ar+256+96+176+96+0+1000%0Ag+176+96+176+128+0%0A174+256+96+352+80+0+1000+0.005+Resonance+control%0Aw+368+96+352+96+0%0Aw+256+96+256+64+0%0Aw+256+64+304+64+0%0Aw+304+64+304+80+0%0Ac+256+192+256+240+0+7e-7+3.872855011222551%0Ag+256+240+256+272+0%0Ao+0+64+0+4099+10+0.025+0+2+0+3%0Ao+2+64+0+4099+20+0.00009765625+1+2+2+3%0A)

## BEAM robotics

> a style of robotics that primarily uses simple analogue circuits, such as comparators, instead of a microprocessor in order to produce an unusually simple design. While not as flexible as microprocessor based robotics, BEAM robotics can be robust and efficient in performing the task for which it was designed. BEAM robots may use a set of the analog circuits, mimicking biological neurons, to facilitate the robot's response to its working environment.

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/analogue/beam/BEAMbot_067.jpg)

Analogue BEAM robot that moves around by harvesting solar power [more pics here](http://www.m27.com/projects/beam/)

[More here](http://solarbotics.net/)
