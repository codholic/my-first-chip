## How it works

An 8-bit counter. While input 0 (ui_in[0]) is 1, it adds 1 on every rising clock edge.
The count is shown on the 8 outputs (uo_out). Reset sets it to 0.

## How to test

Reset the chip, set input 0 to 1 and give clock pulses: the outputs count 0, 1, 2, ...
Set input 0 to 0 and the count stays.

## External hardware

None.
