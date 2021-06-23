I got my MOD-t working by referencing a couple of different reddit posts. Here's what worked for me on Win10 64bit.

1. Assemble the printer, plug it in via USB and power it on
1. Download the correct printer profile:
* [Printer profile for the custom hot end described in this project](https://github.com/mattcrichards/modthotend/blob/main/cura-modt-2021-04-28.ini)
* [Printer profile for the original New Matter hot end](https://github.com/mattcrichards/modthotend/blob/main/Cura_Profile_Backup_5.ini)
3. Install [Cura 15.04.06](https://github.com/mattcrichards/modthotend/blob/main/Ultimaker_Cura-15.04.06.exe) ([source](https://community.ultimaker.com/topic/29229-legacy-cura-version-150406/)). 
4. Open Cura. The "add new machine wizard" should open (if it does not, go to Machine -> Add new machine...). Press Next, select other and press Next, select Custom, press Next and insert these parameters:
* Machine name: MOD-t
* Machine width X (mm): 155.4
* Machine depth Y (mm): 104.6
* Machine height Z (mm): 130
* Nozzle size (mm): 0.4
* Heated bed: NO
* Bed center is 0,0,0 (RoStock): YES
5. Then press Finish
6. Now go to File > Open profile... and select the file you saved in step 2 to load the profile for the new hot end. (Feel free to create a backup of your existing settings by first going to "File > Save Profile...")
7. Click on the Start/End-GCode tab and verify that the GCode present is the same as shown below. If not, overwrite it with the content of the associated files.

Start GCode:
> G90  
> G1 F300 Z1  
> G1 F1200 X77 Y15  
> G1 F300 Z0.315  
> G92 E0  
> G1 F2520 X77 Y-35 E4  
> G1 F2520 X77.5 Y-35 E4.05  
> G1 F2520 X77.5 Y30 E7.4  
> G1 F5000 X77.25 Y30  
> G92 E0  
> G1 F2520 X77.25 Y-35 E4  
> G1 F2520 X77.75 Y-35 E4.05  
> G1 F2520 X77.75 Y30 E7.4  
> G1 F5000 X77 Y0  
> G1 F300 Z1  
> G1 X0 Y0 F5000  
> G92 E0

End GCode:
> G92 E0  
> G1 F360 E-2  
> G1 F300 Z128  
> G1 F3000 X0 Y40  
> M104 S0

That will get you all set up to load .STL files into Cura to save .GCODE files, which you send to your MOD-t using [MOD-t Printer Utility](https://github.com/mattcrichards/modthotend/blob/main/MOD-t-FINAL-DISABLES-WIFI.exe) ([source](https://github.com/tripflex/MOD-t)). After installing the MOD-t Printer Utility, click "Update Firmware" to insure that your printer has the most up-to-date firmware applied.

To create a .GCODE file:

1. Open your .STL in Cura
2. Confirm your settings
3. Go to File > Save GCODE

To print the .GCODE file:

1. Launch MOD-t Printer Utility
2. Click "Print GCODE File"

Notes:

1. If you've just built the new hot end described in the wiki, the first printer profile supplied in step 2 is tuned to work with your new hot end. Other profiles, including those you may have used previously, may not produce great results. I strongly suggest backing up your existing profile, applying the new profile and then running test prints to see how your new hot end is performing. You can then adjust settings as needed. 
2. This version of the MOD-t Printer Utility application will disable wifi on the device. This shouldn't be much of an issue, as wifi was used primarily in conjunction with New Matter's online services. As long as you are printing over USB, losing wifi shouldn't be an issue. If it is, you can use an older version of MOD-t's Printer Utility, but print quality may suffer. 
3. On its initial run the application could not find the printer. A reboot of my PC resolved this.
4. Cura will ask you if you want to update every time you launch it. Don't update Cura, as newer versions are said not to work with the MOD-t. You can disable the update prompt in the application's preferences. 
5. Do not click the "Optimize" checkbox on the MOD-t Printer Utility. It is believed to negatively impact your slicer settings and degrade print quality. 