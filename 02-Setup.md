## Prerequisites

### IDE

You will need either the Ardcore which is based on the Ardiuno Uno AVR microprocessor or the nw2s::b which is based on the Arduino Due SAM microprocessor.

To program the Arduino, you will need the current BETA (1.5) version of the Arduino IDE which is downloadable from [arduino.cc](http://arduino.cc/en/Main/Software). 

### STL

the nw2s::b library uses the C++ STL library. If you are using a SAM-based processor, the Arduino IDE includes a version of this library for you. If you are using an AVR-based processor, you will need to install a version. It's a simple process that will only need to be done once. You can download the appropriate version [here](http://andybrown.me.uk/wk/downloads/).

> If you want to use the STL from within the popular Arduino IDE then all you need to do is copy all the files in the `avr-stl/include` directory into the `hardware/tools/avr/avr/include` subdirectory of the Arduino installation. For example, on my system I would copy all the header files into here: `C:Program Files (x86)\arduino-1.0.1\hardware\tools\avr\avr\include`.

For me, that means browsing to the OS X Arduino binary, right click, choose "Show package contents" and then browsing to `hardware/tools/avr/avr/include`.

### Set up codebase

You can download the most recent release from [the releases folder](https://github.com/nw2s/b/releases). Unzip it and put it in a convenient location. Use the root as your IDE's sketchbook directory for easy access (In the Preferences menu). 

### Getting Started

The rest of the tutorials don't require that you understand much in the way of C or C++, but you will need to know the basics of writing a sketch and uploading it to your device. If you feel comfortable with this, then continue to the [first tutorial](https://github.com/nw2s/b/wiki/03-Tutorial:-Clocks). Otherwise, read up a little on the [Arduino site](http://arduino.cc/en/Tutorial/HomePage).