Note that this document is based on an older version of the Arduino IDE. Current development is done using command line tools and gcc directly as it's easier to compile and debug more complicated libraries and there is less change over time. With a newer version of the app, some included libraries may havee different names or may work slightly differently and may not be backwards compatible. 

## PREREQUISITES

### IDE

To program the Arduino, you will need the current BETA (1.5) version of the Arduino IDE which is downloadable from [arduino.cc](https://web.archive.org/web/20171223133736/http://arduino.cc/en/Main/Software).

### Set up codebase

You can download the most recent release from [the releases folder](https://web.archive.org/web/20171223133736/https://github.com/nw2s/b/releases). Unzip it and put it in a convenient location. Use the root as your IDE’s sketchbook directory for easy access (In the Preferences menu).

[[/images/setup-preferences.png|Setup Preferences]]

If you don’t want to use (or find) your IDE’s root folder, you can always create one in a more convenient location and specify that in your preferences.

### Getting Started

The rest of the tutorials don’t require that you understand much in the way of C or C++, but you will need to know the basics of writing a sketch and uploading it to your device. If you feel comfortable with this, then continue to the [first tutorial](https://web.archive.org/web/20171223133736/http://nw2s.net/tutorial-clocks/). Otherwise, read up a little on the [Arduino site](https://web.archive.org/web/20171223133736/http://arduino.cc/en/Tutorial/HomePage).

### Connecting to the ‘b the first time

You can connect to your ‘b using either Bluetooth or USB. USB is the easiest, so lets start with that. It will help get you oriented with the process, and is always available as a fallback for programming. The USB programming process is built into the hardware whereas the Bluetooth programming process is dependent on the nw2s::b code which may or may not be configured properly once you get to writing your own sketches.

[[/images/DueSerialPorts.jpg|Serial Ports]]