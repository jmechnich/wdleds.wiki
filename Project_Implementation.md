# Introduction #

Having the My Book device sitting there with a dark, unlit "Fuel Gauge" which was rendered useless simply because the OS of choice was not Windows or OS X, intrigued me to get it working under Linux. In order to begin, it was necessary to understand what exactly it was that was being dealt with.

# Background #

Having dealt with the Microchip PIC16 series and Motorola ColdFire (68K) in the past, the few days of using the device made it clear that the outer LED ring was being controlled by some micro-controller present in the device while the pattern on the "Fuel Gauge" was clearly controlled by the data sent down the wire. One possibility was that the LEDs were wired to the chip's GPIO pins and with most embedded products using ARM cores, it would be no surprise if the chip inside indeed had an ARM core.

Based on this suspicion, a search (voiding the warranty is not an option), on none other than Google, led me to [this](http://www.arm.com/markets/embedded_solutions/armpp/14754.html) page - indeed a chip with an ARM core from Oxford Semiconductor's [Storage solutions](http://www.oxsemi.com/products/storage/index.html). Based on this information, and  the fact that a single program works for all these devices under XP, it was reasonable to assume that all the My Book devices utilize this family of chips and some review sites seemed to confirm this. There is one other reason this assumption is credible - from an engineer's perspective, re-usability of code is always a priority; it makes little sense to start from scratch when the chips are from the same product family and the code has been tried and tested.

# How to examine the USB activity #

Armed with the aforementioned knowledge, the next logical step was to examine what was going down the USB cable in order to set the LEDs. So what exactly was going down the USB cable? In order to answer this question, the first task was to obtain a USB sniffer but as I needed something simple, I opted to download a trial of USB Monitor from HHD. However, if ever have such a task has to be redone, a Windows VM inside of Linux would prove to be much more beneficial as there are monitoring facilities present in Linux and it would not require reboots to switch OS.

Having captured the USB packets for the WD composite device, each time the WD tray icon was clicked, it was clear that it would be difficult to wade through the data without even the slightest understanding of USB (at the time, I was familiar with the electrical side but not the protocols). Although the most obvious documentation for this would be the [USB SIG](http://www.usb.org), the amount of documentation that may need to be read for this trivial task would be a little excessive. In order to avoid reading the entire set of standards, a "crash course" type document would prove useful. It was at this point that I came across [Beyond Logic's USB in a nutshell](http://www.beyondlogic.org/usbnutshell/) document. It was this document that allowed for an easy interpretation of the captured data and it would be worth reading if what follows is to make sense.

# The WD USB device #

After reading this document, one thing that became clear was the fact that the WD USB device was composed of two devices or interfaces (to elaborate on the term "Composite device"). The following shows the structure of the device as displayed by the "lsusb" utility in Linux, from my NSLU2:

```
Bus 003 Device 003: ID 1058:0902 Western Digital Technologies, Inc. 
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x1058 Western Digital Technologies, Inc.
  idProduct          0x0902 
  bcdDevice            1.06
  iManufacturer           1 Western Digital
  iProduct                2 External HDD
  iSerial                 3 *SERIAL NOT FOR STEALING*
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           57
    bNumInterfaces          2
    bConfigurationValue     1
    iConfiguration          6 Configuration0
    bmAttributes         0xc0
      Self Powered
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass         8 Mass Storage
      bInterfaceSubClass      6 SCSI
      bInterfaceProtocol     80 Bulk (Zip)
      iInterface              4 WD Mass Storage Interface
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x01  EP 1 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         3 Human Interface Devices
      bInterfaceSubClass      0 No Subclass
      bInterfaceProtocol      0 None
      iInterface              5 WD HID Interface
        HID Device Descriptor:
          bLength                 9
          bDescriptorType        33
          bcdHID               1.11
          bCountryCode            0 Not supported
          bNumDescriptors         1
          bDescriptorType        34 Report
          wDescriptorLength      33
          Report Descriptor: (length is 33)
            Item(Global): Usage Page, data= [ 0x01 ] 1
                            Generic Desktop Controls
            Item(Local ): Usage, data= [ 0x00 ] 0
                            Undefined
            Item(Main  ): Collection, data= [ 0x01 ] 1
                            Application
            Item(Global): Usage Page, data= [ 0x09 ] 9
                            Buttons
            Item(Local ): Usage Minimum, data= [ 0x01 ] 1
                            Button 1 (Primary)
            Item(Local ): Usage Maximum, data= [ 0x08 ] 8
                            (null)
            Item(Global): Logical Minimum, data= [ 0x00 ] 0
            Item(Global): Logical Maximum, data= [ 0x01 ] 1
            Item(Global): Report Count, data= [ 0x08 ] 8
            Item(Global): Report Size, data= [ 0x01 ] 1
            Item(Main  ): Input, data= [ 0x02 ] 2
                            Data Variable Absolute No_Wrap Linear
                            Preferred_State No_Null_Position Non_Volatile Bitfield
            Item(Global): Usage Page, data= [ 0x08 ] 8
                            LEDs
            Item(Local ): Usage, data= [ 0x4b ] 75
                            Generic Indicator
            Item(Global): Report Count, data= [ 0x10 ] 16
            Item(Global): Report Size, data= [ 0x01 ] 1
            Item(Main  ): Output, data= [ 0x02 ] 2
                            Data Variable Absolute No_Wrap Linear
                            Preferred_State No_Null_Position Non_Volatile Bitfield
            Item(Main  ): End Collection, data=none
     Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               6
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0001
  Self Powered
```

## The two interfaces ##

The first interface (number 0) had a descriptor which identified it as "WD Mass Storage Interface" and as it's transfer type was marked as "Bulk", there would be no real need to look at the endpoints of the device.

The second interface (number 1) had a descriptor which identified it as "WD HID Interface". However, for some reason, my laptop which runs Ubuntu failed to get the HID device's descriptor and the software in XP did not reveal this information either, while my NSLU2 (used when writing this page) did reveal it. This information would have shortened the development time and made things easier to understand at the start but the information it reveals now may make it possible to add support for the button as well.

## Association of interface and captured data ##

At this point, it was clear that of the captured data, the data of interest lies in the data on Interface 1 - that of the HID device. One point worthy of note is the fact that a lot of USB devices get _shoehorned_ into HID device class simply because it makes writing the drivers easier.

From looking at the initial captures in which all data going through the composite device (the "Mass storage device" and "HID device") was captured, it was clear that the action of clicking the WD tray icon resulted in the application first reading the relevant information from the "Mass storage device" and then calculating the disk usage and turning on the appropriate LEDs by sending a value on Interface 1.

By emptying the disk and adding data to the disk and forcefully triggering the setting of the LEDs, it was possible to observe relevant activity only on the HID device. The following is one such observation:

```
000001: Class-Specific Request (DOWN), 12.02.2007 17:21:44.3750000 +5.0312500 
Destination: Inrterface, Index 1 
Reserved Bits: 34 
Request: 0x9 
Value: 0x200 
Send 0x2 bytes to the device


 00 83                                                                    .


000002: Control Transfer (UP), 12.02.2007 17:21:44.3750000 +0.0 
Pipe Handle: 0x857e3698

 00 83                                                                    .


Setup Packet

 21 09 00 02 01 00 02 00                                                  !.......


Recipient: Inrterface 
Request Type: Class 
Direction: Host->Device 
Request: 0x9 (Unknown) 
Value: 0x200 
Index: 0x1 
Length: 0x2
```

The above capture resulted in the first 2 LEDs being switched on and in preceding and subsequent captures, the value of the value of the first byte did not change but the second byte changed between 0x80,0x81,0x83 and 0x87 (LEDs lit: None, 1,2 and 3). After those changes in the values, the pattern was clear - the 6 LEDs were represented by 6 bits, which could be individually turned on by the following values being ORed with the base address of 0x80 :

  * LED 0 - 0x01  (1)
  * LED 1 - 0x02  (2)
  * LED 2 - 0x04  (4)
  * LED 3 - 0x08  (8)
  * LED 4 - 0x10  (16)
  * LED 5 - 0x20  (32)

## What really needs to go down the wire ##

Although the LED values were obvious, the issue that was mentioned at the beginning was the simple fact that to manipulate the USB device, you need to understand what is actually being sent to the device. Closer examination of the above captures made it clear that the data being sent down the the USB wire for this purpose is:

  * A setup packet:
```
   Setup Packet

   21 09 00 02 01 00 02 00                                                  !.......

   Recipient: Inrterface
   Request Type: Class 
   Direction: Host->Device 
   Request: 0x9 (Unknown) 
   Value: 0x200 
   Index: 0x1 
   Length: 0x2

```

  * A payload:
```
   00 83                                                                    .
```

### The Setup Packet explained ###

Although the program performing the capture provided a breakdown of the setup packet, it would worth elaborating it a little bit.

The first byte (0x21 - 0100001) is the **Request Type** which indicates:

  * Bit 7       : 0    - Host to device transfer for Data Phase
  * Bit 6,5     : 10   - Implies a vendor specific request
  * Bit 4,3,2,1 : 0001 - Implies that the recipient is the Interface

The second byte (0x09) is the actual **Request** which is actually a **SET\_CONFIGURATION** request.

The third and fourth byte (0x00,0x02) are actually the lower and upper bytes of the **Value** field which reads 0x200.

The fifth byte (0x01) is the **Index** field which reads 0x1 - the interface number - 1.

The sixth and seventh byte (0x00,0x20) are similarly the lower and upper bytes of the **Maximum Packet Size** field - 512 bytes.

The eighth byte is the **Interval** for polling the endpoint data transfer - 0 for control transfers.

# The driver #

At this point we know the exact packet structure for the packet that has to be sent down the wire but we now have to decide how we would like to control the device. The main question is - do you create a kernel space driver or a user space one? Based on what is being observed on Debian and Ubuntu (another Debian based distribution), the WD HID device by default has a standard HID device driver loaded for it. In order to keep things simple, it would be easier to write "the driver" in user space. However prior to reaching this decision, I first went through the following articles:

  1. [Linux Journal - Writing a Simple USB Driver](http://www.linuxjournal.com/article/7353)
  1. [Linux Journal - Writing a Real Driver in User  Space](http://www.linuxjournal.com/article/7466)
  1. [Hacking on the USB wireless security lock](http://www.technocage.com/~caskey/usb-lock/)

The references to the libusb API in the above documents was one of the key influences that resulted in the driver being in the user space. The [libusb Developers Guide](http://libusb.sourceforge.net/doc/functions.html) was also a key document that influenced the decision as it seemed to simplify everything (compared to writing a standard kernel module).

However, in order to allow the program to be flexible (as the device in question is after all just a set of LEDs), it was decided that the user should be able to write their own Bash/Perl/Python/_<Insert the scripting language of your choice here>_ scripts to control the LEDs in any manner they please. In order to achieve this goal, the core "driver program" will have the responsibility of only identifying the device and setting its LEDs while scripts will be used to determine the pattern to be displayed.

## Just how does it work ##

The package consists of wdleds ,the core program, which actually deals with the hardware,  wdsetleds, the script that normal users will call to actually manipulate the LEDs and other scripts to perform various functions.

### The core (wdleds program) ###

The algorithm used in the program is relatively simple:

  1. Obtain the device serial number and the value to display on the LEDs
  1. Scan the USB bus for "My Book" devices (based on Vendor & Product ID)
    1. If found claim the device and get the device's serial number and look for a match
    1. Return a handle to device if matched
    1. Otherwise release the device and keep searching or quit if there are no more devices
  1. Use the handle to the claim the interface (Interface 1)
    1. First detach the kernel driver (the standard HID driver)
    1. Now claim interface 1
  1. Set the LEDs by sending a control message with the previously specified setup packet
  1. Release the interface
  1. Release the device
  1. Set appropriate exit code

The actual code may be found either in the SVN repository or in the tar-ball install packages. The decision to use the serial number was brought about as it is unique to each device and is thus a reliable way to identify the device - especially for those of you who have a shelf full of My Book devices. It would however, be very inconvenient for the user to have to remember the serial number of each and every device or to have to enter it.

### wdsetleds script ###

This is where the wdsetleds script comes in to help simplify things. The sole purpose of this script is to allow the user to specify the device (in the form /dev/sdX) along with the value to be displayed so that the wdleds program will be called with the correct device serial number (by using _udevinfo_) and the specified LED value. It is this script that users will call to actually manipulate the LEDs.

# Functionality provided #

In order for the user to use the LEDs without much difficulty, three basic scripts are installed to provide three very useful functions. In addition to this, the user may have a look at the two demonstration scripts, which may be downloaded separately, in order to allow them to write their own. The following scripts do not run continuously and thus _cron_ jobs would have to be created for them to update the display at set intervals.

## wddiskmeter script ##

This script, as the name implies uses the standard Linux utilities to calculate the disk usage as a percentage and accordingly choose the LED values to be displayed. However, this script can perform a few variations of the "Fuel Gauge" function:

  * Show disk usage for a single partition on the disk
  * Show disk usage of the entire WD disk
  * Show disk usage of the whole system (all disks)
  * Show disk usage of the specified partitions/disks

Should you have multiple "My Book" devices you can display a different disk usage on each of them or the total usage of all those devices on one single device and so on and so forth.

## wdcpumeter script ##

This script, works in a similar manner to the previous script - you select the device on which this information is to be displayed. The CPU load average can be displayed for either the previous 15 minutes, 5 minutes or 1 minute, depending on the provided parameters.

## wdmemmeter script ##

This script again works in a similar manner to the previous script but displays the current RAM usage.

# Conclusion #

The task may have been a trivial one but it provided a great opportunity to learn the basics of the USB protocol. In the two weeks (not continuous) that it took to develop this, one major hurdle was to actually find an updated tutorial that worked. Hopefully this documentation will prove useful to those of you trying to get your feet wet with USB development. The goal was to be able to see the LED ring function under Linux and it was met as originally intended.However, its functionality is now left for the user to decide and thus it opens up the opportunity for users to use the LEDs as they see fit.