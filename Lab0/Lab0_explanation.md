Lab 0 — Switches, LEDs, and Multiplexers
This lab demonstrates how to design and reuse multiplexers in Verilog. A multiplexer selects one of several inputs and sends the selected value to the output.

The lab contains two parts:
1. Build a 1-bit 2-to-1 multiplexer in three different Verilog styles.
2. Reuse the 2-to-1 multiplexer to build a 3-bit 4-to-1 multiplexer.

Part 1: 1-bit 2-to-1 Multiplexer
A 2-to-1 multiplexer has two data inputs, one select input, and one output.
```text
s = 0 → m = x
s = 1 → m = y
```
The Boolean equation is:
```text
m = (~s & x) | (s & y);
```

The two AND gates select either x or y. The OR gate combines the selected result.
Three implementation styles
Gate-level/structural style
The multiplexer is built from logic gates:
```
assign m = (~s & x) | (s & y);
```

This directly represents the Boolean equation.
Dataflow/simple style
The same behavior can be written using a conditional operator:
```
assign m = s ? y : x;
```

This means:
```
if s = 0, choose x
if s = 1, choose y
```

Behavioral style
The behavior can also be described with an always block:
```
always @(*) begin
    if (s == 1'b0)
        m = x;
    else
        m = y;
end
```

All three styles produce the same hardware behavior.
3-bit 2-to-1 Multiplexer
A 3-bit multiplexer uses three 1-bit multiplexers in parallel. 
```
mux_2x1_simple M0(x[0], y[0], s, m[0]);
mux_2x1_simple M1(x[1], y[1], s, m[1]);
mux_2x1_simple M2(x[2], y[2], s, m[2]);
```

Each multiplexer handles one bit:
```
m[0] selects x[0] or y[0]
m[1] selects x[1] or y[1]
m[2] selects x[2] or y[2]
```

The same select signal s controls all three bits.

The sLED output copies the select switch to an LED:
```
assign sLED = s;
```

Part 2: 3-bit 4-to-1 Multiplexer
The 4-to-1 multiplexer has four 3-bit inputs:
```
x, y, z, w
```

It uses two select signals:
```
s1 and s0
```

The circuit is built from three 3-bit 2-to-1 multiplexers.

First stage:
```
f = s0 ? y : x;
g = s0 ? w : z;
```

Second stage:
```
m = s1 ? g : f;
```

Main Concepts Learned
- A multiplexer selects one input based on select signals.
- Boolean gates, dataflow statements, and behavioral blocks can describe the same circuit.
- A wider multiplexer can be built by placing smaller multiplexers in parallel.
- A 4-to-1 multiplexer can be created using three 2-to-1 multiplexers.
- Switches provide the input values, while LEDs display the selected output.

Since there is no required sketch for this lab I won't make it too complicated.
