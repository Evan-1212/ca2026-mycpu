## Parameter

UART_DIVIDER = 62 (prediction: `notes/t1-q1.md`, commit `a56bb87`)

## Commands

Run in `1-single-cycle/` at commit `bd7e582`:

```shell
make verilator UART_DIVIDER=62
make -C ../software strings CONSOLE_UART=1 BUILD=../build/uart
make sim UART_DIVIDER=62 ELF=../build/uart/sw/mycpu/rv32i/strings.elf SIM_ARGS=+retire-log=q1-div62.retire.log
```

The prediction was pushed before the simulation, and the run stamp contains `pred=T1.Q1@a56bb87893`.

## Results

| Quantity | SimCtrl console (README) | UART console, divider 62 |
|---|---|---|
| `cycles` | 33624 | 149808 |
| `instret` | 33624 | 149808 |
| `idle` lines in the retire log | - | 0 |
| retire records | - | 149808 |
| writes to `TXDATA` (`0x10000000`) | - | 232 |
| reads of `STATUS` (`0x10000008`) | - | 16432 |
| exit code | 0 | 0 |

The program printed the same 9 lines as `expected.txt`.

## Comparison with the prediction

| | Prediction | Measured |
|---|---|---|
| stall cycles | 0 | 0 (no `idle` line; `cycles` = `instret`) |
