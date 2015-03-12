# Steps 1 & 2: Arduino Headers

<img alt="" height="533" id="irc_mi" src="http://www.instructables.com/files/deriv/FZ0/5SN7/H05NT26I/FZ05SN7H05NT26I.LARGE.jpg" width="711" />


The first step in making an Arduino shield is to allow it to connect to the Arduino.
Since the Hackerling Shield comes with an Accelerometer pre-installed, you should be able to start using your shield as soon as you connect it! You will have the opportunity to program your Arduino after every stage of the assembly, or every 1 to 4 steps. Be sure to check out the program tab on every stage!

## Components

**About Headers**

![](https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/header_https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol.png)

A *pin header* (or simply *header*) is a form of electrical connector, often associated with <a href="http://en.wikipedia.org/wiki/Insulation-displacement_connector" title="Insulation-displacement connector">ribbon cable connectors</a>. It consists of one or more rows of pins<sup id="cite_ref-1"> [[http://en.wikipedia.org/wiki/Pin_header#cite_note-1][&#91;1&#93;]]</sup> typically spaced 0.1 inches (2.54 mm) apart, but sometimes 2 millimetres (0.079 in) or 0.05 inches (1.27 mm) is used as well.

In addition to being used to connect to a ribbon cable connector, pin headers often also function as recipients for <a href="http://en.wikipedia.org/wiki/Jumper_%28computing%29" title="Jumper (computing)">jumpers</a>. The most common jumper spacing is 0.1 inches (2.54 mm) spacing, though 2 millimetres (0.079 in) is sometimes used in smaller products.

<img align="bottom" alt="" height="165" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/header_pins.jpg?itok=6kChe9RD" width="220" />

*How it works:*

A header is just a piece of copper. It conducts signals.

*This Part:*

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/a_header1_0.JPG" rel="gallery-relation-119" title="119"><img alt="" height="94" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/a_header1_0.JPG?itok=UTKrs21v" title="" width="220" /></a>

These are the headers for the power and the analog inputs for the arduino. The power header gives the board power and ground, so electricity can flow. The analog inputs allow us to use devices like the potentiometer so we can control things much better.

*This Part:*

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/a_header2.JPG" rel="gallery-relation-118" title="118"><img alt="" height="143" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/a_header2.JPG?itok=A93vo90P" title="" width="220" /></a>

These are the headers for the normal IO pins for the arduino. These will conduct most of the digital signals from the arduino to the board.

There is a 10 pin and an 8 pin segment.

## Programing and testing

After soldering the headers onto the Hackerling Circuit you are now able to make both a mechanical and electrical connection to an Ardiuno. 

> **NB: It is important from this point on that you do not connect an Arduino to the Hackerling Circuit if you do not know what code is loaded onto it. Incorrect code could place current on pins that should not be exposed directly to voltage or cause other unintended circumstances. To protect against this, load the code onto the Arduino before connecting it to the Hackerling Circuit**

> **NB: Take proper precautions when connecting the Hackerling Circuit and Arduino together. Never connect or disconnect the boards when power is being applied, either from battery or a USB connection. Both boards should be handled from their edges only and you should never touch the circuitry portions when they are powered on.**

With the headers now in place, the pre-populated accelerometer can be connected to and tested. Load the [MMA8452Q_Example2](https://github.com/CuriosityHacked/hackerling-circuit/tree/master/software/libraries/MMA8452Q_Example2) software onto the Arduino, disconnect the Arduino from the computer, connect the Hackerling Circuit, and reconnect to the computer. Use the Serial Monitor of the Arduino IDE and set the speed to '19200 baud'. It should connect and start showing statistics polled from the accelerometer; pick up the Hackerling Circuit board and turn it over a few time to see the numbers and descriptions change.
