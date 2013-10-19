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

### Variable Clock

Another clock is the variable clock:

	Clock* democlock = VariableClock::create(25, 125, ARDCORE_IN_A0, 16);

The variable clock operates over a range of tempos specified by a minimum and maximum whose value is set by a CV input. In this case, we've specifed that we want to be able to adjust the tempo from 25 to 125 BPM and whose value is set by the Ardcore's A0 input. If you are using the nw2s::b hardware, then you can replace that value with any of the input names for that device. 

### Slave Clock

The final clock is the Slave Clock. It will follow the rising signal on a digital input of the device. 

There are some limiations to the slave clock: 

* On the Ardcore, the only interrupt driven input is labled CLK, you must use this input, and technically, the input parameter does nothing on the AVR devices. You may use any digital input on the SAM-based devices. 
* The slave clock is meant to chase a reasonably stable signal. It's not meant to be able to adjust to a wildly frequency modulated clock signal. Keep your expectations in check!
* The slave clock will not calculate a tempo until it's received at least two rising edges of a clock signal.
* If the input signal stops, then the clock will continue with the last tempo that was calculated.

Technically, you could use the slave clock as a tap-tempo clock if you have something that will convert taps to rising-edge clock signals. 


There are a number of clocks available to run the triggers which this sketch is meant to illustrate.
Simply uncomment the one you'd like to test. 

The EventManager is the top-level object that is what makes things happen. To the event manager, you
attach time based devices such as clocks, random CV generators, and so forth. 
	
In this case, we're attaching a clock. Clocks in turn generate beats and to them, you attach
beat-based devices such as triggers and sequencers. 




Note that it's perfectly reasonable to run multiple clocks at the same time on different tempos.