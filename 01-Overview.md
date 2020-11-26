nw2s::b is a generalized framework and set of tools for controlling modular synthesizers using microcontrollers such as the Arduino. The code for the 'b can be considered the beginning of a greater framework. It is not meant to be a product in an of itself, rather it's a way to hack and to easily build software suited to your own vision.

The goal of the framework is to provide a number of modular building blocks on which you can design custom sequenced and algorithmic compositional tools.

To that end, I've followed a few design principles: 

* **Ease of implementation** - Just because it's C++ doesn't mean is has to be hard. Building a controller out of the pre-build devices should be easy and straightforward.
* **Separation of concerns** - Each piece of the framework should have a well-defined job and do it well. 
* **Declarative Syntax** - Device configuration and sketch setup should be as declarative as possible.

To demonstrate the implementation of these principles, the following code shows how to set up a basic sketch that will create a fixed clockt and a simple note sequence on one of the analog outputs. The code should be fairly easy to follow. Almost all basic sketches would follow this convention: setup and loop.

```c++
void setup()
{

	Serial.begin(19200);
	Serial.print("Starting...\n");
	
	EventManager::initialize();
	
	/* Fixed clock running at 75BPM on an Ardcore D0 */
	FixedClock* fixedclock = FixedClock::create(120, 16);
	
	/* Set up the note data for the sequence */`
	SequenceNote notelist[34] = { {1,1}, {1,3}, {1,5}, {1,1}, {1,3}, {1,5}, {1,1}, {1,5}, 
							  {2,1}, {2,3}, {2,5}, {2,1}, {2,3}, {2,5}, {2,1}, {2,5}, 
							  {3,1}, {3,3}, {3,5}, {3,1}, {3,3}, {3,5}, {3,1}, {3,5}, 
							  {4,1}, {4,3}, {4,5}, {4,1}, {4,3}, {4,5}, {4,1}, {5,1} };
							
	/* Add the raw array to a vector for easier transport */
	NoteSequenceData* notes = new NoteSequenceData(notelist, notelist + 34);
	
	/* Build our note-based sequence */
	NoteSequencer* sequencer = NoteSequencer::create(notes, C, Key::SCALE_MAJOR, DIV_EIGHTH, DUE_SPI_4822_15);
	
	sequencer->setgate(Gate::create(DUE_OUT_D00, 75));
	
	fixedclock->registerDevice(sequencer);
	
	EventManager::registerDevice(fixedclock);
}

void loop() 
{
	EventManager::loop();
}
```


For more specific examples, skip to [Tutorial](https://github.com/nw2s/b/wiki/03-Tutorial:-Clocks). For more details on how to get up and running, continue to [Setup](https://github.com/nw2s/b/wiki/02-Setup)

