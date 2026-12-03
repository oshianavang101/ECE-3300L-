Lab 10
This lab builds a Morse-code timing system. The circuit does not translate Morse code into alphabet letters. Instead, it:
1. Measures how long the input signal is high or low.
2. Identifies dots, and dashes.
3. Stores dots and dashes as binary values.
4. Displays the stored pattern and the number of symbols received.
Though the labs wanted me to do dots and dashes in a shorter timeframe, I elongated the unit cycles to make it easier to me. 
The encoding used is:
```text
dot  = 0
dash = 1
```

Part 1: Morse decoder
The Morse decoder receives:
```
b

```

When b is high, the circuit measures the high duration.

When b is low, it measures the silence duration.

With your current timing:
1 unit = 0.3 seconds

The decoder identifies:
```text
dot          ≈ 0.3 seconds high
dash         ≈ 0.9 seconds high
letter gap   ≈ 0.9 seconds low
word gap     ≈ 2.1 seconds low

```

The decoder generates four output pulses:

```
dot
dash
lg
wg

```

These outputs are only asserted briefly when the timing is recognized.
High-time detection
While b = 1, high_count increases.

When b becomes low:

```
short high duration → dot
long high duration  → dash

```

Low-time detection
While b = 0, low_count increases.

When b becomes high again:

```
low for 1 unit → gap between symbols
low for 3 units → letter gap
low for 7 units → word gap

```

The one-unit gap between symbols does not create an output pulse.

Part 2: Morse decoder application
The application connects the decoder to a shift register, counter, and seven-segment display.
Dot and dash conversion
The application uses:

```
assign shift = dot ^ dash;

```

This creates a shift pulse whenever either a dot or dash occurs.

The serial input to the shift register is:

```
dash

```

Therefore:

```
dot  → shift = 1, stored bit = 0
dash → shift = 1, stored bit = 1

```

Why the delayed signals were added
The decoder, shift register, and counter all operate on clock edges. The decoder creates dot or dash at a clock edge, but the shift register would otherwise read the old value during that same edge.

These signals were added:

```
reg shift_delayed;
reg dash_delayed;

```

They delay the pulse by one clock cycle:

```
shift_delayed <= dot ^ dash;
dash_delayed  <= dash;

```

Then the delayed values are sent to the shift register and counter:

```
.shift(shift_delayed),
.S1(dash_delayed)

```

This allows the shift register to correctly store a dash as 1.
Shift register
The 5-bit shift register stores up to five Morse symbols:

```
Q <= {S1, Q[4:1]};

```

The stored values represent the Morse pattern.

For example:
```
A = .-

```

is stored as:
```
01

```

Another example:
```
B = -...

```

is stored as:
1000

The display shows the stored values as 0 and 1, not as actual alphabet letters.
Counter
The counter uses:
```
.enable(shift_delayed)

```

Therefore, it increases once for every dot or dash.

Example:
```
first symbol  → count = 1
second symbol → count = 2
third symbol  → count = 3

```

The counter resets after five symbols using:
```
assign counter_load = (segment_count == 3'd5);

```

and:
.D(3'b000)

Display multiplexer
The FPGA has eight seven-segment digits, but the segment wires are shared. The display multiplexer rapidly activates one digit at a time.

The first five digits show:
```
shift_data[4:0]

```

Each bit appears as either:
0 → dot
1 → dash

The eighth display digit shows:
segment_count

The sixth and seventh digits are unused.
