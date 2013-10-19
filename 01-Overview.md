nw2s::b is a generalized framework and set of tools for controlling modular synthesizers using microcontrollers such as the Arduino. This work is initially based on the Ardcore hardware, but is also developed with an eye to building a more general purpose device with a few more input and outputs.

The goal of the framework is to provide a number of modular building blocks on which you can design custom sequenced and algorithmic compositional tools.

To that end, I've followed a few design principles: 

* **Flexibility of underlying hardware** - Standalone Arduinos are great for debugging. The Ardcore is a perfect development platform, but the nw2s::b platform unleashes the full potential of the microcontroller-based modular synth control. Why shouldn't it work on all of them?
* **Ease of implementation** - Just because it's C++ doesn't mean is has to be hard. Building a controller out of the pre-build devices should be easy and straightforward.
* **Separation of concerns** - Each piece of the framework should have a well-defined job and do it well. 

