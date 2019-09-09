# Project History #

In February 2007, I purchased a Western Digital My Book Pro 500GB external hard disk. While using it in Windows XP (for a short duration), I found the "Fuel Gauge" feature to be very useful and it grew on me. Unfortunately, the real purpose of the disk was to expand the storage on my Linksys NSLU2 NAS device (small but powerful and silent...not to mention cheap to run) on which I run Debian and a host of other things.

Why unfortunate? The drivers provided by Western Digital are for Windows and Macs only. No Linux support, officially or unofficially (at least, my search turned up empty) for the "Fuel Gauge" feature. Frustrated, I set out to get it working under Linux (knowing of course the result would be worth it) and thus this project was started (with the project page being setup at the end of February and the start of March).

# Device compatibility #

At present, I do not have a FireWire 800 (1394b) interface on my machine and I do not have the 6 to 4 pin FireWire 400 (1394a) cable with me and as such I have only developed the driver for the USB interface. At present, the only devices that work with this application is the My Book Pro and the My Book Home Edition (WDH1CS thanks to james.clendenan) but support for the My Book Pro II or the Premium and the Premium ES or others can be added if I can obtain some information from fellow users (see [here](http://code.google.com/p/wdleds/issues/detail?id=1&can=2&q=)).

Note to the curious:

_Q: Why buy a device that has FireWire 400 and 800 if you're only using USB?_

A: Because I will use it some day and also because the price was the same as the Premium models.

# Work done to enable device functionality #

[Implementation details](Project_Implementation.md) - there should be sufficient information for those of you who wish to further develop this project or those of you who are curious about developing drivers for your own USB devices. As always the latest source code is available in the SVN.

# Achievements #

This package provides you with a program to manipulate the LEDs and also a script that can be used to make the LEDs display the disk usage (of the My book device or any all the disks/partitions or any other set of disks/partitions you specify). Scripts are also provided for using the LEDs to display the CPU or RAM usage.

This program exposes the LEDs to be manipulated by the user so that you may use it as you see fit. If you can find a new use for the LEDs, you are free to use them for that purpose.

# Demonstration #

I have created three short videos to demonstrate what can be done:

  * [Video 1 - A simple animation](http://video.google.com/videoplay?docid=1661918431911086446&hl=en)

  * [Video 2 - A slightly extended version](http://video.google.com/videoplay?docid=-6040114597113757767&hl=en)

  * [Video 3 - wdleddemo.sh script in action](http://video.google.com/videoplay?docid=7053030074948041510&hl=en)

# Getting Started #

As per request, I have put in two new pages in the Wiki to explain how to get this package up and running as quickly as possible. This should have been present from the beginning but was not put up until now.

Please check out the following pages to get started:

  * [Installation](Installation.md) - For a walk through of the installation process
  * [User\_Guide](User_Guide.md) - For a quick guide on actually using the package