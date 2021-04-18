Assembling the new hot end is not terribly difficult. You'll first install the throat and nozzle into the heater block, then install the thermistor and heater cartridge, and finally wire up the four pin connector. 

Nozzle & Throat Installation
----------------------------

If you got the [same part that I did](https://www.amazon.com/gp/product/B075K65GS8/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1), your heater blocks, throats and nozzles all came together, though not assembled. To assemble them:

1. Grab a throat. Typically the throat will have one sloped size and one flat side. The sloped side should face up, towards the extruder where the filament will enter the throat. The slopes are there to help guide the filament down into the throat. Thread a throat, flat side down, into the top of the heater block. 
2. Then thread a nozzle into the bottom of the heater block.
3. When you are installing the nozzle, make sure that it's meeting the throat within the heater block. If it does not, the gap that results will fill with melted filament and cause clogs. I intentionally threaded the throat down a bit too far, then screwed in the nozzle and confirmed that it "bottomed out" before the top edge of the nozzle reached the bottom edge of the heater block. I then backed the throat out a bit (one half rotation or so) and threaded the nozzle in to meet it. I continued this process until the top edge of the nozzle reached the bottom edge of the heater block. This insures that the nozzle and throat are touching and there is no gap. 

Heater Block & Thermistor Installation
--------------------------------------

1. Loosen the retaining screw on the heater block that is in line with the space for the heater cartridge (circled in white in the image below). 
2. Slide the heater cartridge into the heater block (in the image below, my heater cartridge has the red shielded wires) then tighten the retaining screw. Be careful not to over-tighten, as you can damage the heater cartridge. Just enough tension to keep it in place is fine, bearing in mind that you don't want it to come out, because that would be quite dangerous. 
3. Next, loosen the retaining screw next to the small space for the thermistor in the back of the heater block (circled in blue in the image below). 
4. Slide the thermistor all the way into the heater block, then place one of the thermistor wires under each side of the retainer screw, and gently tighten down the retaining screw to hold the wires in place. Again, be careful not to over-tighten, as you can damage the thermistor wiring, bearing in mind that you don't want it to come out, because that too would be quite dangerous. 

![Built Hot End](https://github.com/mattcrichards/modthotend/blob/main/images/built-hot-end.jpg)

A few notes:
* Disregard the m6 nuts on the throat in the image above. We'll add those when we install the new hot end.
* Also disregard the kapton tape I used to wrap the heater block. It pealed off when the hot end was heated. I opted to replace it with a [silicon cover](https://www.amazon.com/gp/product/B07Z6PVTYK/ref=ppx_yo_dt_b_asin_title_o02_s02?ie=UTF8&psc=1), in part to insulate the hot end to provide better temperature stability, but also to protect it from overly curious fingers.
* I have seen it recommended that nozzles be installed while the heater block is hot. I suspect that's because the metal of the heater block expands when heated, and the idea is that you want to seat the nozzle in the expanded state to avoid a gap between the nozzle and throat when expanded. That being said, I did not do this and I have not had any problems.

Connector Wiring
----------------

By now you should be holding a mechanically complete hot end. What remains is to wire it up to the 4-pin connector needed by the MOD-t. I salvaged the 4-pin connector from the New Matter hot end that I was replacing. I wasn’t sure that the 4-pin connectors I found online would latch to the carriage properly. I intend to source the right part, build up another hot end and update this guide in a [future iteration](https://github.com/mattcrichards/modthotend/wiki/Future-Improvements). At that time, the butt connectors should no longer be necessary, unless you are including the thermal fuse, which I did not. See [considerations](https://github.com/mattcrichards/modthotend/wiki/Considerations) for more info about the thermal fuse.

1. Cut the four pin connector from the old hot end, leaving about 20mm of legacy wiring attached. 
2. Depending on the heater cartridges and thermistors you have, you may also need to trim them down at this stage as well. Be mindful of how much length you will need when installing. 
3. Strip the ends of the eight wires, then use [28 AWG butt connectors](https://www.amazon.com/gp/product/B083QWQT8S/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1) to crimp the new wiring to the legacy wires. As you can see in the wiring diagram below ([source](https://imgur.com/gallery/ApFvX)), the heater cartridge is wired up to the two middle positions on the connector, while the thermistor uses the outer two positions. There is not, to my knowledge, polarity for either.  
4. I then used a heat gun to shrink the heat shrink that came on the butt connectors. 
5. At this point you can bundle the wiring up and wrap it in kapton tape, or you can save that step for after installation if you are unsure of how much length you will need. 

![Legacy Wiring Diagram](https://github.com/mattcrichards/modthotend/blob/main/images/legacy-wiring-diagram.jpeg)

Note: The diagram above includes a thermal fuse, which I did not use. See [considerations](https://github.com/mattcrichards/modthotend/wiki/Considerations) for more info.

![Connector Wiring](https://github.com/mattcrichards/modthotend/blob/main/images/connector-wiring.png)




Having done this, you should be holding a complete hot end. Next up, we'll [disassemble the carriage](https://github.com/mattcrichards/modthotend/wiki/Carriage-Disassembly). 

