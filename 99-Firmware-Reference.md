[TOC]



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

