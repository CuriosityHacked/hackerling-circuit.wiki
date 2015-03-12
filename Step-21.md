# Step 21: Servo Headers

## Components for this step:
### 3 pin Right Angle Header
###+ This Part:

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/ra_headers.JPG" rel="gallery-relation-131" title="131"><img alt="" height="119" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/ra_headers.JPG?itok=ONrSrJ2A" title="" width="220" /></a>

These headers are bent at a right angle, so they point out the side of the board, instead of straight up. This makes acessing them easier.

You may find this header as part of a 40 pin header. This header is "breakable" meaning that you can break off as many pins as you need.
### About Headers

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/header_https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/symbol.png?itok=2gOuFScA" width="87" />

A *pin header* (or simply *header*) is a form of electrical connector, often associated with <a href="http://en.wikipedia.org/wiki/Insulation-displacement_connector" title="Insulation-displacement connector">ribbon cable connectors</a>. It consists of one or more rows of pins<sup id="cite_ref-1"> [[http://en.wikipedia.org/wiki/Pin_header#cite_note-1][&#91;1&#93;]]</sup> typically spaced 0.1 inches (2.54 mm) apart, but sometimes 2 millimetres (0.079 in) or 0.05 inches (1.27 mm) is used as well.

In addition to being used to connect to a ribbon cable connector, pin headers often also function as recipients for <a href="http://en.wikipedia.org/wiki/Jumper_%28computing%29" title="Jumper (computing)">jumpers</a>. The most common jumper spacing is 0.1 inches (2.54 mm) spacing, though 2 millimetres (0.079 in) is sometimes used in smaller products.

<img alt="" height="165" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/header_pins.jpg?itok=6kChe9RD" width="220" />
### How it works:

A header is just a piece of copper. It conducts signals.



# Step 21: Servo Headers

These are just headers, but this time 2 sets of right angled headers.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8966.JPG?itok=d5UKRV6a" width="415" />

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8967.JPG?itok=KKlVAOcz" width="415" />

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8968.JPG?itok=AeViVwPN" width="415" />


## Test it!
The servo headers can be tested with on of the default Arduino example programs ( Examples / Servo / Sweep ). Note the labels on the Hackerling Circuit to connect a servo motor so that the PWM and power pins are aligned properly. On a servo the PWM or control line is often yellow, with red and brown being positive and negative, respectively. You will need to change the "myservo.attach(9)" line to reflect the pin being used. The Hackerling Circuit reserves pins 9 and 10 for the servo headers. These pins and headers can also be used for other digital I/O operations.
