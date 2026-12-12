Lab 5 - Seven-Segment Display Driver (Counter Application)

This part uses the time-multiplexed seven-segment driver (sseg_driver) to display the value of an up/down/load counter. The top module is counter_application.v.

The counter application supports:

```
Input          Action
btn_up         Count up
btn_down       Count down
btn_load       Load the value on the switches
reset_n        Reset the counter to 0 (CPU reset button)
```
The counter is 8 bits wide, so it counts from 0 to 255.

1. Top Module Ports
The top module receives:

```text
input clk, reset_n
input btn_up, btn_down, btn_load
input [7:0] sw
output [6:0] sseg
output [7:0] AN
output DP
```

2. Button Conditioning
Each push button goes through the provided button module, which produces a clean one-clock-cycle pulse:

```text
button up_button   (.clk(clk), .in(btn_up),   .out(up_pulse));
button down_button (.clk(clk), .in(btn_down), .out(down_pulse));
button load_button (.clk(clk), .in(btn_load), .out(load_pulse));
```

The three pulses are ORed together to make the counter enable:

```text
wire any_pulse = up_pulse | down_pulse | load_pulse;
```

3. Up/Down/Load Counter
The counter uses the provided udl_counter, parameterized to 8 bits:

```text
udl_counter #(.BITS(8)) counter0 (
    .clk(clk),
    .reset_n(reset_n),
    .enable(any_pulse),
    .up(up_pulse),
    .load(load_pulse),
    .D(sw),
    .Q(count)
);
```

How the control signals work:

```text
up_pulse   = 1 -> count up
up_pulse   = 0 -> count down (only matters when enable is 1)
load_pulse = 1 -> count <= sw
reset_n    = 0 -> count <= 0
```

The counter only changes when a button is pressed (enable = any_pulse). Pressing the down button gives enable = 1 and up = 0, so the counter counts down.

4. Binary to BCD
The seven-segment driver shows hex digits, so the 8-bit binary count is converted to decimal digits with bin2bcd (from Lab 2):

```text
bin2bcd bcd0 (
    .bin(count),
    .hundreds(hundreds),
    .tens(tens),
    .ones(ones)
);
```

For example:

```text
count = 8'b01111011 (123)
hundreds = 0001, tens = 0010, ones = 0011
```

5. Leading Zero Suppression
Unused leading digits are turned off so 7 displays as "7" and not "007":

```text
wire show_tens     = (count >= 10);
wire show_hundreds = (count >= 100);
```

The ones digit is always on.

6. Seven-Segment Driver
Each driver input I is 6 bits, as specified in Part 2:

```text
I[5]   = digit enable
I[4:1] = hex number
I[0]   = decimal point
```

The inputs are connected as follows:

```text
I0 = {1'b1,          ones,     1'b0}   // ones, always on
I1 = {show_tens,     tens,     1'b0}   // tens, on if count >= 10
I2 = {show_hundreds, hundreds, 1'b0}   // hundreds, on if count >= 100
I3-I7 = 6'b000000                      // unused digits, disabled
```
The driver is instantiated with the timer value found in Part 1:
```text
sseg_driver #(.FINAL_VALUE(99_999)) display ( ... );
```

With a 100 MHz clock, a timer value of 99,999 moves to the next digit about every 1 ms. All 8 digits are refreshed in about 8 ms (roughly 125 Hz), which is fast enough that the display looks continuous with no visible flicker.

Overall Operation

The buttons are conditioned into pulses, and the pulses control the up/down/load counter. The counter value goes through bin2bcd, and the three decimal digits go to the first three inputs of sseg_driver. The driver cycles through the digits and generates sseg, AN, and DP. The remaining digits are disabled.
