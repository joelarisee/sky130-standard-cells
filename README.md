# Standard cells and 8-bit adder in SKY130

Seventeen standard cells and an 8-bit ripple carry adder, drawn by hand in the open SKY130 (130 nm) process with Cadence Virtuoso. Every layout has 0 DRC results in 279 checks and is LVS clean.

![8-bit adder layout](images/adder_layout.png)

## Cells

| Cell | Sizes |
| --- | --- |
| Inverter | X1, X2, X4, X8, X16 |
| NAND2 | X1, X2, X4 |
| NAND3 | X1, X2, X4 |
| NOR2 | X1, X2, X4 |
| NOR3 | X1, X4 |
| D flip-flop | One size |

## Delay

Average of rising and falling delay, simulated in Spectre. The full sweep from 1 to 20 fF is in [data/delay_vs_load.csv](data/delay_vs_load.csv).

| Cell | 1 fF | 20 fF |
| --- | --- | --- |
| INVX1 | 41.4 ps | 157.2 ps |
| INVX16 | 28.3 ps | 41.3 ps |
| NAND2X1 | 45.3 ps | 150.9 ps |
| NOR2X1 | 63.4 ps | 185.8 ps |
| NOR3X1 | 94.2 ps | 224.6 ps |

![Delay against load for every cell](images/delay_vs_load.png)

Larger cells are less sensitive to load. NOR gates are slowest because their PMOS devices are in series.

## 8-bit adder

Eight 28-transistor mirror adders form the carry chain, placed in two rows of four with shared supply rails. The one-bit adder matches the truth table for all eight input combinations.

![Adder simulation](images/adder_simulation.jpg)

One-bit adder, all eight input combinations:

![One-bit adder simulation](images/one_bit_adder_simulation.png)

## Limits

Delays are for input A only. Set and reset flip-flops were simulated but not laid out.
