[[/images/nixie.png]]

# A Detailed Look at the Clocks

Before we take a look at the next round of MIDI support updates, I wanted to take a little time to talk about the different clocks available on the ‘b.

For most modules, their role is clear. There are clock generators. There are clocked devices. Clocks feed clocked devices. Generally there is little in between. Yes, there are some clock dividers and shuffle generators, but those still qualify as clock generators and generally feed clocked/triggered devices.

The ‘b is a tad bit more complicated. It can be a clock generator. It can be a clocked device. Not only that, but there are algorithms and sketches that can be clocked either from an external source or from one of the internal clocks. In some cases, the behavior may change depending on how it’s clocked.

So we’ll try to clarify things a little by describing the architecture of timing within the ‘b framework as well as give some concrete examples of how you might be able to perform some common and no-so-common tasks using the various clocks in combination with some of the various devices available to you with in the ‘b framework.