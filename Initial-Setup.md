I got my MOD-t working by referencing a couple of different reddit posts. Here's what worked for me on Win10 64bit.

1. Assemble the printer, plug it in via USB and power it on
2. Download the [slicer settings](https://github.com/mattcrichards/modthotend/blob/main/New_Matter_MOD-t_Cura_and_Slic3r_settings.zip) -  [original source](https://www.thingiverse.com/thing:1535333)
3. Install [Cura 15.04.06](https://github.com/mattcrichards/modthotend/blob/main/Ultimaker_Cura-15.04.06.exe) - [source](https://community.ultimaker.com/topic/29229-legacy-cura-version-150406/)
4. Open Cura. The "add new machine widard" opens (or, if you didn't just installed Cura, just go to Machine -> Add new machine... to open the same dialog). Press Next, select other and press Next, select Custom, press Next and insert these data:
* Machine name: MOD-t
* Machine width X (mm): 155.4
* Machine depth Y (mm): 104.6
* Machine height Z (mm): 130
* Nozzle size (mm): 0.4
* Heated bed: NO
* Bed center is 0,0,0 (RoStock): YES
* Then press Finish
* Now click on the File -> Open profile... menu and select the Cura_Profile_Backup_4.ini to load a base working profile, ready to be customized based on your needs.
* Click on Start/End-GCode tab and verify that GCode present is the same as the files start_gcode.txt for start.code and end_gcode.txt for end.code. If not overwrite it with the content of those file with copy/paste.
* Ok, you're ready to load the stl file, slice it experimenting different parameters and print it!


That will get you all set up to load .STL files into Cura to save .GCODE files, which you send send to your MOD-t using New Matter's desktop app called "MOD-t Printer Utility". You can download the installer from [here](https://github.com/tripflex/MOD-t). Three notes:

1. That site warns that the newest version will disable wifi on the device. I downloaded "newmatter_modt_win_v1.4.0.exe" so as to avoid this.
2. During the installation process it will attempt to connect to New Matter to download firmware, which will fail. I closed the installer at this time and found that the application was installed and working correctly.
3. On it's initial run the application could not find the printer. A reboot of my PC resolved this.

To actually print the .GCODE file that you create from Cura:

1. Launch MOD-t Printer Utility
2. Click "Settings"
3. Click "Advanced Mode"
4. Click "Print File"

I hope that helps!