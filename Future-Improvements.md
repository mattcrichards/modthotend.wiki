M6 Nut Height
-------------

Machining down an m6 nut is tedious and makes this process less accessible. I need to find an off the shelf component to replace the upper m6 nut so that future builders don't need to file a nut down. I initially attempted to use a starlock washer to secure the throat. This proved to be unreliable as it didn't hold the throat in place securely enough. 

![Starlock Washer](https://github.com/mattcrichards/modthotend/blob/main/images/starlock-washer.png)

4-Pin Connector
---------------
I need to find a compatible 4 pin connector to use in lieu of reclaiming the one from the MOD-t. Once this is in place, butt connectors shouldn't be necessary unless installing the thermal fuse.

The part has 6471 stamped on it. I suspect it's a Molex KK 254 6471 series, 4 circuit crimp housing ([part number 22012275](https://www.molex.com/molex/products/part-detail/molex_parts/0022012275)). Unfortunately, it looks like that series has been discontinued ("New Business Not Supported"). Molex has confirmed that "Unfortunately this part is obsolete without replacement."

Molex confirms that either of these two parts will work: [022012047](https://www.molex.com/molex/products/part-detail/crimp_housings/0022012047) or [22012041](https://www.molex.com/molex/products/part-detail/crimp_housings/0022012041). [022012047](https://www.molex.com/molex/products/part-detail/crimp_housings/0022012047) has a "friction ramp" which will help the connector stay in place, so I have selected this to try first. 

From their product pages, it looks like we need [these](https://www.molex.com/molex/products/part-detail/crimp_terminals/0008500113) crimp housings (Molex Part 08500113). 

These parts are available from a wide variety of retailers online, with varying shipping fees. I have purchased them from Mouser, as I trust them and their shipping was reasonable. 

I will update the docs when I have implemented these parts. 

Some of what has been looked at:

* Dupont connectors don't fit - not tall enough
* XH connectors don't fit - too short
* [This looks to be close](https://www.ebay.com/itm/Genuine-Molex-KK-254-KIT-4-POS-Wire-to-Board-2-54mm-0-1-pitch-22-30-AWG-/133264086720?mkevt=1&mkcid=1&mkrid=711-53200-19255-0&campid=5337614275&customid=&toolid=10001), but not quite it. There are uncentered "rails" on the top of the housing that dont work, as shown on the [Molex product page](https://www.molex.com/molex/products/part-detail/crimp_housings/0470541000). You can see in the eBay picts, the vertical headers have a white tab behind three of the four pins which aligns with the uncentered "rails" on the housing. From the ebay seller: Crimp Terminals: 08-55-0102 / Housing with Polarization Rib, 4-Pin: 47054-1000 / Vertical Header, with Friction Lock, 4 Circuits: 47053-1000
* [This might be it](https://www.ebay.co.uk/itm/Molex-KK-254-6471-2-54mm-Pitch-4-Way-1-Row-Female-Connector-Housing/123255816090), but it's on eBay, from the UK, and is expensive. 

Cable Wrap
----------
I need to figure out a better way to wrap up the cables. 

Documentation Improvements
--------------------------
1. Record cable lengths to avoid uncertainty about cuts. 

2. Produce more step-by-step photos.

3. Better document the process by which the hot end mounting hardware is removed from the mounting plate.

4. Take photos without kapton tape on the heater block. 