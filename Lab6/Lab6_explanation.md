Lab 6 - Stopwatch

This lab builds a stopwatch on the FPGA board. The time is shown on the seven-segment display in the format MM.SS.FF. The top module is stopwatch_top.v.

The stopwatch supports:

```
Input          Action
btn_c          Start / pause / continue (middle push button)
reset_n        Reset the stopwatch to 00.00.00 (CPU reset button)
```

The displayed time is formatted as:

```
MM    minutes                 00 -> 59
SS    seconds                 00 -> 59
FF    hundredths of a second  00 -> 99
```

1. Top Module Ports
The top module receives:

```text
input clk, reset_n
input btn_c
output [6:0] sseg
output DP
output [7:0] AN
output led
```

The led output shows whether the stopwatch is running.

2. Button Synchronizer and Debouncer
The push button is asynchronous and noisy, so it is first passed through two flip-flops to avoid metastability:

```text
s1 <= btn_c;
s2 <= s1;
```

A timer_parameter module generates a slow sampling tick (tick_db). The synchronized button value is only sampled when this tick fires:

```text
timer_parameter #(.FINAL_VALUE(DB_FINAL)) u_db (...);
if (tick_db) samp <= s2;
```

With a 100 MHz clock and DB_FINAL = 499_999, the tick fires every 500,000 clock cycles (5 ms). Contact bounce is shorter than this, so the sampled signal is stable.

The button module then turns the sampled level into a single one-clock-cycle pulse:

```text
button u_btn (.clk(clk), .in(samp), .out(btn_pulse));
```

3. Run / Pause Control
Each button pulse toggles the run flip-flop. The CPU reset clears it, so the stopwatch starts paused:

```text
always @(posedge clk, negedge reset_n)
    if (~reset_n)       run <= 1'b0;
    else if (btn_pulse) run <= ~run;
assign led = run;
```

```text
run = 0 -> paused (time is held)
run = 1 -> running
```

4. Hundredth-of-a-Second Tick
A second timer_parameter generates one tick every hundredth of a second. It is only enabled while the stopwatch is running:

```text
timer_parameter #(.FINAL_VALUE(TICK_FINAL)) u_tick (.enable(run), .done(tick_raw));
assign tick = tick_raw & run;
```

With TICK_FINAL = 999_999, the timer counts 1,000,000 clock cycles, which is 10 ms at 100 MHz, or 1/100 of a second.

5. Cascaded Counters
Six counters make up MM.SS.FF. Each counter only counts when every counter below it is at its maximum value and the tick arrives:

```text
Counter   Digit            Range   Module
u_ff0     FF ones          0-9     BCD_counter
u_ff1     FF tens          0-9     BCD_counter
u_s0      SS ones          0-9     BCD_counter
u_s1      SS tens          0-5     mod_counter_input (FINAL_VALUE = 5)
u_m0      MM ones          0-9     BCD_counter
u_m1      MM tens          0-5     mod_counter_input (FINAL_VALUE = 5)
```

The enables are chained with AND gates:

```text
e_ff1 = tick  & d_ff0;
e_s0  = e_ff1 & d_ff1;
e_s1  = e_s0  & d_s0;
e_m0  = e_s1  & d_s1;
e_m1  = e_m0  & d_m0;
```

The done signal of each counter is high when it is at its maximum. The seconds-tens digit has no done output, so it is computed:

```text
assign d_s1 = (s1d == 4'd5);
```

For example:

```text
00.00.99 + 1 tick = 00.01.00
00.59.99 + 1 tick = 01.00.00
59.59.99 + 1 tick = 00.00.00
```

6. Display
The six digits are sent to display_mux, which drives the seven-segment display:

```text
display_mux u_disp (
    .d0(ff0), .d1(ff1), .d2(s0), .d3(s1d), .d4(m0), .d5(m1),
    .sseg(sseg), .dp(DP), .an(AN));
```

```text
d5 d4 . d3 d2 . d1 d0
m1 m0 . s1 s0 . ff1 ff0
```

The decimal point output (DP) is used as the separator between minutes, seconds, and hundredths.

Overall Operation

The middle button is synchronized, debounced, and turned into a pulse that toggles run. While run is 1, the tick timer produces a pulse every 10 ms. This pulse advances the FF counters, and the carries cascade up to the seconds and minutes. The six BCD digits go to display_mux, which shows them as MM.SS.FF. Pressing the button again pauses the count, and the CPU reset button clears everything to 00.00.00.
