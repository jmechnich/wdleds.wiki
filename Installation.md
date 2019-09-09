# Requirements #

Please ensure you have the following packages installed before trying to install wdleds:

  * make
  * gcc
  * lib6c-dev
  * libusb-0.1-4
  * libusb-dev
  * build-essential

# Notes #

Without these packages, it will definitely fail to compile and throw random errors which are a result of being unable to find the proper headers, compilers, libraries,etc. So please make sure that these packages are installed and let me know if I have missed any.

## Tested platforms ##

  * Debian Etch (arm)
  * Ubuntu Hardy Heron
  * Debian Etch (i386) by james.clendenan

# Installation #

The very first step before we dive into the installation detail is simply for you to extract the tar ball to a temporary location.

## Preparing the installation ##

I prefer to do everything from the prompt as it becomes a 5 step process. Please substitute the path as needed.

  1. Open up a prompt and navigate to the location where the tarball has been stored
  1. Untar the file by typing: `tar -xvf wdleds-x.x.tar.gz`
  1. Go into the directory: `cd ./wdleds-x.x`
  1. Run configure: `./configure`
  1. Build the package: `make`

Please watch out for errors in step 4; step 4 gives away most of the problems so if any errors occur here, resolve it.For errors in step 5, please ensure that you have the aforementioned packages installed.

## Installing ##

If everything went without a hitch, you should now have a compiled application ready to be installed. So proceed to step 6 - please ensure you have root permissions for this part.

  * Install the package: `make install`

At this point, if no errors were thrown out, you have successfully installed wdleds and should be able to use the leds as you see fit. Check out the [User\_Guide](User_Guide.md) to get started.