## Parameter

UART_DIVIDER = 120, chosen by me (prediction: `notes/t1-q1-divider2.md`, commit `dbd8b08`)

## Commands

Run in `1-single-cycle/` at commit `dbd8b08`, with the same `strings.elf` as the first measurement:

```shell
make verilator UART_DIVIDER=120
make sim UART_DIVIDER=120 ELF=../build/uart/sw/mycpu/rv32i/strings.elf SIM_ARGS=+retire-log=q1-div120.retire.log
```

## Results

| Quantity | Divider 62 | Divider 120 |
|---|---|---|
| `cycles` | 149808 | 273939 |
| `instret` | 149808 | 273939 |
| `idle` lines in the retire log | 0 | 0 |
| writes to `TXDATA` | 232 | 232 |
| reads of `STATUS` | 16432 | 34165 |
| polling iterations (`STATUS` reads - `TXDATA` writes) | 16200 | 33933 |
| selected long intervals between TXDATA writes | 2508, 5409, 16729 | 2508, 5409, 16729 |
| first `STATUS` read with `tx_ready` = 0 | cycle 227, after 9 writes | cycle 227, after 9 writes |
| cycles after the last write | 113 | 113 |

The program printed the same 9 lines as `expected.txt` and exited with 0.

## Comparison with the prediction

| | Prediction | Measured | Difference |
|---|---|---|---|
| `cycles` | 273697 | 273939 | +242 (0.088%) |
| `instret` | 273697 | 273939 | +242 |
| stall cycles | 0 | 0 | 0 |

## Notes

Compared with the SimCtrl version, the UART version requires 12 extra instructions per character and 7 instructions for each polling iteration. Therefore, the total number of instructions is 33624 + 12 x 232 + 7 x 33933 = 273939 for divider 120 and 33624 + 12 x 232 + 7 x 16200 = 149808 for divider 62.

The three long intervals between writes to `TXDATA`, the first write cycle, and the number of cycles after the last write are the same for both dividers. These results support the assumptions in my prediction.

The difference between the estimated and measured results is 231 cycles for divider 62 and 242 cycles for divider 120. The errors are similar for these two dividers.
