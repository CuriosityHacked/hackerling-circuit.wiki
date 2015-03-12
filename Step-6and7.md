# Step 6 & 7: Resistor and Switch

<img alt="" src="http://4.bp.blogspot.com/_gGvQjZrX1Zw/SF6kXTLqncI/AAAAAAAAAQM/4Ehks8pxsxs/s1600/igor_movie.jpg" />

First physical control input. At this point, discuss microcontroller inputs.
   * Input topics:
      * Pin output/input setting
      * Pull-up vs floating
      * voltage ranges of inputs
      * sinking voltage
   * <font face="Calibri,sans-serif">Try adding a switch to the program to:</font><font face="Calibri,sans-serif">Advanced: explain why the resistor is there, which gets into how the Arduino pins are configured</font>
      * <font face="Calibri,sans-serif">Make a sound,</font>
      * <font face="Calibri,sans-serif">Blinking the LED.</font>
      * <font face="Calibri,sans-serif">Switch some internal program functionality</font>


# Steps 6 & 7: Resistor and Switch

## Components for this step:

   * Step 6: 100 Ohm Resistor
   * Step 7: B-12 Switch
<div id="quicktabs-tabpage-view__components_for_hc_step__panel_pane_4-0"> </div>

# 100 Ohm <a href="ResistorSwitchResistor" target="_blank">Resistor</a>

## This Part:

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/100ohm.JPG" rel="gallery-relation-112" title="112"><img alt="" height="134" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/100ohm.JPG?itok=tn6KrU59" title="" width="220" /></a>

This resistor is a standard 1/4 Watt through hole type. You will see these all over.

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



# Steps 6 & 7: Resistor and Switch

## Step 6:

Make sure the resistor is pulled tight against the board. It is a little tight, but you can gently pull on the leads to bring it closer.

Bend the leads outward under the board to help lock it in position for soldering.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8902.JPG?itok=KnLMVjCI" width="415" /><img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8904.JPG?itok=-v7rYlnE" width="415" />
## Step 7:

Make sure the switch is tight against the board. The holes are spaced in a way to hold the part with tension. This means, however that it may be a little harder to get the part in.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8906.JPG?itok=MWfB3L5P" width="415" /><img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8909.JPG?itok=1GxaqJSj" width="415" />

## Test it!
The simple test program [CH_Switch_Test](https://github.com/CuriosityHacked/hackerling-circuit/tree/master/software/CH_Switch_Test) reads the value (on or off) of the switch twice a second and uses it to set the value of the LED pin. Flip the swith, LED goes on and off.
