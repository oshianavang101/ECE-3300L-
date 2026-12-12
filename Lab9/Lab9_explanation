Lab 9 - Vending Machine

This lab builds a vending machine controller on the FPGA board. The machine sells a single item that costs a quarter (25 cents). It accepts nickels (5), dimes (10), and quarters (25) only. When enough coins have been inserted, it dispenses the item and any change that is due. The top module is vending_top.v.

The system uses the board as follows:

```
Board Input / Output     Function
BTNL                     c5 (nickel inserted)
BTNU                     c10 (dime inserted)
BTNR                     c25 (quarter inserted)
BTND                     item_taken
CPU_RESETN               Reset (active low)
LED[0]                   r5 (return a nickel)
LED[1]                   r10 (return a dime)
LED[2]                   r20 (return two dimes)
LED[3]                   dispense
Seven-segment display    Total inserted and change due
```

The FSM controller has the following inputs and outputs:

```
Inputs:    c5, c10, c25, item_taken
Outputs:   dispense, r5, r10, r20
```

1. Top Module Ports

The top module receives:

```text
input CLK100MHZ
input CPU_RESETN
input BTNL, BTNU, BTNR, BTND
output [3:0] LED
output [6:0] SEG
output DP
output [7:0] AN
```

2. Button Inputs

Each push button goes through the provided button module. Only the positive-edge output (p_edge) is used. It produces a clean one-clock-cycle pulse each time the button is pressed:

```text
button B_NICKEL  (.clk(CLK100MHZ), .reset_n(CPU_RESETN), .noisy(BTNL),
                  .debounced(), .p_edge(c5), .n_edge(), ._edge());
button B_DIME    (.clk(CLK100MHZ), .reset_n(CPU_RESETN), .noisy(BTNU),
                  .debounced(), .p_edge(c10), .n_edge(), ._edge());
button B_QUARTER (.clk(CLK100MHZ), .reset_n(CPU_RESETN), .noisy(BTNR),
                  .debounced(), .p_edge(c25), .n_edge(), ._edge());
button B_TAKEN   (.clk(CLK100MHZ), .reset_n(CPU_RESETN), .noisy(BTND),
                  .debounced(), .p_edge(item_taken), .n_edge(), ._edge());

```

Because each press gives exactly one pulse, holding a button down inserts only one coin. The unused outputs are left unconnected.

3. Vending FSM

The vending_fsm module is the controller. It takes the four input pulses and produces the control outputs. It also outputs the total amount inserted and the change due:

```text
vending_fsm FSM (
    .clk(CLK100MHZ), .reset_n(CPU_RESETN),
    .c5(c5), .c10(c10), .c25(c25), .item_taken(item_taken),
    .dispense(dispense), .r5(r5), .r10(r10), .r20(r20),
    .total(total), .change(change)
);

```

```text
dispense = the item should be dispensed or has been dispensed
r5       = return a nickel
r10      = return a dime
r20      = return two dimes
total    = 6-bit amount inserted, in cents
change   = 6-bit change due, in cents
```

4. LEDs

The four control outputs are shown on the LEDs:

```text
assign LED = {dispense, r20, r10, r5};
```

```text
LED[3] = dispense
LED[2] = r20
LED[1] = r10
LED[0] = r5
```


5. Binary to Decimal Digits
The total and the change are binary numbers, so they are split into tens and ones digits for the display:

```text
wire [3:0] t_tens = total  / 10;
wire [3:0] t_ones = total  % 10;
wire [3:0] c_tens = change / 10;
wire [3:0] c_ones = change % 10;
```

For example:

```text
total = 35  ->  t_tens = 3, t_ones = 5
change = 5  ->  c_tens = 0, c_ones = 5
```

6. Seven-Segment Display

The seg7_driver takes eight 4-bit digits. The total is shown on the two leftmost digits and the change on the two rightmost digits. The four digits in the middle are blanked:

```text
seg7_driver DISP (
    .clk(CLK100MHZ), .reset_n(CPU_RESETN),
    .digits({t_tens, t_ones, 16'h0000, c_tens, c_ones}),
    .blank(8'b0011_1100),
    .seg(SEG), .an(AN)
);
assign DP = 1'b1;
```

```text
Digit:    7        6        5  4  3  2    1        0
Shows:    t_tens   t_ones   (blank)        c_tens   c_ones
```

The blank input has a 1 for each digit that is turned off (digits 5 to 2). The decimal point is not used. DP is driven high, which turns it off because the display is active low.

Overall Operation

Each coin button gives a one-cycle pulse to vending_fsm. The FSM adds up the coins and shows the running total on the display. When the total reaches a quarter or more, it asserts dispense and, if the total is over a quarter, it asserts r5, r10, or r20 to return the change due, which is shown on the display. After the item is taken (item_taken), the FSM goes back to accepting coins for the next item.

