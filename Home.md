## Welcome to the RPi Smart Still wiki!

In order to utilize the code in this repository, you will first need to know how to install Raspbian 11 OS (Bullseye) on a micro SD card for a Raspberry Pi computer. If you are using a Model 3B+ or earlier, you **MUST** use a 32 bit version of Raspbian 11. A 64 bit version won't gain you anything here unless you have a Model 4 (or later) with more than 4GB of RAM. Nothing in the code here uses huge integers where a 64 bit OS would be warranted.

_**NOTE:** Since they totally borked serial/UART support on GPIO pins 14/15 in Raspbian 12, this system will only work with what they call their "Legacy" distribution, Raspbian 11, Bullseye._

A "lite" OS version is preferred since this system uses its own built-in web server and web based user interface. If you want to build a system with a built-in display, I would recommend a Model 4 or greater. A Model 3B+ will work, but it will have laggy performance. You will want at least a 1024x600 screen in this case. Personally, I just use an old iPad Air stuck to the wall next to it that connects to this system's web server over WiFi.

You must be using a raw unaltered Raspbian OS installation beyond any pre-configuration of your network connection. SD cards are cheap, get a new one that you can dedicate for this if you still want to use your Raspberry Pi for other purposes. The code in this system isn't all that big, so you don't need a large SD card. You could probably get by with an 8GB card just fine, just use a high speed card.

While I can't guarantee compatibility with every Raspberry Pi clone out there, I can't see why it wouldn't work with a little manual setup effort. I've tested it on a quad core Banana Pi BPI-M2-Zero running Armbian 23.08.0-trunk sid OS and there were no problems. Well, other than a small amount of lag caused by the little clone only having 512MB of RAM and then having to edit the 15-fastcgi-php.conf file to point to their default PHP 8.x interpreter that they install.

So, with that said, you should be using a Raspberry Pi (or clone) with no less than 1GB of RAM and at least a quad core processor. This will not work well on a Pi Zero W due to its single core processor and 512MB of RAM. This system relies on 3 undercarriage daemons that read the inputs, write to the outputs, and do the logic processing at the same time. Single core processors will have a severe negative impact on the reliability and accuracy.

---

As for the most common question I get about this, I will answer it here one last time and will just refer people to this page in the future...No, this system does not do automatic cuts, this is a still controller, not a gas chromatagraph...And no, Genio and iStill also do not perform automatic cuts. Yes, they will separate the heads from the run, but this isn't done in any real high tech way. With both brands, you have to tell each of their stills how much wash you put in it and what the ABV of the wash is. The run is paused after making a simple estimate, you dump your collection vessel, resume the run, and that's the full extent of it. Anything else would require a commercial continuous column still.