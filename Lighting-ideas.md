Controlling lighting from a Arduino or Raspberry Pi can be tricky as you only have 5V, and the IO pins can provide enough current for a few low power LEDs, but not enough for really bright lights. Using 240V is not allowed, so we need to look at other options for controlling lighting.

## NeoPixels

NeoPixels are very bright LEDs, are safe as they are powered only using the standard 5V and controlled via serial messages using a single pin. You can control hundreds of lights this way, and control their colour too - enough certainly for prototypes and with a lot of flexibility for trying out different ideas.

* [The Adafruit Neopixels guide](https://learn.adafruit.com/adafruit-neopixel-uberguide/the-magic-of-neopixels)
* [Arduino Neopixels basics](https://create.arduino.cc/projecthub/glowascii/neopixel-leds-arduino-basics-126d1a)
* [Neopixels on the Raspberry Pi](https://learn.adafruit.com/neopixels-on-raspberry-pi/overview)

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/components/neopixel.jpg)

## Switching higher currents

Some options for driving things that have higher current needs:

* Use a motor driver hat/shield if you have one instead of the pin directly.
* You can cheaply use transistors as electronic "switches" [that can draw higher currents](https://learn.sparkfun.com/tutorials/transistors/applications-i-switches)
* Obtain a [relay hat/shield](https://www.bc-robotics.com/shop/raspberry-pi-4-channel-relay-hat/) (see below) - these are magnetic switches with an electromagnet that can be driven by a microcontroller pin that is electrically separate from the switch circuit, so it can switch a different supply (e.g. 12V)

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/components/Relay_Shield_L_v3.0.jpg)

