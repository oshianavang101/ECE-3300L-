Lab 7 - Finite State Machines (FSMs)

This lab describes and tests three finite state machines in Verilog. There is no FPGA implementation for this lab.

The lab has the following modules:

```
Part   Module                     Description
1      dual_sequence_detector.v   FSM from the first video
1      even_odd_conseq00.v        FSM from the second video
2      conseq_sequence.v          Detects 111 or 000 (overlapping allowed)
```
Each FSM has a testbench, and Part 2 also includes a state diagram.

Part 1 - even_odd_conseq00
This FSM is a Moore machine with a clock, a reset, a one-bit input x, and a one-bit output y.

1. Module Ports
```text
input clk
input reset
input x
output y
```

reset is asynchronous and active high.

2. State Encoding
The FSM has six states, encoded with 3 bits:

```text
localparam S0 = 3'd0,
           S1 = 3'd1,
           S2 = 3'd2,
           S3 = 3'd3,
           S4 = 3'd4,
           S5 = 3'd5;
```

3. State Register
The current state is stored in a register that updates on every clock edge. The reset forces the FSM back to S0:

```text
always @(posedge clk or posedge reset) begin
    if (reset) state <= S0;
    else       state <= next_state;
end
```

4. Next-State Logic
The next state depends on the current state and on x:

```text
case (state)
    S0:      next_state = x ? S1 : S2;
    S1:      next_state = x ? S0 : S5;
    S2:      next_state = x ? S1 : S3;
    S3:      next_state = x ? S4 : S3;
    S4:      next_state = x ? S3 : S4;
    S5:      next_state = x ? S0 : S4;
    default: next_state = S0;
endcase
```

The state table is:

```text
Current State   x = 0   x = 1   y
S0              S2      S1      0
S1              S5      S0      0
S2              S3      S1      0
S3              S3      S4      0
S4              S4      S3      1
S5              S4      S0      0
```

5. Output Logic
The output only depends on the current state, so this is a Moore machine. The output is high in S4 only:

```text
assign y = (state == S4);
```

6. What the FSM Detects
The FSM tracks two things at the same time: whether the number of 1s received so far is even or odd, and whether two consecutive 0s have been seen yet.

```text
Before 00 is seen:
S0 = even number of 1s, no zero in a row
S2 = even number of 1s, one 0 in a row
S1 = odd number of 1s,  no zero in a row
S5 = odd number of 1s,  one 0 in a row
After 00 is seen (the FSM stays in these two states until reset):
S3 = even number of 1s
S4 = odd number of 1s
```

Therefore y = 1 when two consecutive 0s have been seen and the total number of 1s received is odd. Once 00 has occurred, every new 1 toggles between S3 and S4, and every 0 keeps the state unchanged.
For example:

```text
x sequence:  0  0  1  0  1  1
state:       S2 S3 S4 S4 S3 S4
y:           0  0  1  1  0  1
```

Part 2 - conseq_sequence

The FSM has an input x and an output y. The output is asserted whenever x = 1 or x = 0 for three consecutive clock pulses. Overlapping sequences are allowed, so four or five 0s or 1s in a row also output 1.

```text
x = 0 1 1 1 0 0 0 0
y = 0 0 0 1 0 0 1 1
```
