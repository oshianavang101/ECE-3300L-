Lab 11 converts Morse-code button presses into characters. The Morse pattern is stored, converted through a lookup table into ASCII, placed into a FIFO, and then read/displayed one character at a time.
```text
Button input
     ↓
Morse decoder
     ↓
Shift register + symbol counter
     ↓
ROM lookup table
     ↓
ASCII character
     ↓
FIFO
     ↓
Read button/display
```

1. Morse decoder
```
morse_decoder_2 morse_decoder_instance
```
This measures how long the button is pressed and released.

It produces:
```
- dot: short button press
- dash: long button press
- lg: letter gap
- wg: word gap
```
The timer divides the button activity into Morse timing units.
2. Shift enable
```
assign shift_enable = dot | dash;
```
A shift should happen whenever either a dot or dash is detected.

The OR operation means:
dot OR dash = new Morse symbol received

3. Shift register
shift_register_5bit

This stores the Morse pattern as bits:
dot  = 0
dash = 1

For example:
.- = 01
-... = 1000

The shift register can store up to five Morse symbols.
4. Symbol counter
```
udl_counter #(.BITS(3))
```
This counts how many dots and dashes make up the current letter.

Examples:
```
.      → count 1
.-     → count 2
-...   → count 4
```
The ROM needs both the stored pattern and its length because shorter Morse patterns can otherwise look like longer patterns with leading zeros.
5. Letter and word reset
```
assign letter_reset = lg | wg;
```
The OR gate combines the letter-gap and word-gap signals.

When either occurs, the current shift-register pattern and counter are cleared so the next letter can begin.
lg OR wg → reset shift register and counter

6. Delayed word gap
always @(posedge clk or negedge reset_n)
    wg_delayed <= wg;

The delayed word-gap signal is needed to insert a space after the final letter of a word.

A word gap causes two outputs:
1. The final letter is written.
2. A space character is written afterward.
7. ROM address
assign normal_address = {symbol_count, symbol};

The ROM address combines:
symbol count + Morse pattern

For a word space, the special address is selected:
assign rom_address =
    wg_delayed ? 8'b1110_0000 : normal_address;

The address 1110_0000 corresponds to the space character in your lookup table.
8. Morse-to-ASCII ROM
synch_rom rom_instance

The ROM converts the Morse address into an ASCII value.

For example:
.-    → ASCII a
-...  → ASCII b
-.-.  → ASCII c

The spreadsheet was converted into:
morse2ascii_lut.mem

Your synch_rom.v reads that file using:
$readmemh("morse2ascii_lut.mem", rom);

9. FIFO
fifo_generator_0 fifo_instance

The FIFO stores decoded 8-bit ASCII characters in order.

The write signal is:
assign fifo_write =
    ~fifo_full & (lg | wg | wg_delayed);

Characters are written when a letter or word is complete.

The FIFO prevents characters from being lost if several letters are decoded before they are read.
10. Read button
The read button passes through the debouncer:
button read_button_instance

The positive edge creates a one-clock read pulse:
assign fifo_read = read_positive_edge & ~empty;

The FIFO only reads when:
- The button is pressed.
- The FIFO is not empty.
11. Seven-segment display
The FIFO output is connected to the display decoder:
ascii2sseg display_decoder (
    .ascii(fifo_data),
    .sseg(sseg)
);

If using ascii2sseg, it receives the complete 8-bit ASCII value.

If using hex2sseg, it only receives:
fifo_data[3:0]

and displays the lower hexadecimal digit, not the complete letter.
Overall operation
For a Morse letter:
1. Press and release b to create dots and dashes.
2. The decoder detects each symbol.
3. The shift register stores the pattern.
4. The counter records the number of symbols.
5. A letter gap indicates the letter is complete.
6. The shift-register pattern and count address the ROM.
7. The ROM outputs the ASCII character.
8. The ASCII character is written into the FIFO.
9. Press the read button.
10. The FIFO outputs the character to the display.

In short, Lab 11 combines timing detection, sequential storage, a lookup table, and a FIFO to create a complete Morse-to-ASCII system.
