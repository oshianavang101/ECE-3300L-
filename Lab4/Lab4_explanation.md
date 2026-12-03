Schematic of part 1:
<img width="814" height="530" alt="image" src="https://github.com/user-attachments/assets/c089a806-f02e-4a9b-959b-b1036a0fe37e" />

This lab focuses on using registers to build larger digital systems. It has two main parts:
1. Building a register file
2. Building an accumulator
The lab also introduces how pushbuttons must be synchronized and debounced before being used to control registers.
Pushbutton circuit
The provided button module receives:
```text
input clk,
input in,
output out
```

The button circuit uses a small shift register:
```text
reg [N-1:0] Q_reg, Q_next;
```

The input button signal is shifted through the register on every clock edge:
```text
always @(posedge clk)
    begin
        Q_reg <= Q_next;
    end
```

This gives the circuit time to stabilize the mechanical button signal.

The output:
```text
assign out = (&Q_reg[N - 1:1]) & ~Q_reg[0];
```

produces a short pulse after the button has been pressed and stabilized. This prevents one long button press from causing many write operations.

Part 1: Register file
A register file is a collection of registers.

Your register file uses:
```text
parameter N = 7;
parameter BITS = 4;
```

The value of N determines the number of registers:
2^7 = 128 registers

The value of BITS determines the size of each register:
Each register stores 4 bits

Therefore, your register file contains:
128 registers × 4 bits each

The register file has a write port and a read port.
Write port
The write port contains:
```text
address_w
data_w
we
```
- address_w chooses which register will be written.
- data_w contains the 4-bit value to store.
- we is the write-enable signal.

When we is active, the selected register loads data_w.
Read port
The read port contains:
```text
address_r
data_r
```
- address_r chooses which register to read.
- data_r outputs the value stored in that register.

Write decoder
Your register file uses a decoder:
```text
decoder_generic #(.N(N)) write_decoder (
    .w(address_w),
    .en(we),
    .y(write_enable)
);
```

Because N = 7, the decoder has:
7 input bits
2^7 = 128 output signals

Only one write_enable signal becomes active at a time.

For example:
address_w = 12

causes:
write_enable[12] = 1

This allows only register 12 to load the input data.
Register bank
The generate loop creates 128 individual registers:
```text
for (i = 0; i < NUM_REGS; i = i + 1)
```

Each iteration creates one:
simple_register_load

The register receives:
.load(write_enable[i])
.I(data_w)
.Q(register_data[i])

If the register’s write-enable signal is active, it stores data_w.
Read decoder and tri-state output
The read decoder selects which stored register drives data_r:
```text
decoder_generic #(.N(N)) read_decoder (
    .w(address_r),
    .en(1'b1),
    .y(read_enable)
);
```

Each register is connected to the read bus using:
```text
assign data_r = read_enable[i]
              ? register_data[i]
              : {BITS{1'bz}};
```

The selected register drives the bus. All other registers output high impedance, represented by:
{BITS{1'bz}}

This allows only one register to place its stored value on data_r.

Then we move on to the application file for part 1
This module connects the generic register file to the FPGA hardware.

The physical connections are:
SW3–SW0    → data_w
SW10–SW4   → address_sw
SW15       → address_select
button     → write_pulse
data_r     → hex2sseg
hex2sseg   → seven-segment display

data_w
This is the value being stored.

For example:
SW3:SW0 = 0101

means the value 5 will be written.
address_sw
This selects the register address.

Because it is 7 bits, it can select addresses from:
0 through 127

address_select
This is connected to SW15 and determines whether the address switches are being used for writing or reading.

Your code is:
```text
assign address_w =
       (address_select == 1'b0)
       ? address_sw
       : 7'b0000000;

assign address_r =
       (address_select == 1'b1)
       ? address_sw
       : 7'b0000000;
```

The result is:
SW15 = 0 → write mode
SW15 = 1 → read mode

Writing a value
To write 5 into register 12:
SW15 = 0
SW10:SW4 = 0001100
SW3:SW0 = 0101

Then press the button.

The button produces write_pulse, which connects to:
```text
.we(write_pulse)
```

The register file then stores:
register[12] = 5

Reading a value
To read register 12:
SW15 = 1
SW10:SW4 = 0001100

Then:
address_r = 12
data_r = register[12]

The value is sent to:
hex2sseg display_decoder

and displayed on the seven-segment display.

Part 2: Accumulator
Part 2 uses a register, an adder/subtractor, and feedback.

The accumulator stores the result of the previous operation and uses it in the next operation.

Its basic equation is:
Q_next = Q + X

or:
Q_next = Q - X

depending on the add/subtract control.

The register’s output Q is fed back into the adder/subtractor:
Q → adder/subtractor

The input X also enters the adder/subtractor:
X → adder/subtractor

The result of the operation connects to the register’s input D.

When the load button is pressed, the register stores the new result.

For example:
Initial Q = 0
X = 3
Press load → Q = 3
Press load → Q = 6
Press load → Q = 9

The register continuously holds the current accumulated value until another load pulse occurs.

The reset button clears the accumulator back to zero.
Overall purpose of the lab
This lab demonstrates how to build larger systems by combining smaller modules:
registers
    ↓
register file
    ↓
accumulator
    ↓
larger processor-style systems

In Part 1, you created memory-like hardware that can store and retrieve values by address.

In Part 2, you use a register to remember an arithmetic result and feed that result back into the next operation.

The main concepts practiced were:
- Parameterized modules
- Register banks
- Binary decoders
- Write-enable signals
- Read buses
- Tri-state logic
- Pushbutton synchronization
- Register feedback
- Hierarchical Verilog design
- Connecting Verilog modules to FPGA switches, buttons, and displays
