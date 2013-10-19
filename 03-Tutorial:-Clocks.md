This tutorial sets up a bunch of weird clock divisions/triggers on the Ardcore expansion's digital outputs. The complete tutorial can be downloaded from [git](https://github.com/nw2s/b/blob/master/sketches/nw2s/ArdcoreDemoTriggers/ArdcoreDemoTriggers.ino).

### Event Manager

The first thing that every nw2s::b sketch needs is an EventManager. 

	EventManager::initialize();

The `EventManager` is the source of timing for all devices and encapsulates a lot of the orchestration code that is generally placed in the `loop()` portion of other sketches. This keeps your code clean and focused only on what you want to do - control modular synthesizers. 

### Clock

We will now create a clock and attach the clock to the event manager. 

	Clock* democlock = FixedClock::create(75, 16);

A clock takes timing signals from the event manager and converts those into regular intervals which you can use to control devices such as sequencers and triggers - devices that want to perform some task on a regular beat. 

This specifc clock `democlock` is a fixed tempo clock running at 75 BPM with 16 beats per phrase. The beats per phrase value is only used to drive the timing display on the nw2s::b hardware. It does nothing on the Ardcore device. 

There are two other clocks currently available:

	Clock* democlock = VariableClock::create(25, 125, ARDCORE_IN_A0, 16);

The variable





There are a number of clocks available to run the triggers which this sketch is meant to illustrate.
Simply uncomment the one you'd like to test. 

The EventManager is the top-level object that is what makes things happen. To the event manager, you
attach time based devices such as clocks, random CV generators, and so forth. 
	
In this case, we're attaching a clock. Clocks in turn generate beats and to them, you attach
beat-based devices such as triggers and sequencers. 




Note that it's perfectly reasonable to run multiple clocks at the same time on different tempos.