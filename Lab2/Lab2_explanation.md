Lab 2 — Binary-to-BCD Converter
This lab converts an 8-bit binary number into a 12-bit Binary Coded Decimal value using the double-dabble, or shift-and-add-3, algorithm.

The lab then connects the converter to the calculator from Lab 1 so the calculator result can be displayed as hundreds, tens, and ones.
Part 1: add_3
The add_3 module prepares one BCD digit before a shift.

A BCD digit is only valid from 0000 through 1001, representing decimal 0 through 9.

If a BCD digit is 5 or greater, adding 3 before shifting corrects the value so that the final result remains valid BCD.
```
A < 5  → S = A
A ≥ 5  → S = A + 3
```
The input and output are both 4 bits:
```
input  [3:0] A;
output [3:0] S;
```
Values from 10 through 15 are unused BCD values, so they can be treated as don’t-care values.
Part 2: bin2bcd
The bin2bcd module accepts:
```
input  [7:0] bin;
output [11:0] bcd;
```
The 12-bit output contains three BCD digits:
```
bcd[11:8] = hundreds
bcd[7:4]  = tens
bcd[3:0]  = ones
```
For example, decimal 255 becomes:
```
Hundreds = 2 → 0010
Tens     = 5 → 0101
Ones     = 5 → 0101

BCD = 0010_0101_0101
```
Double-dabble process
The algorithm performs one shift for every input binary bit.

For each step:
1. Check every current BCD digit.
2. If a digit is 5 or greater, add 3.
3. Shift the entire value left by one bit.
4. Bring in the next binary input bit.
After all 8 bits have been processed, the upper 12 bits contain the BCD result.

The important idea is:
```
Check BCD digits → add 3 when needed → shift left
```
The add_3 modules are combinational blocks, and the wires between them perform the shifts.
Part 3: Calculator with BCD Output
The calculator from Lab 1 already produces an 8-bit binary result.

Its operations are:
```
op_sel	Operation
00	    Addition
01	    Subtraction
1x	    Multiplication
```
The binary result is sent into:
```
bin2bcd
```
The BCD result is then connected to the LEDs.

Each group of four LEDs represents one decimal digit:
```
LED11–LED8 → hundreds
LED7–LED4  → tens
LED3–LED0  → ones
```
Negative Subtraction Results
The bin2bcd converter assumes a positive binary value. A subtraction such as:
```
3 - 7 = -4
```
does not directly look like positive decimal 4 in binary. It appears as a two’s-complement value.

The calculator must therefore:
1. Detect whether the subtraction result is negative.
2. Take the two’s complement to find the magnitude.
3. Convert the positive magnitude to BCD.
4. Turn on LED13 to indicate the result is negative.

Main Concepts Learned
- BCD represents each decimal digit using four bits.
- BCD digits cannot contain values greater than 9.
- The double-dabble algorithm uses add-3 correction before shifting.
- An 8-bit binary value requires 12 bits to represent three BCD digits.
- A binary calculator result can be converted into a format suitable for decimal display.
- Negative values require magnitude conversion before being sent to the BCD converter.
