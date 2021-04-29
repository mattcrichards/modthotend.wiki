Reassembling the carriage should be straight forward. Simply reverse the process we used to [disassemble the carriage](https://github.com/mattcrichards/modthotend/wiki/Carriage-Disassembly) as described in [New Matter's guide](https://github.com/mattcrichards/modthotend/blob/main/MOD-t%20Complete%20Guide%20to%20Clearing%20Filament%20Clogs.pdf). 

A few notes: 

1. Make sure not to trap the connectors for the extruder or fan wiring underneath the parts you are reinstalling.

2. Only screw the z-axis screw into the base with the carriage at half-height of it's travel along the vertical guide rods.

3. The new hot end will be taller than the one you replaced. When the MOD-t does its carriage calibration it will recalibrate the z-axis to accommodate this. That being said, I found that placing a piece of plain 18# printer paper, folded to 4 layers, on the bed when it’s calibrating produced a better z-axis calibration. 

4. It was my experience that the temps and retraction settings used with the old hot end won’t be relevant anymore. I needed to adjust temps and retraction to avoid oozing/stringing. I recommend using [this profile for Cura](https://github.com/mattcrichards/modthotend/blob/main/cura-modt-2021-04-28.ini) as a starting point.  

