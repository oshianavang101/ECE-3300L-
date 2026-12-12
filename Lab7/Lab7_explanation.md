Lab 7 - Finite State Machines (FSMs)

This lab describes and tests three finite state machines in Verilog. Each FSM has a clock, an asynchronous active-high reset, a one-bit input x, and a one-bit output y. There is no FPGA 
implementation for this lab.

The lab has the following modules:

```
Part   Module                     Type     Description
1      dual_sequence_detector.v   Mealy    Detects the sequences 010 and 1001
1      even_odd_conseq00.v        Moore    y = 1 after 00 has been seen and the number of 1s is odd
2      conseq_sequence.v          Moore    Detects 111 or 000 (overlapping allowed)
```

Each FSM has a testbench and a state diagram.

Part 1 - dual_sequence_detector

This FSM is a Mealy machine, so its output depends on both the current state and the input x. It detects two sequences at the same time, and overlapping sequences are allowed:

```text
0 1 0
1 0 0 1
```

1. Module Ports
   
```text
input clk
input reset
input x
output reg y
```

2. State Encoding

The FSM has six states, encoded with 3 bits:

```text
localparam IDLE = 3'd0,
           S0   = 3'd1,
           S01  = 3'd2,
           S1   = 3'd3,
           S10  = 3'd4,
           S100 = 3'd5;
```

Each state remembers the end of the input history:

```text
IDLE = nothing received yet (after reset)
S0   = last input was 0 (a run of zeros)
S01  = last two inputs were 01
S1   = last input was 1 (not part of a 01)
S10  = last two inputs were 10
S100 = last three inputs were 100
```

3. State Register

The current state is stored in a register that updates on every clock edge. The reset forces the FSM back to IDLE:

```text
always @(posedge clk or posedge reset) begin
    if (reset) state <= IDLE;
    else       state <= next_state;
end
```

4. Next-State and Output Logic

The output y defaults to 0 and next_state defaults to IDLE. The output is only set to 1 on the two transitions that complete a sequence:

```text
always @(*) begin
    next_state = IDLE;
    y = 1'b0;
    case (state)
        IDLE: next_state = x ? S1  : S0;
        S0:   next_state = x ? S01 : S0;
        S01:  begin
                  if (x) next_state = S1;
                  else begin y = 1'b1; next_state = S10; end
              end
        S1:   next_state = x ? S1  : S10;
        S10:  next_state = x ? S01 : S100;
        S100: begin
                  if (x) begin y = 1'b1; next_state = S01; end
                  else   next_state = S0;
              end
        default: next_state = IDLE;
    endcase
end
```

The state table is:

```text
Current State   x = 0 (next, y)   x = 1 (next, y)
IDLE            S0,   0           S1,   0
S0              S0,   0           S01,  0
S01             S10,  1           S1,   0
S1              S10,  0           S1,   0
S10             S100, 0           S01,  0
S100            S0,   0           S01,  1
```

5. What the FSM Detect:

y = 1 on the clock cycle where the last bit of a sequence is applied:

```text
S01  with x = 0  ->  sequence 010 completed
S100 with x = 1  ->  sequence 1001 completed
```

After each detection the FSM moves to a state that keeps the overlapping part of the sequence. For example, 010 ends in 10 (S10) and 1001 ends in 01 (S01).

For example:

```text
x:      0    1    0    1    0
state:  IDLE S0   S01  S10  S01
y:      0    0    1    0    1
x:      1    0    0    1
state:  IDLE S1   S10  S100
y:      0    0    0    1
```
Part 2 - even_odd_conseq00

This FSM is a Moore machine, so its output depends only on the current state.

1. State Encoding

The FSM has six states, encoded with 3 bits:

```text
localparam S0 = 3'd0,
           S1 = 3'd1,
           S2 = 3'd2,
           S3 = 3'd3,
           S4 = 3'd4,
           S5 = 3'd5;
```

2. State Register
   
The current state is stored in a register that updates on every clock edge. The reset forces the FSM back to S0:

```text
always @(posedge clk or posedge reset) begin
    if (reset) state <= S0;
    else       state <= next_state;
end
```

3. Next-State Logic
   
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

4. Output Logic
   
The output is high in S4 only:

```text
assign y = (state == S4);
```

5. What the FSM Detects
   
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

For example (state and y are the values after each clock edge):

```text
x:      0  0  1  0  1  1
state:  S2 S3 S4 S4 S3 S4
y:      0  0  1  1  0  1
```

Part 3 - conseq_sequence

This FSM is a Moore machine. The output is asserted whenever x = 1 or x = 0 for three consecutive clock pulses. In other words, it detects the sequences 111 or 000. Overlapping sequences are allowed, so four or five 0s or 1s in a row also output 1.

1. State Encoding
   
The FSM has seven states, encoded with 3 bits. Z states count consecutive zeros and O states count consecutive ones:

```text
localparam S0 = 3'd0,
           Z1 = 3'd1,
           Z2 = 3'd2,
           Z3 = 3'd3,
           O1 = 3'd4,
           O2 = 3'd5,
           O3 = 3'd6;
```

```text
S0 = start state (after reset, nothing received)
Z1 = one 0 in a row
Z2 = two 0s in a row
Z3 = three or more 0s in a row
O1 = one 1 in a row
O2 = two 1s in a row
O3 = three or more 1s in a row
```

2. State Register
   
The reset forces the FSM back to S0:

```text
always @(posedge clk or posedge reset) begin
    if (reset) state <= S0;
    else       state <= next_state;
end
```

3. Next-State Logic
   
A 0 moves along the Z states and a 1 moves along the O states. A different input than the previous one restarts the count at 1:

```text
case (state)
    S0:      next_state = x ? O1 : Z1;
    Z1:      next_state = x ? O1 : Z2;
    Z2:      next_state = x ? O1 : Z3;
    Z3:      next_state = x ? O1 : Z3;
    O1:      next_state = x ? O2 : Z1;
    O2:      next_state = x ? O3 : Z1;
    O3:      next_state = x ? O3 : Z1;
    default: next_state = S0;
endcase
```

The state table is:
```text
Current State   x = 0   x = 1   y
S0              Z1      O1      0
Z1              Z2      O1      0
Z2              Z3      O1      0
Z3              Z3      O1      1
O1              Z1      O2      0
O2              Z1      O3      0
O3              Z1      O3      1
```

4. Output Logic
   
The output is high in Z3 and O3. Z3 and O3 loop back to themselves, which allows overlapping sequences of any length:

```text
assign y = (state == Z3) || (state == O3);
```

For example (state and y are the values after each clock edge):

```text
x:      1  1  1  1  0  0  0  0
state:  O1 O2 O3 O3 Z1 Z2 Z3 Z3
y:      0  0  1  1  0  0  1  1
```

Because this is a Moore machine, y goes high on the clock edge that samples the third matching bit, and the output follows the state.
