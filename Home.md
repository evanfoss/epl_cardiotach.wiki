<h1>Wiki</h1>
<br />
<h2>Introduction:</h2>
<br />
<h3>History</h3>
<br />
The original EPL Cardiotach was designed by IJS and CTG. 4 units were built in wire-wrap. This consumed considerable amounts of time. One advantage of the design which has gone unchanged is its use of discrete components that are likely to still be in production in another 10 years. From the current printed circuit based design we built 2 new units. The PCB should make servicing them easier.<br />
<br />
<h2>Circuit Operation:</h2>
<br />
<img alt="main schematic for Cardiotach" src="https://forge.abcd.harvard.edu/gf/project/epl_cardiotach/scmgit/?p=epl_cardiotach;a=blob_plain;f=schematic/cardiotach-v3_2.sch.png;hb=47793e5e4b48feaa944b3a1c3bd4f6a15f14c493" width="100%" />
<img alt="schematic for Power Connectors" src="https://forge.abcd.harvard.edu/gf/project/epl_cardiotach/scmgit/?p=epl_cardiotach;a=blob_plain;f=schematic/power.png;hb=47793e5e4b48feaa944b3a1c3bd4f6a15f14c493" width="100%" />
<img alt="schematic for hidden-magic" src="https://forge.abcd.harvard.edu/gf/project/epl_cardiotach/scmgit/?p=epl_cardiotach;a=blob_plain;f=schematic/hidden-magic.sch.png;hb=bb572014fdbb9e5639cefe4ee73dc61c7166882e" width="100%" />
<br />
The device is meant to take a signal from the same amplifier used for recording ABR (Auditory Brainstem Response). The cardiotach includes a switch S1 on the input that can reverse the polarity if necessary. This is followed by the potentiometer R39 that is for user adjustment of input sensitivity. The signal then travels through two capacitors C12 and C13 to block DC current and into a low pass filter and an instrumentation amplifier U6. U6 is configured for a gain of 1000. In earlier versions U6 was an AD524 - for price reasons we moved to the INA129. The higher gain precision is not required for this stage. The signal is then fed into a peak detector built around comparator U3. 
<br /><br />
The output of the peak detector needs to be compatible with U2 which is TTL so Q1 is used to convert to the correct logic level. U2 converts the signal yet again to a relatively square wave. That signal is then fed into a frequency to voltage converter U1. The frequency output of U1 is used to run the auditory and visual pulse indicators BUZ1 and LED1. R9 is just the volume control for BUZ1. The current out of U1 is low pass filtered and amplified by the network of C4, R10, R11, C5, C6, R13, C7 and U4. The output of U4 is sent via a voltage divider to CONN2 so that it can be connected to an outside data acquisition system at the appropriate scaling factor of volts to BPM. The output of U4 is also sent two more sections of the device that check the levels for the alarms and displays the rate. 
<br /><br />
The level checking mechanism uses the output of U4 and a window comparator made out of two more parts of U3. R21 sets the maximum level and R41 sets the minimum level. The level alarms for min and max are displayed by LED2_3 and LED2_1 respectively. Either of those two LED's being turned on will sink current from R25 bringing the base of Q2 down causing the safe level indicator LED2_2 to turn off. It will also take U5 which is wired to be a free running oscillator out of reset state modulating the buzzer BUZ2 to create a warning alarm. This is assuming the audible alarm is turned on via S3.
<br /><br />
The display shows the rate using either the output of U4 or the reference levels from the level checker's window comparator. These three voltages are multiplexed via S2. The output of S2 is then re-scaled by the voltage divider made from R23 and R24 for the 0V-2V scale used by the LCD display on CONN3. 
<br /><br />
Unlike other EPL hardware this project requires +5V in a configuration where it shares a ground with the Â±15V analog supplies. This is problematic because the +5V supply that ships with the standard EPL power supply must remain separate for noise reasons from the Â±15V supplies used for the analog electronics. To get around this we tacked on VREG1 to regulate from +15V down to +5V. Granted in this configuration it is not as efficient as it could be with a resistor in series from the +15V input to the input of VREG1 but it was not known how much current would be needed at the time because of changes to the LCD display vendor. 
<br /><br />
<h2>Construction:</h2>
<br />
It is possible to build this device in wirewrap as it had previously been done. We wanted a PCB as I said earlier to save time constructing the cardiotachs and to make them easier to service.
<img width="100%" alt="Image of the PCB layout" src="https://forge.abcd.harvard.edu/gf/project/epl_cardiotach/scmgit/?p=epl_cardiotach;a=blob_plain;f=schematic/cardiotach-v3_2.gerbv.png;hb=HEAD" /><br />
<img width="100%" alt="Image of the PCB rendering" src="https://forge.abcd.harvard.edu/gf/project/epl_cardiotach/scmgit/?p=epl_cardiotach;a=blob_plain;f=schematic/cardiotach-v3_2.pcb-photo.png;hb=HEAD" /><br />
Initially I made a few minor mistakes in the PCB footprint selection but in the current release I am confident I have fixed those issues.
<br />
<a href="https://forge.abcd.harvard.edu/gf/download/wikifiles/746/2534/dsci1738-mod.jpg"><img width="100%" alt="View of installed cardiotach PCB in chassis from back." src="https://forge.abcd.harvard.edu/gf/download/wikifiles/746/2797/dsci1738-thumb.jpg" /></a><br />
<a href="https://forge.abcd.harvard.edu/gf/project/epl_cardiotach/scmgit/?p=epl_cardiotach;a=blob_plain;f=frontpanel/cardiotach-v3_2-front%20spun.jpg;hb=2aafffec7f21c5f8af35fb9262c074270127e078"><img alt="Image of front panel drilling template." src="https://forge.abcd.harvard.edu/gf/download/wikifiles/746/2798/cardiotach-v3_2-frontcrop.jpg" /></a><br />
<a href="https://forge.abcd.harvard.edu/gf/download/wikifiles/746/2535/dsci1728-mod.jpg"><img width="100%" alt="View of front panel." src="https://forge.abcd.harvard.edu/gf/download/wikifiles/746/2796/dsci1728-thumb.jpg" /></a><br />
The cardiotachs have been built in 19" U1 rack mount chassis from BUD. The hardest part of the assembly is drilling and milling the front panel. In the project files there is a drill chart done in the same software as the PCB drafting. It is simply the vertical dimension projected off the edge of the board. It is meant to be taped to the inside of the panel and drilled and milled through. Do not use the image above as it will be scaled by your computer to the paper it is printed on. The gerbers in the project files will work for that. I used a 1/16" mill to make a hole that only went part of the way into the front panel for the alingment keys on the variable resistors. The LCD display dimension was picked for the original display vendor. Other vendors may require slight changes in the size of this rectangle. There are two components on the front panel R39 and R9 that are not on the drill chart I made. They can be mounted an minimum one inch from ether side of the board. I mounted R39 on the left and R9 on the right.<br />
<br />
Unfortunately we were unable to get LCD displays from our original intended vendor before the units were to be completed. This meant that we had to modify the hole to fit an alternate display that happened to have the same pinout. I do not recommend the new vendors product because one of the units had a bad segment. Avoid the DK110 and Stick with the original DP-650. We have earlier versions of the cardiotach that were built with the DP-650 that are fairly old and still working correctly.<br />
<br />
You will notice that the cardiotach PCBs did not just get wires run from their main boards to the Mini-HEX9 power connectors CONN4 and CONN5. This was done to make the devices more servicable. While the old ones have only occationally needed service I still dislike having to unsolder and resolder the 18 connections to do this. Please note that there is also a standard EPL color code for the wire used on the Mini-HEX9 connectors. That is documented publically <a href="http://forge.abcd.harvard.edu/gf/project/epl_engineering/wiki/?pagename=EPL-Power+Connectors">here</a>.
<br /><br />
<h2>Future Work:</h2>
<br />
As you can tell from the pictures a few of the footprints in the original layout were not correct. I made do and at least electrically we know the device is solid. The version currently available as a packaged download is untested but it has all the footprint errors solved. C4 should be changed. I would like to add part numbers to some of the passive components to make it easier for people to buy the parts on the BOM. I would also like to have a better method for autogeneration of the BOM from the schematic/PCB. Finally there is the issue of ease of use. I was not thrilled with the front panel layout. It was not entirely intuitive and in some places cramped. This was done to save money on board space.<br />
<br />
In the future we would like to make an optical version of the cardiotach. This would remove the need for ABR needles which are not always nessisary and increase the risk of infection. It would also allow for a possably cleaner noise floor. The main problem is with finding a clean way to clip an optical couple onto all the sizes and types of "test subjects." As I said before please keep in mind this device is not for use on humans.
<br /><br />
<h2>I want one!</h2>
<br />
All of the project files are <a href="https://forge.abcd.harvard.edu/gf/project/epl_cardiotach/frs/">Here</a>. You might also want to look over the <a href="https://forge.abcd.harvard.edu/gf/project/epl_cardiotach/scmgit/?p=epl_cardiotach;a=blob;f=schematic/cardiotach.bom;h=929082ea37aedb301c6fc5fb0ef78233d04aa345;hb=a082eb1e06c30c7c25aa9884bde660da3602c6a3">BOM (Bill Of Materials)</a><br />
<br /><br />
<h2>[FAQ]</h2>
<br /><br />
<ul><br />
</ul>