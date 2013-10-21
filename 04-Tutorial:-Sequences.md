When you want to play a sequence of notes... you use a sequence. A `NoteSequence` to be exact. I apologize ahead of time, but this will be the first tutorial where a bit of C++ knowledge will help keep you from getting completely confused. Otherwise, just focus on the bigger picture and don't worry about the syntax details. 

### Notation

First, let's talk a little bit about notation. We are specifying the notes of a sequence as a tuple of octave and scale degree. Even though 'degree' may not be the proper musical terminology, that's what we'll use to specify the index of the note within the scale. For major and minor scales, it will make perfect sense.

Here are some examples - though we'll have a better way of describing them a little later.

    ScaleNote root = { 0, 1 };
    ScaleNote fifth = { 0, 5 };
    ScaleNote octave = { 1, 1 };
    ScaleNote highest = { 5, 1 };

A modular synth operates on control voltages of 0-5V representing a total of 4 complete octaves and one last note on top. basically C0 through C5. 



