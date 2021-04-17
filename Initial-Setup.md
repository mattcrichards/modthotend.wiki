I got my MOD-t working by referencing a couple of different posts. Here's what worked for me on Win10 64bit.

1. I assembled the printer, plugged it in via USB and powered it on
2. I went [here](https://www.thingiverse.com/thing:1535333) and clicked "Download All Files"
3. I then followed the steps on that page under "Install MOD-t in Cura 15.04.x"
4. You can download Cura 15.04.06 [here](https://community.ultimaker.com/topic/29229-legacy-cura-version-150406/)

That will get you all set up to create .gcode files, which you send send to your MOD-t using New Matter's desktop app called "MOD-t Printer Utility". You can download the installer from [here](https://github.com/tripflex/MOD-t). Three notes:

1. That site warns that the newest version will disable wifi on the device. I downloaded "newmatter_modt_win_v1.4.0.exe" so as to avoid this.
2. During the installation process it will attempt to connect to New Matter to download firmware, which will fail. I closed the installer at this time and found that the application was installed and working correctly.
3. On it's initial run the application could not find the printer. A reboot of my PC resolved this.

To actually print the .gcode file that you create from Cura:

1. Launch MOD-t Printer Utility
2. Click "Settings"
3. Click "Advanced Mode"
4. Click "Print File"

I hope that helps!