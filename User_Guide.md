# Introduction #

If you successfully installed wdleds using the [Installation](Installation.md) guide, the quest that is probably plaguing you is, how do you use it? To begin with, I have provided a set of essential scripts which you may find useful to begin with. Of course, you are free to write your own custom scripts to improve the functionality of this display and if you are ambitious and have a couple of My book devices...need I say more? Let's get started.

# Essential scripts #

The following scripts have been provided:

  * wdcpumeter - displays CPU usage on the gauge
  * wddiskmeter - displays disk usage on the gauge
  * wdmemmeter - displays RAM usage on the gauge
  * wdsetleds - the core script that actually sets the LEDs on the gauge

With the first three scripts alone, you get more functionality than the application used on the Mac and Windows platforms. With the last script, you are free to extend the functionality as you see fit - if you saw my demo videos on the first page, you'll get the idea.

## wdsetleds ##

This script serves only one fundamental purpose - set the LEDs to the value specified by the user on the specified disk and run wdleds binary to complete the job. In effect, it is an interface layer for the wdleds binary to allow the user to pick the disk by name rather than by some obscure serial number.

The usage for this script is as follows:

**Usage:** wdsetleds [-d disk] [-s value] [-hqv]

**-d** [path](disk.md) - this path must be of the form /dev/sdX

**-h** - prints this message

**-q** - quiet mode

**-s** [value](value.md) - value must be between 0 and 63

**-v** - verbose mode

Note the use of the numbers 0 to 63; in effect it is a 6 bit binary pattern - 000000 will turn off all LEDs while 110000 will turn on the last two and so forth. An example to turn on the first 2 LEDs on the My Book device at /dev/sdc would be:

`wdsetleds -d /dev/sdc -s 3`

As simple as that but this is the script that you should be calling to perform any fancy light routines that you have created. Note that for the bar type fuel gauge units, the value just wraps around after 15

## wdcpumeter ##

This script sets the gauge to display the CPU load average as reported by the `uptime` command for the last 15, 5 or 1 minute.

The usage for this script is as follows:

**Usage:** wdcpumeter [-d disk] [-hq] [-t 1 OR 2 OR 3] [-b]

**-d** [path](disk.md) - this path must be of the form /dev/sdX

**-h** - prints this message

**-q** - quiet mode

**-t** [1,2 OR 3] - CPU load average 1=15 min,2=5 min OR 3=1 min

**-b** - set for use with new bar type gauge

Note the use of the -b switch which is for use with the newer style of bar fuel gauges as opposed to the original ring style. So if for example, we wanted to show the CPU load for the last 15 minutes on a newer bar style My Book device at /dev/sdc:

`wdcpumeter -d /dev/sdc -t 1 -b`

## wddiskmeter ##

This script sets the gauge to display the disk usage, just like its Windows and Mac counter-parts. However, unlike the Windows and Mac WD released versions, you are able to use the gauge to show the utilization of another disk, all disks or even just a specific partition.

**Usage:** wddiskmeter [-d disk] [-p partition] [-hq] [-b]

**-a** Displays the disk usage of all available disks (of the form sdX)

**-d [path](disk.md)**

> This path must be of the form /dev/sdX<partition number>
> where partition number is optional. If the partition option
> is not specified or if the '-a' option is not used , the
> capacity of the 'disk path' will be displayed.

**-h** Prints this message

**-p [partition](partition.md)**

> Specify the partition or disks in a similar manner to disk path
> for multiple partitions, repeat flag and  partition name
> ([-p partition1] [-p partition2] ...)

**-q**

> quiet mode

**-b**

> set for use with new bar type gauge" ;

So if we wanted to display the disk usage of just partition /dev/sda1 on to the fuel gauge on a My book device at /dev/sdc with the ring type gauge:

`wddiskmeter -d /dev/sdc -p /dev/sda1`

## wdmemmeter ##

This script simply sets the fuel gauge to display the current RAM usage as reported by the `free` command.The usage for this script is as follows:

**Usage:** wdmemmeter [-d disk] [-hq] [-b]

**-d** [path](disk.md) - this path must be of the form /dev/sdX

**-h** - prints this message

**-q** - quiet mode

**-b** - set for use with new bar type gauge

So if we wanted to see the ram usage on a ring style fuel gauge, with the My Book device at /dev/sdc we run:

`wdmemmeter -d /dev/sdc`

# Mimicking Windows/Mac style automatic updating #

In order to update the display automatically, add a cron job to your crontab with the appropriate parameters. As a rough guide, I run the update on my NSLU2 once every 15 minutes as the disk usage is unlikely to spike in my setup. However, you can schedule it for every 5 minutes or less if you wish.

# Extending functionality #

The fuel gauge is essentially a bunch of LEDs arranged in a certain manner (ring or bar thus far), embedded into the design of the device such that it is visible. I have tried playing around with random flashing patterns but found them distracting. I have played with the sequencing and all that fun stuff but in the end, I still find myself using the disk usage gauge.

For those of you who would like to take a stab at something random, how about writing something to make the gauge act as graphic VU meter or something. If I had the bar type fuel gauge, I might use it to display the temperature.

There is more than one way to drive a car so there is definitely more than one way to use this package. Drop me a line if you've come up with something interesting!