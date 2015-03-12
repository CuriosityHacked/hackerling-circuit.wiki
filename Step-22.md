<div id="quicktabs-view__components_for_hc_step__panel_pane_4">

# Step 22: Analog Inputs

<br /> <div id="quicktabs-container-view__components_for_hc_step__panel_pane_4"> <div id="quicktabs-tabpage-view__components_for_hc_step__panel_pane_4-0">

# 2 pin Header

## This Part:

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/2pin_header.JPG" rel="gallery-relation-132" title="132"><img alt="" height="117" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/2pin_header.JPG?itok=d7g_JgAv" title="" width="220" /></a>

## About Headers

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/header_https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol.png?itok=2gOuFScA" width="87" />

A *pin header* (or simply *header*) is a form of electrical connector, often associated with <a href="http://en.wikipedia.org/wiki/Insulation-displacement_connector" title="Insulation-displacement connector">ribbon cable connectors</a>. It consists of one or more rows of pins<sup id="cite_ref-1"> [[http://en.wikipedia.org/wiki/Pin_header#cite_note-1][&#91;1&#93;]]</sup> typically spaced 0.1 inches (2.54 mm) apart, but sometimes 2 millimetres (0.079 in) or 0.05 inches (1.27 mm) is used as well.

In addition to being used to connect to a ribbon cable connector, pin headers often also function as recipients for <a href="http://en.wikipedia.org/wiki/Jumper_%28computing%29" title="Jumper (computing)">jumpers</a>. The most common jumper spacing is 0.1 inches (2.54 mm) spacing, though 2 millimetres (0.079 in) is sometimes used in smaller products.

<img alt="" height="165" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/header_pins.jpg?itok=6kChe9RD" width="220" />

## How it works:

A header is just a piece of copper. It conducts signals.

</div> </div> </div>



# Step 22: Analog Inputs

Just put in the two headers...

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8971.JPG?itok=UUp3sJQL" width="415" />


## Test it!

These headers provide direct access to two analog pins on the Arduino ( A0 and A1 ). To test it you will need a potentiometer. Connect the middle pin, using gator clips, of the potentiometer to A0 or A1 of the analog headers. Connect one of the outside pins to the GND of the analog headers and connect the other outside pin to the + (5 volts) leg of the servo headers. Then you can load the Arduino example program Example / 01.Basics / ReadAnalogVoltage. Change the line "int sensorValue = analogRead(A0)" to reflect your use of pin A0 or A1. Upload and connect to the Serial Monitor at speed 9600 Baud. The voltage being sent to the analog pin from 0volts to 5volts will be shown. Turn the knob.. the voltage changes! Also you can load up the program [CH_potandterm](https://github.com/CuriosityHacked/hackerling-circuit/tree/master/software/CH_potandtherm) to control the blink rate of the LED array with the potentiometer. 
