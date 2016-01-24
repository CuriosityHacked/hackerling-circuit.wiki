# Steps 16-18: IR Receiver

## 47 Ohm Resistor
### About Resistors

<img alt="" height="67" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/resistor_https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol.png?itok=KavOsOH-" width="300" />

A *resistor* is a <a href="http://en.wikipedia.org/wiki/Passivity_%28engineering%29" title="Passivity (engineering)">passive</a> <a href="http://en.wikipedia.org/wiki/Terminal_%28electronics%29" title="Terminal (electronics)">two-terminal</a> <a href="http://en.wikipedia.org/wiki/Electronic_component" title="Electronic component">electrical component</a> that implements <a href="http://en.wikipedia.org/wiki/Electrical_resistance" title="Electrical resistance">electrical resistance</a> as a circuit element.

The <a href="http://en.wikipedia.org/wiki/Electric_current" title="Electric current">current</a> through a resistor is in <a href="http://en.wikipedia.org/wiki/Direct_proportion" title="Direct proportion">direct proportion</a> to the <a href="http://en.wikipedia.org/wiki/Voltage" title="Voltage">voltage</a> across the resistor's terminals. This relationship is represented by <a href="http://en.wikipedia.org/wiki/Ohm%27s_law" title="Ohm's law">Ohm's law</a>:
   <img alt="I = {V \over R}" src="http://upload.wikimedia.org/math/1/4/d/14d0b94cf19ce88744ea77c446f10fed.png" />

where _I_ is the current through the <a href="http://en.wikipedia.org/wiki/Electrical_conductor" title="Electrical conductor">conductor</a> in units of <a href="http://en.wikipedia.org/wiki/Amperes" title="Amperes">amperes</a>, _V_ is the potential difference measured across the conductor in units of <a href="http://en.wikipedia.org/wiki/Volts" title="Volts">volts</a>, and _R_ is the resistance of the conductor in units of <a href="http://en.wikipedia.org/wiki/Ohm" title="Ohm">ohms</a>.

The ratio of the voltage applied across a resistor's terminals to the intensity of current in the circuit is called its resistance, and this can be assumed to be a constant (independent of the voltage) for ordinary resistors working within their ratings.

Resistors are common elements of <a href="http://en.wikipedia.org/wiki/Electrical_network" title="Electrical network">electrical networks</a> and <a href="http://en.wikipedia.org/wiki/Electronic_circuit" title="Electronic circuit">electronic circuits</a> and are ubiquitous in electronic equipment. Practical resistors can be made of various compounds and films, as well as <a href="http://en.wikipedia.org/wiki/Resistance_wire" title="Resistance wire">resistance wire</a> (wire made of a high-resistivity alloy, such as nickel-chrome). Resistors are also implemented within <a href="http://en.wikipedia.org/wiki/Integrated_circuits" title="Integrated circuits">integrated circuits</a>, particularly analog devices, and can also be integrated into <a href="http://en.wikipedia.org/wiki/Hybrid_circuit" title="Hybrid circuit">hybrid</a> and <a href="http://en.wikipedia.org/wiki/Printed_circuit_board" title="Printed circuit board">printed circuits</a>.

The electrical functionality of a resistor is specified by its resistance: common commercial resistors are manufactured over a range of more than nine <a href="http://en.wikipedia.org/wiki/Orders_of_magnitude" title="Orders of magnitude">orders of magnitude</a>. When specifying that resistance in an electronic design, the required precision of the resistance may require attention to the <a href="http://en.wikipedia.org/wiki/Engineering_tolerance#Electrical_component_tolerance" title="Engineering tolerance">manufacturing tolerance</a> of the chosen resistor, according to its specific application. The <a href="http://en.wikipedia.org/wiki/Temperature_coefficient" title="Temperature coefficient">temperature coefficient</a> of the resistance may also be of concern in some precision applications. Practical resistors are also specified as having a maximum <a href="http://en.wikipedia.org/wiki/Power_%28physics%29" title="Power (physics)">power</a> rating which must exceed the anticipated power dissipation of that resistor in a particular circuit: this is mainly of concern in power electronics applications. Resistors with higher power ratings are physically larger and may require <a href="http://en.wikipedia.org/wiki/Heat_sink" title="Heat sink">heat sinks</a>. In a high-voltage circuit, attention must sometimes be paid to the rated maximum working voltage of the resistor.

<img alt="" height="157" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/resistors.jpg?itok=tZIjMAvP" width="220" />

### How it works:

Many materials are conductive, but not as conductive as copper. Also, how much current passes through a material can depend on how big the material is. Using different materials with different sizes, resistance can be altered.

# 
# 10 uF Capacitor
## About Capacitors

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/cap_https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol.png?itok=y9QdLDRK" width="288" />

A *capacitor* is an electronic device that stores electric energy. It is similar to a battery, but is smaller, lightweight and charges up much quicker. Capacitors can also release all their stored energy very quickly, even faster than a second. Batteries, on the other hand, release their energy slowly. Capacitors are used in many electronic devices today, and can be made out of many different types of material.

The type of capacitor used depends on the application. Capacitors come in many sizes. They can be as small as an ant or as large as a dustbin.

All capacitors have two connections, or leads. Most kinds of capacitors can be changed around easily by someone who has basic skills in electronics. However, one of the more powerful types - the electrolytic capacitor - must be used the correct way, or they can explode violently.

A charging and discharging defibrillator for heart attacks is a good example of how a capacitor gradually charges up, until it can not be filled any more, and then quickly discharging its stored power to another area that needs it to function.

<img alt="" height="114" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/caps.jpeg?itok=ueWkIyVF" width="220" />
### How it works:

Capacitors are usually made with two metal plates that are on top of each other and near each other, but that do not actually touch. When powered, they allow energy to be stored inside an electrical field. Because the plates need a lot of area to store even a small amount of charge, the plates are usually rolled up into some other shape, such as a cylinder. Sometimes, other shapes of capacitors are used for special purposes. A capacitor-like effect can also result just from two conductors being close to each other, whether you want it to exist or not.

## IR Photo Detector

### About Photo Detectors

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/photodetector_https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol.png?itok=zd6dBwxi" width="78" />

A photodetector is a general term for a sensor that detects light. Here are the most common types:
   * <a href="http://en.wikipedia.org/wiki/LED" title="LED">LEDs</a> which are reverse-biased to act as photodiodes. See <a href="http://en.wikipedia.org/wiki/LEDs_as_Photodiode_Light_Sensors" title="LEDs as Photodiode Light Sensors">LEDs as Photodiode Light Sensors</a>.
   * <a href="http://en.wikipedia.org/wiki/Photoresistor" title="Photoresistor">Photoresistors</a> or _Light Dependent Resistors_ (LDR) which change <a href="http://en.wikipedia.org/wiki/Electrical_resistance" title="Electrical resistance">resistance</a> according to <a href="http://en.wikipedia.org/wiki/Light_intensity" title="Light intensity">light intensity</a>. Normally the resistance of <a href="http://en.wikipedia.org/wiki/Photoresistor" title="Photoresistor">Photoresistor</a> ( LDR ) decreases with increasing intensity of light falling on it.<sup id="cite_ref-3"> [[http://en.wikipedia.org/wiki/Photodetector#cite_note-3][&#91;3&#93;]]</sup>
   * <a href="http://en.wikipedia.org/wiki/Photodiode" title="Photodiode">Photodiodes</a> which can operate in photovoltaic mode or <a href="http://en.wikipedia.org/wiki/Photoconductive" title="Photoconductive">photoconductive</a> mode.
   * <a href="http://en.wikipedia.org/wiki/Phototransistor" title="Phototransistor">Phototransistors</a>, which act like amplifying photodiodes.
<img alt="" height="165" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/photodetectors.png?itok=mWCh16Mt" width="220" />
### How it works:



# Steps 16-18: IR Receiver
<div id="main-area"> <div id="main-area-inside"> <div id="main"> <div id="block-system-main">

## Step 16:

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8952.JPG?itok=FSX4tVN6" width="415" />
## Step 17:

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8955.JPG?itok=8o2OUwYC" width="415" /><img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8957.JPG?itok=5TAp_u2f" width="415" />
## Step 18:

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8959.JPG?itok=Ah0j5_fn" width="415" /><img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8961.JPG?itok=LhX-Bx42" width="415" />

</div>
</div> </div> </div>

# Testing The Components
<br/>

(See the test procedure after Steps 19-20, IR LEDs. The IR LEDs don't need to be installed to test the IR Receiver.)


