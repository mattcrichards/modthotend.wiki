I got my MOD-t working by referencing a couple of different reddit posts. Here's what worked for me on Win10 64bit.

1. Assemble the printer, plug it in via USB and power it on
2. Download the [slicer settings](https://github.com/mattcrichards/modthotend/blob/main/New_Matter_MOD-t_Cura_and_Slic3r_settings.zip) ([source](https://www.thingiverse.com/thing:1535333))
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
6. Now go to File > Open profile... and select the Cura_Profile_Backup_5.ini to load a base working profile, which you can then customize to your needs.
7. Click on the Start/End-GCode tab and verify that the GCode present is the same as shown in start_gcode.txt for start.code and end_gcode.txt for end.code. If not, overwrite it with the content of the associated files.

That will get you all set up to load .STL files into Cura to save .GCODE files, which you send to your MOD-t using [MOD-t Printer Utility](https://github.com/mattcrichards/modthotend/blob/main/newmatter_modt_win_v1.4.0.exe) ([source](https://github.com/tripflex/MOD-t)). 

Three notes:

1. It has been reported that newer versions of the MOD-t Printer Utility application will disable wifi on the device. I downloaded "newmatter_modt_win_v1.4.0.exe" so as to avoid this.
2. During the installation process the MOD-t Printer Utility will attempt to connect to New Matter to download firmware. This will fail. I closed the installer at this time and found that the application was installed and working correctly.
3. On its initial run the application could not find the printer. A reboot of my PC resolved this.
4. Cura will ask you if you want to update every time you launch it. Don't update Cura, as newer versions are said not to work with the MOD-t. You can disable the update prompt in the application's preferences. 

To create a .GCODE file:

1. Open your .STL in Cura
2. Confirm your settings
3. Go to File > Save GCODE

To print the .GCODE file:

1. Launch MOD-t Printer Utility
2. Click "Settings"
3. Click "Advanced Mode"
4. Click "Print File"

I hope that helps!