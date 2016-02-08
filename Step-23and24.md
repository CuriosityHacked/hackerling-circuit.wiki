# Step 23 & 24: Thermistor

<div id="quicktabs-tabpage-view__components_for_hc_step__panel_pane_4-0">

## 502 kOhm Resistor

## This Part:

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/470kohm.JPG" rel="gallery-relation-133" title="133"><img alt="" height="119" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/470kohm.JPG?itok=_j36C0L_" title="" width="220" /></a>

This resistor has a very high resistance. It has 4 stripes that tell us the resistance value, so that it can still be precise.

## About Resistors

<img alt="" height="67" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/resistor_https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol.png?itok=KavOsOH-" width="300" />

A *resistor* is a <a href="http://en.wikipedia.org/wiki/Passivity_%28engineering%29" title="Passivity (engineering)">passive</a> <a href="http://en.wikipedia.org/wiki/Terminal_%28electronics%29" title="Terminal (electronics)">two-terminal</a> <a href="http://en.wikipedia.org/wiki/Electronic_component" title="Electronic component">electrical component</a> that implements <a href="http://en.wikipedia.org/wiki/Electrical_resistance" title="Electrical resistance">electrical resistance</a> as a circuit element.

The <a href="http://en.wikipedia.org/wiki/Electric_current" title="Electric current">current</a> through a resistor is in <a href="http://en.wikipedia.org/wiki/Direct_proportion" title="Direct proportion">direct proportion</a> to the <a href="http://en.wikipedia.org/wiki/Voltage" title="Voltage">voltage</a> across the resistor's terminals. This relationship is represented by <a href="http://en.wikipedia.org/wiki/Ohm%27s_law" title="Ohm's law">Ohm's law</a>:
   <img alt="I = {V \over R}" src="http://upload.wikimedia.org/math/1/4/d/14d0b94cf19ce88744ea77c446f10fed.png" />

where _I_ is the current through the <a href="http://en.wikipedia.org/wiki/Electrical_conductor" title="Electrical conductor">conductor</a> in units of <a href="http://en.wikipedia.org/wiki/Amperes" title="Amperes">amperes</a>, _V_ is the potential difference measured across the conductor in units of <a href="http://en.wikipedia.org/wiki/Volts" title="Volts">volts</a>, and _R_ is the resistance of the conductor in units of <a href="http://en.wikipedia.org/wiki/Ohm" title="Ohm">ohms</a>.

The ratio of the voltage applied across a resistor's terminals to the intensity of current in the circuit is called its resistance, and this can be assumed to be a constant (independent of the voltage) for ordinary resistors working within their ratings.

Resistors are common elements of <a href="http://en.wikipedia.org/wiki/Electrical_network" title="Electrical network">electrical networks</a> and <a href="http://en.wikipedia.org/wiki/Electronic_circuit" title="Electronic circuit">electronic circuits</a> and are ubiquitous in electronic equipment. Practical resistors can be made of various compounds and films, as well as <a href="http://en.wikipedia.org/wiki/Resistance_wire" title="Resistance wire">resistance wire</a> (wire made of a high-resistivity alloy, such as nickel-chrome). Resistors are also implemented within <a href="http://en.wikipedia.org/wiki/Integrated_circuits" title="Integrated circuits">integrated circuits</a>, particularly analog devices, and can also be integrated into <a href="http://en.wikipedia.org/wiki/Hybrid_circuit" title="Hybrid circuit">hybrid</a> and <a href="http://en.wikipedia.org/wiki/Printed_circuit_board" title="Printed circuit board">printed circuits</a>.

The electrical functionality of a resistor is specified by its resistance: common commercial resistors are manufactured over a range of more than nine <a href="http://en.wikipedia.org/wiki/Orders_of_magnitude" title="Orders of magnitude">orders of magnitude</a>. When specifying that resistance in an electronic design, the required precision of the resistance may require attention to the <a href="http://en.wikipedia.org/wiki/Engineering_tolerance#Electrical_component_tolerance" title="Engineering tolerance">manufacturing tolerance</a> of the chosen resistor, according to its specific application. The <a href="http://en.wikipedia.org/wiki/Temperature_coefficient" title="Temperature coefficient">temperature coefficient</a> of the resistance may also be of concern in some precision applications. Practical resistors are also specified as having a maximum <a href="http://en.wikipedia.org/wiki/Power_%28physics%29" title="Power (physics)">power</a> rating which must exceed the anticipated power dissipation of that resistor in a particular circuit: this is mainly of concern in power electronics applications. Resistors with higher power ratings are physically larger and may require <a href="http://en.wikipedia.org/wiki/Heat_sink" title="Heat sink">heat sinks</a>. In a high-voltage circuit, attention must sometimes be paid to the rated maximum working voltage of the resistor.

<img alt="" height="157" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/resistors.jpg?itok=tZIjMAvP" width="220" />

## How it works:

Many materials are conductive, but not as conductive as copper. Also, how much current passes through a material can depend on how big the material is. Using different materials with different sizes, resistance can be altered.

# 100 kOhm Thermistor

## This Part:

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/thermistor.JPG" rel="gallery-relation-134" title="134"><img alt="" height="119" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/thermistor.JPG?itok=CERuzpAo" title="" width="220" /></a>

The leads for this thermistor come out the bottom, rather than the two sides. That helps us use the thermistor to measure temperature without the leads getting in the way.

## About Thermistors

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/thermistor_symbol.jpeg?itok=rSSpHHaB" width="214" />

A *thermistor* is a type of <a href="http://en.wikipedia.org/wiki/Resistor" title="Resistor">resistor</a> whose <a href="http://en.wikipedia.org/wiki/Electrical_resistance" title="Electrical resistance">resistance</a> varies significantly with <a href="http://en.wikipedia.org/wiki/Temperature" title="Temperature">temperature</a>, more so than in standard resistors. The word is a <a href="http://en.wikipedia.org/wiki/Portmanteau" title="Portmanteau">portmanteau</a> of <i><a href="http://en.wikipedia.org/wiki/Thermal_%28disambiguation%29" title="Thermal (disambiguation)">thermal</a></i> and <i><a href="http://en.wikipedia.org/wiki/Resistor" title="Resistor">resistor</a></i>. Thermistors are widely used as <a href="http://en.wikipedia.org/wiki/Inrush_current_limiter" title="Inrush current limiter">inrush current limiters</a>, temperature <a href="http://en.wikipedia.org/wiki/Sensors" title="Sensors">sensors</a>, self-resetting overcurrent protectors, and self-regulating <a href="http://en.wikipedia.org/wiki/Heating_element" title="Heating element">heating elements</a>.

<img alt="" height="165" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/thermistors.jpg?itok=rXltoJMX" width="220" />

</div>



# Steps 23 & 24: Thermistor

## Step 23: (Resistor)

Same instructions as last resistor...

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8973.JPG?itok=Kq1xzADX" width="415" />
## Step 24:

Make sure the thermistor does not crack when you bend the pins. It is supposed to be out from the board a bit, since it is a temp sensor.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8976.JPG?itok=s97TOWoj" width="415" />

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8974.JPG?itok=L_TFel0L" width="415" />

## Test it!
Load up [CH_potandtherm](https://github.com/CuriosityHacked/hackerling-circuit/tree/master/software/CH_potandtherm) to test the thermistor. Connect with the Serial Monitor at speed 9600 Baud to see the current reading. Try touching (carefully!) or breathing on the thermistor to see the value change. There are methods and lookup tables to convert this reading into a Fahrenheit approximation.. but it's complicated. ;)
Also if you haven't loaded this program before, turn the potentiometer; it controls the blink on the LED array.


