**[Tiny DIY Amplifier]**(http://www.circuitbasics.com/build-a-great-sounding-audio-amplifier-with-bass-boost-from-the-lm386/)

## MIDI
[Check out High Low Tech for a super simple DAC](http://highlowtech.org/?p=1963)

> MIDI is an industry standard music technology protocol that connects products from many different companies including digital musical instruments, computers, tablets, and smartphones. MIDI is used every day around the world by musicians, DJs, producers, educators, artists, and hobbyists to create, perform, learn, and share music and artistic works.

**HAIRLESS SERIAL-MIDI CONVERSION SOFTWARE**
[Github project page](http://projectgus.github.io/hairless-midiserial/)

[FortySevenEffects Arduino MIDI Library](https://github.com/FortySevenEffects/arduino_midi_library)
--the cool thing about this library is that you don't have to do any of that confusing/bewildering ISP arduino stuff &&or sacrificing one of your boards because of a project you were curious about.

> Using MIDI.begin
In the setup() function of the Arduino, you must call the MIDI.begin() method. If you don't give any argument to this method, the input channel for MIDI in will be set to 1 (channels are going from 1 to 16, plus `MIDI_CHANNEL_OMNI to listen to all channels at the same time).

>This method will:

>Start the serial port at the MIDI baudrate (31250).
Set the input channel at the argument given (if any, else 1).
Enable Soft Thru, without filtering (everything at the input is sent back).

[Another good/simple Arduino Library](https://github.com/tttapa/MIDI_controller)

[Instructions on the long way around that we were taking in class](https://www.instructables.com/id/Turn-your-Arduino-Uno-into-an-USB-HID-Mididevice/)

Here is a MIDI input/output circuit -UART is a Digital Pin somewhere on your boards-:
![MIDI](https://www.midi.org/images/specs/midihw.gif)

[Much in depth MIDI/Arduino](https://www.instructables.com/id/Send-and-Receive-MIDI-with-Arduino/)
- wow much complex

[Inspirational DJ Controller](https://www.instructables.com/id/PACMOD-MIDI-DJ-Controller/)

[Zeta Reticuli](https://www.instructables.com/id/Zeta-Reticuli-MIDI-controlled-10-band-EQ-and-mult-1/)
- A really complex project that makes crazy sounds

[If you wanted to use a Leonardo/Micro or other board with a atmega32u4 or ARM processor -RPi- for MIDI](https://www.arduino.cc/en/Reference/MIDIUSB)

[Arduino/MIDI the "old" way](https://www.midi.org/articles-old/arduino-midi-output-basics)

[Arduino ISP](https://www.arduino.cc/en/Tutorial/ArduinoISP)

[Arduino MIDI hardware making](https://www.instructables.com/id/Arduino-USB-MIDI-Interface/)

[Serial-MIDI converter software](http://spikenzielabs.com/SpikenzieLabs/Serial_MIDI.html)

[Sparkfun MIDI tutorial](https://learn.sparkfun.com/tutorials/midi-tutorial/all)
----------------------------------
Other Arduino Audio Things to add to projects [Instructables, mostly]

[Arduino Synth](https://www.instructables.com/id/The-Arduino-Synthesizer/)

[Tone Library](https://code.google.com/archive/p/rogue-code/wikis/ToneLibraryDocumentation.wiki)

[Arduino Audio Input](https://www.instructables.com/id/Arduino-Audio-Input/) 
- This one is from an account with loads of instructions one Digital Signal Processing with Arduino

[Key Sampler](https://www.instructables.com/id/KeySampler/)
- This uses PureData -an open source graphical programming environment- to trigger samples brought on by your Arduino inputs

[Audino Sequencer (you spelled Arduino wrong)](https://learn.sparkfun.com/tutorials/build-an-auduino-step-sequencer/all)