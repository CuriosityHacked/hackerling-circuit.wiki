# Step 25: Potentiometer
## 10 kOhm Ohm [[http://www.hackersource.net/node/270][Potentiometer]]

## This Part:

<a href="http://www.hackersource.net/sites/default/files/pot_cap.JPG" rel="gallery-relation-135" title="135"><img alt="" height="179" src="http://www.hackersource.net/sites/default/files/styles/medium/public/pot_cap.JPG?itok=pKQgpT3u" title="" width="220" /></a>

## About Potentiometers

<img alt="" height="100" src="http://www.hackersource.net/sites/default/files/styles/small/public/pot_symbol.png?itok=OSkl2sRp" width="125" />

*Potentiometers* are variable <a href="http://simple.wikipedia.org/wiki/Resistor" title="Resistor">resistors</a>. Potentiometers are resistors where the resistance can be changed using a knob or a slider. Potentiometers are used to control many things, including how bright or dim the lights in your house are and the volume controls on your television.<sup id="cite_ref-1"> [[http://simple.wikipedia.org/wiki/Potentiometer#cite_note-1][&#91;1&#93;]]</sup>

<img alt="" height="127" src="http://www.hackersource.net/sites/default/files/styles/medium/public/pots.jpg?itok=ICrSC5Ft" width="220" />

## 



# Step 25: Potentiometer

Nothing too special here. 

<img alt="" height="276" src="http://www.hackersource.net/sites/default/files/styles/large/public/IMG_8978.JPG?itok=5bow7hd9" width="415" />

<img alt="" height="276" src="http://www.hackersource.net/sites/default/files/styles/large/public/IMG_8980.JPG?itok=YRWRh-W8" width="415" />


## Test it!

This tests just like the analog headers do in Step 22. You load the Arduino example program Example / 01.Basics / ReadAnalogVoltage. Change the line "int sensorValue = analogRead(A0)" to reflect your use of pin A3, which is where the new potentiometer is connected. Upload and connect to the Serial Monitor at speed 9600 Baud. The voltage being sent to the analog pin from 0volts to 5volts will be shown. Turn the knob.. the voltage changes!
