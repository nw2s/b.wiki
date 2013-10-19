This tutorial sets up a bunch of weird clock divisions/triggers on the Ardcore expansion's digital outputs. The complete tutorial can be downloaded from [git](https://github.com/nw2s/b/blob/master/sketches/nw2s/ArdcoreDemoTriggers/ArdcoreDemoTriggers.ino).

The first thing that every nw2s::b sketch needs is an EventManager. 



There are a number of clocks available to run the triggers which this sketch is meant to illustrate.
Simply uncomment the one you'd like to test. 

The EventManager is the top-level object that is what makes things happen. To the event manager, you
attach time based devices such as clocks, random CV generators, and so forth. 
	
In this case, we're attaching a clock. Clocks in turn generate beats and to them, you attach
beat-based devices such as triggers and sequencers. 