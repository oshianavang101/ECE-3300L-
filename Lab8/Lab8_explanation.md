Lab 8 - Parking Lot Occupancy Counter

This lab builds a parking lot occupancy counter on the FPGA board. An FSM watches two sensors (a, b) to detect cars entering and exiting, and an up/down counter keeps the number of cars in the lot. The top module is parking_top.v.

The system uses the board as follows:

```
Board Input / Output     Function
BTNL                     Sensor a
BTNR                     Sensor b
CPU_RESETN               Reset (active low), sets the count to 0
Seven-segment display    Number of cars in the lot
LED[15:8]                Count in binary
LED[1:0]                 Debounced b and a (LED[1] = b, LED[0] = a)
```

The FSM detects the following sequence of (a, b) values when a car enters:

```
00 -> 10 -> 11 -> 01 -> 00
```

A car exiting is the mirror image of this sequence, with the sensors triggered in the opposite order:

```
00 -> 01 -> 11 -> 10 -> 00
```

1. Top Module Ports
The top module receives:

```text
input CLK100MHZ
input CPU_RESETN
input BTNL
input BTNR
output [15:0] LED
output [6:0] SEG
output DP
output [7:0] AN
```

2. Input Synchronizers
The push buttons are asynchronous to the 100 MHz clock, so each one passes through a two flip-flop synchronizer to avoid metastability:

```text
always @(posedge CLK100MHZ)
begin
    sync_a <= {sync_a[0], BTNL};
    sync_b <= {sync_b[0], BTNR};
end
```

The output of the second flip-flop (sync_a[1] and sync_b[1]) is the synchronized signal.

3. Debouncers
Each synchronized button goes through its own debouncer_delayed module, which removes contact bounce:

```text
debouncer_delayed DB_A(.clk(CLK100MHZ), .reset_n(CPU_RESETN),
                       .noisy(sync_a[1]), .debounced(a_db));
debouncer_delayed DB_B(.clk(CLK100MHZ), .reset_n(CPU_RESETN),
                       .noisy(sync_b[1]), .debounced(b_db));
```

The debounced signals a_db and b_db mimic the two sensor outputs.

4. Parking Core
The parking_core module contains the FSM and the up/down counter:

```text
parking_core CORE0(
    .clk(CLK100MHZ), .reset_n(CPU_RESETN),
    .a(a_db), .b(b_db),
    .car_enter(car_enter), .car_exit(car_exit),
    .count(count)
);
```

```text
car_enter = 1 for one clock cycle when a car enters
car_exit  = 1 for one clock cycle when a car exits
count     = 8-bit number of cars in the lot
```

The car_enter pulse makes the counter count up and the car_exit pulse makes it count down, so a single up/down counter keeps the total.

5. Seven-Segment Display
The count is shown on the seven-segment display with the sevenseg_driver module:

```text
sevenseg_driver SSD0(
    .clk(CLK100MHZ), .reset_n(CPU_RESETN),
    .count(count), .seg(SEG), .an(AN)
);
assign DP = 1'b1;
```

The decimal point is not used. DP is driven high, which turns it off because the display is active low.

6. LEDs
The 16 LEDs show the count and the two sensor signals:

```text
assign LED = {count, 6'b0, b_db, a_db};
```

```text
LED[15:8] = count
LED[7:2]  = 0 (unused)
LED[1]    = b_db
LED[0]    = a_db
```

This makes it easy to see the debounced button states while testing.

Overall Operation

The two buttons are synchronized and debounced, then passed to parking_core as the sensor signals a and b. The FSM follows the sequence of sensor values and pulses car_enter or car_exit when a full entry or exit sequence is completed. The up/down counter changes by one on each pulse, and the result is shown on the seven-segment display and the LEDs. Pressing only one button and releasing it (a pedestrian) does not complete a sequence, so the count does not change.

