
* [CLASSES](#classes)
 * [Clocks](#clocks)
    * [FixedClock](#fixedclock)
       * [JSON](#json)
       * [C++](#c)
    * [RandomTempoClock](#randomtempoclock)
       * [JSON](#json-1)
       * [C++](#c-1)
    * [VariableClock](#variableclock)
    * [JSON](#json-2)
    * [C++](#c-2)
 * [Devices](#devices)
    * [ByteBeat](#bytebeat)
       * [JSON](#json-3)
       * [C++](#c-3)
    * [CVNoteSequencer](#cvnotesequencer)
       * [JSON](#json-4)
       * [C++](#c-4)
    * [CVSequencer](#cvsequencer)
       * [JSON](#json-5)
       * [C++](#c-5)
    * [DiscreteNoise](#discretenoise)
       * [JSON](#json-6)
       * [C++](#c-6)



## CLASSES

### Clocks

Clocks represent a beat-based device that can be used to drive any device that requires beats and/or a regular clock signal. Note that not all devices require clocks, but those that do are typically sequencers, triggers, or synchronized LFOs of some sort.

Any number of independent clocks may be defined in a C++ sketch, but only one clock per program is supported using JSON notation.

#### FixedClock

Represents a beat clock that has a fixed tempo and a given number of beats per measure or phrase.

| Parameter | Description                  |
| :-------- | :--------------------------- |
| tempo     | tempo per division in BPM    |
| beats     | divisions per measure/phrase |

##### JSON

```json
{
        "type" : "FixedClock",
        "tempo" : 120,
        "beats" : 16            
}
```

##### C++

```c++
Clock* FixedClock::create(tempo, beats);
```

#### RandomTempoClock

The RandomTempoClock is a clock whose tempo varies randomly within a specified range from measure to measure. With more extreme settings you can easily achieve a drunken walk. At more subtle settings, the clock produces a more human feel where the tempo will change by only a BPM or two from measure to measure.

| Parameter | Description                       |
| :-------- | :-------------------------------- |
| minTempo  | minimum tempo per division in BPM |
| maxTempo  | maximum tempo per division in BPM |
| beats     | divisions per measure/phrase      |

##### JSON

```json
{
        "type" : "RandomTempoClock",
        "minTempo" : 30,
        "maxTempo" : 240,
        "beats" : 16            
 },
```

##### C++

```c++
Clock* randomclock = RandomTempoClock::create(40, 100, 8);
```

#### VariableClock

The VariableClock is a clock whose tempo is voltage controlled and can vary from a minimum value to a maximum value.

| Parameter  | Description                            |
| :--------- | :------------------------------------- |
| minTempo   | minimum tempo per division in BPM      |
| maxTempo   | maximum tempo per division in BPM      |
| tempoInput | analog input for tempo voltage control |
| beats      | divisions per measure/phrase           |

#### JSON

```json
{
        "type" : "VariableClock",
        "minTempo" : 30,
        "maxTempo" : 240,
        "tempoInput" : 1,
        "beats" : 16            
},
```

#### C++

```c++
Clock* c = VariableClock::create(25, 525, DUE_IN_A00, 16);
```

### Devices

#### ByteBeat

The Bytebeat device is an oscillator that generates sounds using a small C function that uses bitwise logic and math. The sounds can range from noisy and glitchy to something not unlike a chiptune osc. There is currently only a limited selection of algorithms, but they can easily be added [if you take a look at the MW thread](http://www.muffwiggler.com/forum/viewtopic.php?t=115011).

<iframe width="100%" height="166" scrolling="no" frameborder="no" src="https://w.soundcloud.com/player?url=https%3A%2F%2Fsoundcloud.com%2Fscottwilson%2Fanother-bytebeat-demo&amp;auto_play=false&amp;show_comments=false" style="margin: 0px; padding: 0px; border: 0px; outline: 0px; font-size: 14px; vertical-align: baseline; background: rgb(255, 255, 255); max-width: 100%; color: rgb(58, 58, 58); font-family: &quot;Open Sans&quot;, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 500; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></iframe>

| Parameter    | Description                                                  |
| :----------- | :----------------------------------------------------------- |
| dacOutput    | Audio jack to use for output                                 |
| sampleRate   | Input to use for sample frequency                            |
| analogInput1 | Optional. Input to use for parameter 1                       |
| analogInput2 | Optional. Input to use for parameter 2                       |
| analogInput3 | Optional. Input to use for parameter 3                       |
| algorithm    | Index of algorithm to use                                    |
| offset       | Sample offset. Useful when you have two oscs with the same parameters for stereo spread. |

##### JSON

```json
    {
        "type" : "ByteBeat",
        "dacOutput" : 1,
        "sampleRate" : 1,
        "analogInput1" : 2,
        "analogInput2" : 3,
        "analogInput3" : 4,
        "algorithm" : 1,
        "offset" : 1
    }       

```

##### C++

```c++
VCO* bytebeat0 = ByteBeat::create(DUE_DAC0, DUE_IN_A00, 0, DUE_IN_A02, DUE_IN_A04, DUE_IN_A06, 0);
```

#### CVNoteSequencer

CVNoteSequencer is a voltage-controlled sequencer whose sequence index is determined by a control voltage between 0 and 5V. This means that you can “play” a sequence manually, using one of the analog inputs, just as if you were dragging a bow across a string. This sequencer is very playable and could benefit from any number of continuous CV-generation devices – ribbons, mod wheels, pedals, thermometers, etc.

The sequencer is setup just like a standard NoteSequencer, but rather than a clock division value, an analog input is defined.

<iframe width="100%" height="166" scrolling="no" frameborder="no" src="https://w.soundcloud.com/player?url=https%3A%2F%2Fsoundcloud.com%2Fscottwilson%2Fvoltage-controlled-sequencer-demo&amp;auto_play=false&amp;show_comments=false" style="margin: 0px; padding: 0px; border: 0px; outline: 0px; font-size: 14px; vertical-align: baseline; background: rgb(255, 255, 255); max-width: 100%; color: rgb(58, 58, 58); font-family: &quot;Open Sans&quot;, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 500; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></iframe>

This demo consists of the JSON example below with the CV output routed to a Z3000mII. The sin signal is routed to an Intellijel µfold. The trigger output is routed to a Function which is then modulating the µfold. All of this is then coated in a hefty portion of delay and reverb.

As the notes change, you can hear that the triggered Function initiates a slow modulation in the harmonic content of the signal.

<iframe width="100%" height="166" scrolling="no" frameborder="no" src="https://w.soundcloud.com/player?url=https%3A%2F%2Fsoundcloud.com%2Fscottwilson%2Fvoltage-controlled-sequencer-demo-2&amp;auto_play=false&amp;show_comments=false" style="margin: 0px; padding: 0px; border: 0px; outline: 0px; font-size: 14px; vertical-align: baseline; background: rgb(255, 255, 255); max-width: 100%; color: rgb(58, 58, 58); font-family: &quot;Open Sans&quot;, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 500; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></iframe>

The second demo is also included in the sample JSON files, but is routed slightly differently. Rather than manually modulating the CV input, a Dixie in a very slow LFO mode is routed to the analog input, attenuated and modulates the position of the sequence. When a note change is triggered, a gate signal goes out on digital 01 and is routed to an ADSR which is sent to a VCA. The note CV output is sent to an E350 Morphing Terrarium which is then also sent to a slightly overdriven SeM20 before recording and having some delay and reverb added.

| Parameter    | Description                                                  |
| :----------- | :----------------------------------------------------------- |
| analogOutput | Analog output to use for CV output                           |
| analogInput  | Analog input for CV control of the sequence postion          |
| gateOutput   | Optional. Digital output to use for note triggers            |
| gateDuration | Optional. Duration in milliseconds of gate output            |
| root         | Scale root note                                              |
| scale        | Scale name                                                   |
| randomize    | specifies whether or not the notes sequence should be played in random order |
| notes        | sequence of notes for the note sequencer                     |

##### JSON

```json
    {
        "type" : "CVNoteSequencer",
        "analogOutput" : 2,
        "analogInput" : 1,
        "gateOutput" : 1,
        "gateLength" : 125,
        "root" : "C",
        "scale" : "major",
        "randomize" : false,
        "notes" : [
 
            [1,1], [1,3], [1,5], [1,1],
            [1,3], [1,5], [1,1], [1,5],
            [2,1], [2,3], [2,5], [2,1],
            [2,3], [2,5], [2,1], [2,5],
            [3,1], [3,3], [3,5], [3,1],
            [3,3], [3,5], [3,1], [3,5]
 
        ]
    }       
```

##### C++

```c++
    /* Set up the note data for the sequence */
    SequenceNote notelist[34] = { {1,1}, {1,3}, {1,5}, {1,1}, {1,3}, {1,5}, {1,1}, {1,5}, 
                                  {2,1}, {2,3}, {2,5}, {2,1}, {2,3}, {2,5}, {2,1}, {2,5}, 
                                  {3,1}, {3,3}, {3,5}, {3,1}, {3,3}, {3,5}, {3,1}, {3,5}, 
                                  {4,1}, {4,3}, {4,5}, {4,1}, {4,3}, {4,5}, {4,1}, {5,1} };
 
    /* Add the raw array to a vector for easier transport */
    NoteSequenceData* notes = new NoteSequenceData(notelist, notelist + 34);
 
    /* Build our note-based seuqnce */
    Sequencer* sequencer = CVNoteSequencer::create(notes, C, MAJOR, DUE_SPI_4822_02, DUE_IN_A02);

```

#### CVSequencer

The CVSequencer is your run-of-the-mill CV sequencer. Or not. The CVSequencer can operate as a clocked sequencer operating over a number of preset voltages. The preset list of voltages may be randomized, but fixed values, or it may generate completely random voltages over a specified range.

| Parameter    | Description                                                  |
| :----------- | :----------------------------------------------------------- |
| analogOutput | Analog output to use for CV output                           |
| gateOutput   | Optional. Digital output to use for note triggers            |
| gateDuration | Optional. Duration in milliseconds of gate output            |
| division     | note division where quarter notes are equal to clock ticks   |
| randomize    | specifies whether or not the notes sequence should be played in random order |
| values       | sequence of integer millivolt values for the note sequencer  |
| min          | minimum value when used as a random CV                       |
| max          | maximum value when used as a random CV                       |

##### JSON

```json
        {
            "type" : "CVSequencer",
            "division" : "sixteenth",
            "analogOutput" : 2,
            "randomize" : false,
            "gateOutput" : 1,
            "gateLength" : 20,
            "values" : [
 
                0, 1000, 2000, 3000, 4000, 5000
 
            ]
        },
 
        {
            "type" : "CVSequencer",
            "division" : "triplet eighth",
            "analogOutput" : 3,
            "gateOutput" : 2,
            "gateLength" : 125,
            "min" : 0,
            "max" : 5000
        }       
```

##### C++

```c++
Sequencer* cvsequencer = CVSequencer::create(800, 1000, DIV_QUARTER, DUE_SPI_4822_03);
```

#### DiscreteNoise

DiscreteNoise is an oscillator that generates signal with random values that change at a variable sample rate. The resulting sound is very chiptune-y.

<iframe width="100%" height="166" scrolling="no" frameborder="no" src="https://w.soundcloud.com/player?url=https%3A%2F%2Fsoundcloud.com%2Fscottwilson%2Fnw2s-b-discrete-noise-demo&amp;auto_play=false&amp;show_comments=false" style="margin: 0px; padding: 0px; border: 0px; outline: 0px; font-size: 14px; vertical-align: baseline; background: rgb(255, 255, 255); max-width: 100%; color: rgb(58, 58, 58); font-family: &quot;Open Sans&quot;, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 500; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></iframe>

| Parameter   | Description                       |
| :---------- | :-------------------------------- |
| dacOutput   | audio jack to use for output      |
| analogInput | input to use for sample frequency |

##### JSON

```json
    {
        "type" : "DiscreteNoise",
        "dacOutput" : 1,
        "analogInput" : 1,
    }       
```

##### C++

```c++
VCO* vco = DiscreteNoise::create(DUE_DAC0, DUE_IN_A00);
```

