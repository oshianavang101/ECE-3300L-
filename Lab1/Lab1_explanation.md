Lab 1 — Building a Multiplier and Simple Calculator
This lab builds a 4-bit multiplier using a carry-save adder structure. The multiplier is then combined with a 4-bit adder/subtractor to create a simple calculator.

The calculator supports:
```
op_sel[1:0]	Operation
00	        Addition
01	        Subtraction
10	        Multiplication
11	        Multiplication
```
The inputs x and y are 4-bit unsigned values.
1. Carry-Save Multiplier
The multiplier receives:
```
input [3:0] m, q
output [7:0] p
```
Each bit of q is ANDed with every bit of m to create partial products:
```text
mq[k] = m[k] & q;
```
For example:
```text
m × q[0]
m × q[1]
m × q[2]
m × q[3]
```
Each partial product is shifted according to its bit position. Full adders then add the partial-product rows together.

The multiplier produces an 8-bit result because two 4-bit numbers can require up to 8 bits:
```
1111 × 1111 = 225 = 11100001
```
2. Adder/Subtractor
The calculator uses the provided adder_subtractor:
```
adder_subtractor #(.n(4)) add_sub (
    .x(x),
    .y(y),
    .add_n(op_sel[0]),
    .s(sum),
    .c_out(carry_out),
    .overflow(overflow)
);
```
op_sel[0] selects addition or subtraction:
```
op_sel[0] = 0 → addition
op_sel[0] = 1 → subtraction
```
The module produces:
- sum: 4-bit arithmetic result
- carry_out: carry from addition
- overflow: signed arithmetic overflow indication
3. Zero Extension
The adder/subtractor output is only 4 bits, but the final calculator result is 8 bits.

Therefore, the 4-bit result is zero-extended:
```
assign sum_extended = {4'b0000, sum};
```
For example:
```
sum = 1010
sum_extended = 00001010
```
The multiplier already produces an 8-bit output, so it does not need extension.
4. Result Multiplexer
The final multiplexer chooses between the arithmetic result and the multiplication result:
```
op_sel[1] = 0 → choose addition/subtraction
op_sel[1] = 1 → choose multiplication
```
Conceptually:
```
result = op_sel[1] ? product : sum_extended;
```
Overall Operation
The same inputs x and y go to both arithmetic blocks:
x, y → adder/subtractor
x, y → multiplier
The operation select controls both parts:
op_sel[0] controls add/subtract
op_sel[1] controls arithmetic/multiplication selection
The final 8-bit multiplexer sends either the zero-extended arithmetic result or the multiplier result to result[7:0]. The carry and overflow signals are displayed separately on LEDs.
similar here there is no sketch required but Ill put in a simple one anyways
