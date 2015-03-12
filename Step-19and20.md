# Step 19 & 20: IR LEDs
## This Part:

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/irled.JPG" rel="gallery-relation-130" title="130"><img alt="" height="158" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/irled.JPG?itok=C7gwn0Lc" title="" width="220" /></a>

## About LEDs

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/led https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol_0.png?itok=wqfuU3bu" width="190" />

A *light-emitting diode (LED)* is a <a href="http://simple.wikipedia.org/wiki/Semiconductor" title="Semiconductor">semiconductor</a> device that produces light from electricity. LEDs last a long time and do not break easily (compared to <a href="http://simple.wikipedia.org/wiki/Lightbulb#incandescent" title="Lightbulb">incandescent lightbulbs</a>). They can produce many different colors. They are efficient - most of the energy makes light, not heat.<sup id="cite_ref-1"> [[http://simple.wikipedia.org/wiki/Light-emitting_diode#cite_note-1][&#91;1&#93;]]</sup>

An LED is a type of <a href="http://simple.wikipedia.org/wiki/Diode" title="Diode">diode</a> that makes one <a href="http://simple.wikipedia.org/wiki/Color" title="Color">color</a> of <a href="http://simple.wikipedia.org/wiki/Light" title="Light">light</a> when electricity is sent through it in the expected direction (<a href="http://simple.wikipedia.org/wiki/Voltage_bias" title="Voltage bias">electrically biased</a> in the forward direction). This effect is a kind of <a href="http://simple.wikipedia.org/wiki/Electroluminescence" title="Electroluminescence">electroluminescence</a>.<sup id="cite_ref-2"> [[http://simple.wikipedia.org/wiki/Light-emitting_diode#cite_note-2][&#91;2&#93;]]</sup>

The color of the light depends on the <a href="http://simple.wikipedia.org/wiki/Chemical_composition" title="Chemical composition">chemical composition</a> of the semiconducting material used, and can be near-<a href="http://simple.wikipedia.org/wiki/Ultraviolet" title="Ultraviolet">ultraviolet</a>, <a href="http://simple.wikipedia.org/wiki/Visible_light" title="Visible light">visible</a> or <a href="http://simple.wikipedia.org/wiki/Infrared" title="Infrared">infrared</a>.<sup id="cite_ref-3"> [[http://simple.wikipedia.org/wiki/Light-emitting_diode#cite_note-3][&#91;3&#93;]]</sup> The color affects how much electricity is used by the LED. <sup id="cite_ref-4"> [[http://simple.wikipedia.org/wiki/Light-emitting_diode#cite_note-4][&#91;4&#93;]]</sup>

LEDs are used in many places. They are the green power lights on many electronic devices, they can be used to make bright advertising signs, brake lights on a car, and more recently, light bulbs for the home. LEDs bright enough to illuminate rooms are usually more expensive the regular <a href="http://simple.wikipedia.org/wiki/Lightbulb" title="Lightbulb">lightbulbs</a>.

LEDs, which make their own light, should not be confused with <a href="http://simple.wikipedia.org/wiki/Liquid_crystal_display" title="Liquid crystal display">LCDs</a>, which block light.

<img alt="" height="119" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/leds.JPG?itok=2yOSIzgS" width="220" />

## 



# Steps 19 & 20: IR LEDs

<br />

These are the same components, with the same install advice.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8962.JPG?itok=zz0kgcuT" width="415" /><img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8963.JPG?itok=4f_kVb3m" width="415" />

Like the Board says, install the LEDs so that they are off of the board. We will turn them so they face outward.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8965.JPG?itok=bp4kKBaK" width="415" />

# Testing The Components - IR Receiver and IR LEDs
<br/>

Test Program: Hackerling_Shield / Overview

Additional Supplies: 

Remote Controls that uses IR Signal, such as a TV Remote.

Cell Phone with a Camera, such as an iPhone




IR LED are invisible to the naked eye. However, the camera on many cell phones, such as iPhones, will convert Infra-red light to a visible spectrum. While the camera is on in your phone, point the TV remote at the lens and click play, sound up, etc. While looking through the camera, you should see a fail bluish-purple glow on the IR LED on the TV remote. 

Upload the Hackerling_Shield/Overview program to your Hackerling Circuit. When you press the Down button (the center button) your should hear a tone. Look at your Hackerling Circuit through the camera of your cell phone. Can you tell which IR LED the signal is being sent from? Can you edit the program to control which LED the signal is being sent through?

Open the Serial Port Monitor on Arduino Program and set to 19200 Baud. Point the TV remote at the IR Receiver on your Hackerling Shield and press different buttons. You should see something in the Serial Port Monitor. What do you see and what do you think it means?

Using a second Hackerling Shield with the Hackerling_Shield/Overview program downloaded to it, try to send signals between the two Hackerling Shields. What do you see in the Serial Port Monitor? Can you edit the program so you can what signals are being sent?
