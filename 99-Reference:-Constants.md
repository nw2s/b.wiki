## Rhythms and Patterns

### Clock Divisions

Note that the quarter note is always 1:1 with the clock tempo and all other clock divisions/multiples are relative to that. 

* DIV_WHOLE
* DIV_HALF
* DIV_HALF_DOT
* DIV_QUARTER
* DIV_QUARTER_DOT
* DIV_QUARTER_TRIPLET
* DIV_EIGHTH
* DIV_EIGHTH_DOT
* DIV_EIGHTH_TRIPLET
* DIV_SIXTEENTH
* DIV_SIXTEENTH_DOT
* DIV_SIXTEENTH_TRIPLET
* DIV_THIRTYSECOND
* DIV_THIRTYSECOND_DOT
* DIV_THIRTYSECOND_TRIPLET

If you look at the code for these, you see that they are all simply integer constants. I purposefully did not make them typesafe (enums) to give the end user a little more flexibility in defining clock divisions for their sequences.

The value of the integer is simply the decimal fraction (or multiple) of a beat timed to the clock tick. I multiply by 1000 to avoid floating point math and find that effectively having three decimal places of precision is sufficient for millisecond-accurate timing. 

Let's say you want an eighth note pentuplet (Does that exist?). Take the quarternote value and divide by 5. 200 would be its clock division.

## Notes and Scales

### Scale Types

* MAJOR
* MINOR
* CHROMATIC

### Note Names

* C
* C_SHARP
* D_FLAT
* D
* D_SHARP
* E_FLAT
* E
* F
* F_SHARP
* G_FLAT
* G
* G_SHARP
* A_FLAT
* A
* A_SHARP
* B_FLAT
* B

## Input and Output

### Ardcore Analog In

* ARDCORE_IN_A0
* ARDCORE_IN_A1
* ARDCORE_IN_A2
* ARDCORE_IN_A3
* ARDCORE_IN_A4
* ARDCORE_IN_A5

### Ardcore Analog Out

* ARDCORE_DAC

### Ardcore Digital In

* ARDCORE_CLOCK_IN

### Ardcore Digital Out

* ARDCORE_OUT_D0
* ARDCORE_OUT_D1
* ARDCORE_OUT_EX_D0
* ARDCORE_OUT_EX_D1
* ARDCORE_OUT_EX_D2
* ARDCORE_OUT_EX_D3
* ARDCORE_OUT_EX_D4
* ARDCORE_OUT_EX_D5
* ARDCORE_OUT_EX_D6
* ARDCORE_OUT_EX_D7
* ARDCORE_OUT_PIN_13

### nw2s::b Analog In

* DUE_IN_A00
* DUE_IN_A01
* DUE_IN_A02
* DUE_IN_A03
* DUE_IN_A04
* DUE_IN_A05
* DUE_IN_A06
* DUE_IN_A07
* DUE_IN_A08
* DUE_IN_A09
* DUE_IN_A10
* DUE_IN_A11


### nw2s::b Analog Out

* DUE_SPI_4822_00
* DUE_SPI_4822_01
* DUE_SPI_4822_02
* DUE_SPI_4822_03
* DUE_SPI_4822_04
* DUE_SPI_4822_05
* DUE_SPI_4822_06
* DUE_SPI_4822_07
* DUE_SPI_4822_08
* DUE_SPI_4822_09
* DUE_SPI_4822_10
* DUE_SPI_4822_11
* DUE_SPI_4822_12
* DUE_SPI_4822_13
* DUE_SPI_4822_14
* DUE_SPI_4822_15

### nw2s::b Digital In

* DUE_IN_D0
* DUE_IN_D1
* DUE_IN_D2

### nw2s::b Digital Out

* DUE_OUT_D0
* DUE_OUT_D1
* DUE_OUT_D2
* DUE_OUT_D3
* DUE_OUT_D4
* DUE_OUT_D5
* DUE_OUT_D6
* DUE_OUT_D7


