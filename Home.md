# Welcome to the RolandV-1HD-Arduino-TallyLights wiki!

### A Tally light system for the Roland V-1HD Video switcher using Arduino, MIDI, and DTMF

## Intro
I bought this Roland V-1HD during the beginning of the COVID-19 pandemic when many gatherings were going online. I chose this one because it was in stock (many video systems went out of stock in early 2020) and it has a T-bar switcher, a staple of old-school video switching systems like Grass Valley switchers made infamous in Star Wars as the firing mechanism for the Death Star. The Blackmagic ATEM Mini is a lower priced alternative to the Roland, but it doesn't have a t-bar fader!

In a multi-camera system it's important for the talent to know which camera to look towards, and broadcast cameras have something called a Tally Light, a red light that goes on when that camera is live. This project set out to use the Roland V-1HD's Midi output to build a Tally Light system.

## Arduino
Three Arduino UNOs are the basic component of the system, easy to program, and having a wide array of hardware addons (called Shields) and software libraries.

* The MIDI Controller Arduino
* The DTMF Generator Arduino
* The Camera Control Unit (CCU) Arduino

## Sparkfun MIDI Shield 
https://www.sparkfun.com/products/12898 The Sparkfun MIDI shield was selected to provide a reliable and testing interface between the V-1HD and an Arduino board. The MIDI Shield comes with a MIDI monitor sofwtare example that lets you monitor the MIDI commands coming from the V-1HD to start to learn how it works. It is also explained in the Roland guide https://rolandus.zendesk.com/hc/en-us/articles/360031884432-V-1HD-How-to-Control-Your-Switcher-Using-MIDI-Commands

## DTMF signalling 
Since the cameras are typically quite far from the switcher I wanted a reliable way to send commands to them. I considered wireless controllers but there is already a lot of Wifi traffic for our video and audio switching systems, and since there are already hdmi and power cables going to the cameras, a wired system seemed simplest, especially if it could use standard XLR mic cables, which are inexpensive and reliable. Initially I tried sending serial commands to the remote unit but found that to be unreliable in the face of noise, so switched to DTMF signalling. You don't hear DTMF tone very much anymore with cell phones, but they have been the way telephone systems communicated in the latter days of analog telephony, and is still how landline telephones work (remember those?) The DTMF generation is done in software using a wave table sythesizer, brilliantly coded by the secretive DZL http://blog.dzl.dk/2014/04/26/thesynth-arduino-library-got-upgrade/ and explained clearly by Gadget Reboot https://youtu.be/9OtRh3_pn68 and https://www.patreon.com/gadgetreboot. His description of using the synth to generate DTMF is here: https://youtu.be/Wx6C4k_xxz0

I chose to use the _software_ DTMF generator and a _hardware_ DTMF detector, but it took a while to come to this decision. I tried a hardware DTMF generator but didn't read the spec clearly enough to realize that is could only generate one tone every 500ms, or twice a second, which would add too much latency to the project. The software synth is very fast and has low latency. On the receiving side I tried a number of software solutions but they either didn't hear anything or took too long to identify a tone using the Goertzel algorithm. I learned that DC bias is important consideration. The low pass filter not only smooths out the PWM pulse-width-modulated output from the Arduino sythesizer, but also has a 10uf capacitor that removes the DC bias, and important aspect for driving an amp and speaker, or for a hardware DTMF decoder.

The best DTMF decoder I could find is the Mitel MT8870, which coincidentally is a chip I worked with in 1985 at Mitel in Kanata, Ontario. This chip has 8 on-chip (analog) bandpass filters and can detect a DTMF tonein as little as 40ms, allowing us to send up to 25 digits per second. In this application speed is not so important, but _latency_ is - how soon after pressing a button on the V-1HD does the Tally Light come on.

## Theory of Operation
### The MIDI Controller Arduino
The Roland V-1HD needs to be configured to send MIDI commands to the MIDI output port, the 5-pin classic MIDI connector. I chose to use the classic MIDI connector because the Sparkfun board uses that connector. It may or may not be better to use the MIDI-over-USB, and there is a lot of USB traffic once the Roland app is used to control the switcher as it sends and receives a lot of data using SysEx commands, a way for manufacturers to send their own design of MIDI data.

The MIDI commands from the V-1HD were more complicated than I expected. The switcher sends a control change command each time the user presses a camera select button, _but doesn't tell you which color that button becomes_. Determining whether that button changes the color of the camera tally light depends on the state of the t-bar or fader, so that information has to be kept as state information to determine the resulting tally lights. If you own a V-1HD or watch the video of its operation that will be clearer. Basically know that there can be 1 or 2 cameras "live" at any one time (two cameras might be live during a cross-fade for example), represented by their buttons being red, and only one camera can be in standby (green).

The button press and fader position data is sent over MIDI and picked up by the Sparkfun MIDI Shield and conveyed to the Arduino Uno over pins 8, 9 configured as a software serial link. Note that the MIDI Shield ships with serial data on Arduino Pins 0 and 1 and you have to cut 2 jumpers to change that to pins 8,9. We do this so we can use the serial port on pins 0,1 for debugging while the Software Serial library takes care of the MIDI data. MIDI is sent at 31,500 baud and I was initially worried that would be too fast for the Software Serial but it seems to have little trouble keeping up the the serial data rate. Just avoid calling "`delay()`" in your loop...

There is a fair amount of logic in the MIDI section to determine how a button-pressed event, and fader-moved events will affect the tally lights, and the logic is there basically to reconstruct the same light pattern as seen on the 8 console buttons. The main output of the controller Arduino digital output bits - which one or two cameras should have their red tally light on. Lots of code for that simple result! The bits for the red lights are used to drive 4 data output pins, which drive the 4 leds on the controller display, and also are tied to 4 inputs of the second controller Arduino that monitors the data lines and determines when to send a new Tally Light command to the Camera Control Unit (CCU) using DTMF tones. The lines are called D0,D1,D2,D3 in the code. We need four bits even there are only 4 lights, because there can be one or two red lights on at a time, such as during a cross-fade or other transition.

In this second revision of this system, I added 3 additional output pins from the MIDI Arduino to the DTMF Arduino to signal which camera is on standby, and sending a tone to the CCU as to which tally light to set to green. There are several times when there is no standby camera, such as during a transition when two cameras can be live, or if the user selects both live and standby for a camera (a user does this if a special effect is only available on one bus, so has to switch video busses without changing cameras). These lines are called G0 and G1 in the code. There is also a status line GS which signals whether there is a visible green button at all currently. 

If it seems strange to have built the control codes this way it is because there are only 16 DTMF tones, but 28 possible configurations of red and green lights on the Roland V-1HD. By breaking them into 10 values for the red tally lights and 4 for the green we can fit them into 4 bits!

If we code each possible set of colors, there are 4 (4!1) ways to select one red button, and 6 ways to select 2 buttons (4!2). We reserve 0 for all off, and 15 for all on, special cases used during startup even though these are not possible combinations from the V-1HD. That leaves 4 codes left to be used to signal to the CCU which (if any) tally lights can be set to green.

To make it simple to debug, the encoding just creates a bit-mapping of each tally light in 4 bits, so the LED display on the console is a direct reflection of the DTMF code being sent:
* R--- Camera 1 encoded as B1000 or 8
* -R-- Camera 2 encoded as B0100 or 4
* --R- Camera 3 encoded as B0010 or 2
* ---R Camera 4 encoded as B0001 or 1 

for the case where two cameras are live at the same time;
* RR-- encoded as B1100 or 12
* R-R- encoded as B1010 or 10
* R--R encoded as B1001 or 9
* -RR- encoded as B0110 or 6
* -R-R encoded as B0101 or 5
* --RR encoded as B0011 or 3

We reserved 0 and 15, so that that leaves 4 codes to set the green standby tally. These numbers have 3 bits high.
* G--- encoded as B0111 or 7
* -G-- encoded as B1011 or 11
* --G- encoded as B1101 or 13
* ---G encoded as B1110 or 14

**Note:** Initially I used multicolour neopixel LEDS for the console status lights, but since the Neopixel control code has some precise timing, and the MIDI data is arriving at 31,500 over a software serial link, there were occasional conflicts that would create the incorrect display. That is why this second revision only uses red LEDs and is exactly the same bits as provided to the DTMF controller Arduino.

### DTMF Generator Arduino
The MIDI Controller Arduino code strives to avoid calling `delay()` or relying on timing loops so that it can be as responsive as possible to avoid missing any incoming MIDI events, which would compromise the system integrity.  By contrast the Arduino DTMF Generator has the simpler task of continuously monitoring for any changes in the tally states on data lines D0-D3 or in the standby lines G0-G1+GS, benefitting from all the complex midi logic being done for it. When it detects a change in tally light data lines it calculates the correct DTMF tone to send, then sends it. the MT8870 chip at the other end of the cable requires a minimum time for a tone to be "on" in order to be detected, and a similar amount of time for it to be "off" to know that the tone has finished and start listening for the next one.  These two events are timing dependent and the only place where `delay()` is used, since there is nothing else that this Arduino can do while awaiting the tone and silence to be sent.

The DTMF tone frequencies are well established (https://en.wikipedia.org/wiki/Dual-tone_multi-frequency_signaling) and are stored in row and column arrays. The order of the tones' digital value and the value on the keypad is not straightforward, so the array `RowCols` maps the 4-bit number to the correct DTMF codes before being sent to the CCU.

This DTMF code uses a small subset of the pretty amazing code of the sampling synthesizer by DZL.

The output of pin 11 of the DTMF Generator Arduino is sent through a low pass filter to remove the digital aliasing acting as a simple digital-to-analog convertor, and the output is passed through a 10uf electrolytic capacitor to remove the DC bias from the signal so that is can be properly detected by the MT8870.  The lpf audio is routed through a standard XLR connector and a mic cable connects the Main Controller system to the remote Camera Control Unit (CCU). The output is unbalanced, and time will tell whether it is reliable and noise-free enough to avoid needing to add a balancing transformer.

### The CCU Camera Control Unit
The CCU is a single Arduino housed in its own box and placed near the video cameras, linked with with an MT8870 DTMF decoder. The CCU has a power input, an XLR connector and 4 mini-xlr connectors, one for each video camera tally light. These tally lights can be any neopixel strip, array or ring, although the code limits them to 15 lights per strip. Note as well that the Arduino cannot fully power four strips at full brightness, so an additional 5V regulator may be needed to power the neopixel strips, but since only 2 at a time can be on at once with full (red) brightness the Arduino can handle that power, even though the power regulator gets warm..

The CCU registers for an interrupt when the value on the STD pin of the MT8870 goes high, signalling that the hardware has detected a valid DTMF tone. One the STD pin goes high, the value of the tone can be read from the four data lines D0-D3. The CCU Arduino then decodes the value received and determines which tally lights to set to what color: blue for "off", red for "live" and green for "standby"