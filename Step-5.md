# Step 5: Speaker

## HCstep summary

With the addition of speakers, you can add a whole new level of interactivity! You can play a short noise when a button is pressed, play a song when a task is complete, plus many other things.

The speaker also lets us explore frequency much deeper. Although light and sound are different types of waves, we can plot them and refer to them in the same way. What's more, we can control the frequency of the sound in the same way we were able to control the frequency of the light pulses.



# Step 5: Speaker

### This Part:

<a href="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/speaker.JPG" rel="gallery-relation-117" title="117"><img alt="" height="171" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/speaker.JPG?itok=8nzgB3js" title="" width="220" /></a>

This is a Piezo "buzzer". This means it will not have the great low tones, but it can make all the notes, and works well even at high frequencies!

## About Speakers

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/speaker_symbol.GIF?itok=2B8yD-El" width="100" />

Loudspeakers use both electric and mechanical principles to convert an electrical signal from a radio, television set or electric musical instrument into sound. For a loudspeaker to produce sound, the signal from the radio, television set, or electric musical instrument needs to be connected to an electronic <a href="http://simple.wikipedia.org/wiki/Amplifier" title="Amplifier">amplifier</a>.

Loudspeakers are usually built by using stiff paper cone, a coil of thin <a href="http://simple.wikipedia.org/wiki/Copper" title="Copper">copper</a> wire, and a circular <a href="http://simple.wikipedia.org/wiki/Magnet" title="Magnet">magnet</a>. The cone, copper wire, and magnet are usually mounted in a rectangle-shaped wood cabinet. The coil of copper wire moves back and forth when an electrical signal is passed through it. The coil of copper wire and the magnet cause the rigid paper cone to vibrate and reproduce sounds.

<img alt="" height="100" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/speakers.JPG?itok=vH-G39wf" width="220" />



# Step 5: Speaker

The Speaker is also directional, although speakers in general don't have to be.

Match up the plus sign on the speaker to the one on the board.

Remove the sticker when you are done soldering.

<img alt="" height="276" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/IMG_8901.JPG?itok=GDsLqq5h" width="415" />



# Step 5: Speaker

## Programing Opportunity:

Time to play with sound!

   * In the last step, we learned about frequency and how to make lights blink at different rates. It turns out, you can make sound in the same way!
   * This program will send the same signal to the light and the speaker. You can see how different frequencies look and sound.
      * In the last step, we explored how fast we could see the light blink. How fast can you hear the speaker move? (Note: rate of blinking/pulsing is a frequency, and we refer to the frequency as a quantity, so the appropriate term is "how high of a frequency can you hear?")
      * *Fun experiment:* Have a friend play notes at decreasing frequencies starting at 25kHz, and raise your hand when you hear the sound. Mark down the frequency you can hear for yourself and your friend. Now try the same for an adult. Is it significantly different? Could you make a secret communication device that only kids can hear using this knowledge? <p><img alt="" height="480" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/keyboard-note-frequency-chart.gif?itok=EegsgKZ6" width="219" /></p>

## Musical Notes

What makes a sound a musical note? Is it the frequency or something else?
   * Upload and run the program [CH_Speaker_Test](https://github.com/CuriosityHacked/hackerling-circuit/tree/master/software/CH_Speaker_Test)
   * 
      * Sounds familiar, right? Notes are defined at specific frequencies.
      * We can generate those frequencies, so we can make notes!
      * Using this as an example, try to compose some other music!
      * This still does not sound like a piano... &lt;TODO: get piano chord, play against square wave chord&gt;
      * The sounds are not the same because we are generating more frequencies than just the one we thought!
         * sine waves are true waves
         * Fourier transform / frequency spectrum
         * frequency spectrum of a square wave
<img alt="" height="600" src="https://github.com/CuriosityHacked/hackerling-circuit/wiki/images/HCsteps/600px-Square_wave_frequency_spectrum_animation_0.gif" width="600" />




