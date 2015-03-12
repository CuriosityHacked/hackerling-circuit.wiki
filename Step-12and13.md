#100 Ohm Resistor Array

## About Resistor Arrays

<img alt="" height="85" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/resistorarray_symbol_0.jpg?itok=C3hX3vRf" width="300" />

A resistor array is a bunch of resistors all in one package.

<img alt="" height="154" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/Array_resistors.png?itok=Cvn7IKID" width="220" />

<div id="quicktabs-tabpage-view__components_for_hc_step__panel_pane_4-1">

# DIP Switch

## About DIP Switches

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/dipswitchhttps://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol.png?itok=xc-42DaJ" width="234" />

DIP Switches are just a bunch of switches in one package.

A *DIP switch* is a manual <a href="http://en.wikipedia.org/wiki/Electric_switch" title="Electric switch">electric switch</a> that is packaged with others in a group in a standard <a href="http://en.wikipedia.org/wiki/Dual_in-line_package" title="Dual in-line package">dual in-line package</a> (DIP). The term may refer to each individual switch, or to the unit as a whole. This type of switch is designed to be used on a <a href="http://en.wikipedia.org/wiki/Printed_circuit_board" title="Printed circuit board">printed circuit board</a> along with other <a href="http://en.wikipedia.org/wiki/Electronics" title="Electronics">electronic</a> components and is commonly used to customize the behavior of an electronic device for specific situations.

DIP switches are an alternative to <a href="http://en.wikipedia.org/wiki/Jumper_%28computing%29" title="Jumper (computing)">jumper</a> blocks. Their main advantages are that they are quicker to change and there are no parts to lose.

See Switch for more info.

<img alt="" height="220" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/dipswitches.png?itok=Abuy5Mwp" width="220" />

## How it works:

See Switch for more info.

</div>



# Steps 12 & 13: Resistor and DIP Switch

## Step 12:

This resistor array is isolated, so it is bi-directional in placement. Shown is an example of bending pins to hold the part in place.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8926.JPG?itok=nG3D2SrP" width="415" /><img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8929.JPG?itok=wSul_Fco" width="415" />
## Step 13:

You may have to bend the pins in slightly, like the io expanders, to get them to fit. If you solder the dip switches in upside down it is OK, your numbers will be upside down (and backwards) but it does not matter electrically.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8932.JPG?itok=hIuYSM-T" width="415" /><img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8935.JPG?itok=XQSsOi2r" width="415" />

## Test it!
Since step 8 you've been adding the components that expand the capabilities of the Arduino to communicate with more I/O pins; meaning that you can control more things. Specifically, the Hackerling Circuit now has a new form of output, the LED array, and a new input, the DIP switches. Load the program [CH_ledandswitches](https://github.com/CuriosityHacked/hackerling-circuit/tree/master/software/CH_ledandswitches) to test them all. The program starts by flashing all the LEDs four times then controls the state of the LEDs based on the DIP switches. Note that the first DIP switch is reserved and doesn't control any LEDs.

