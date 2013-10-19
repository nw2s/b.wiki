## Prerequisites

You will need either the Ardcore which is based on the Ardiuno Uno AVR microprocessor or the nw2s::b which is based on the Arduino Due SAM microprocessor.

To program the Arduino, you will need the Arduino IDE which is downloadable from (arduino.cc)[http://arduino.cc/en/Main/Software]

This library uses the AVR STL that was ported by Andy Brown. It seems that the SAM (Due) compiler includes the STL. If you need it, you can get information about it [here](http://andybrown.me.uk/wk/2011/01/15/the-standard-template-library-stl-for-avr-with-c-streams/). You can download the appropriate version [here](http://andybrown.me.uk/wk/downloads/).

> If you want to use the STL from within the popular Arduino IDE then all you need to do is copy all the files in the avr-stl/include directory into the hardware/tools/avr/avr/include subdirectory of the Arduino installation. For example, on my system I would copy all the header files into here: C:Program Files (x86)\arduino-1.0.1\hardware\tools\avr\avr\include.

For me, that means browsing to the OS X Arduino binary, right click, choose "Show package contents" and then browsing to hardware/tools/avr/avr/include.

## IDE

If you are going to use an Uno or the Ardcore that is based on the Uno, then you can use the current version of the Arduino IDE. If, like me, you're looking for a little more oomph, then you'll want something like a Due and that requires the beta version of 1.5.
