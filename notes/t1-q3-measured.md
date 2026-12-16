## Parameter

LOOPS = 300, 1100 (prediction: `notes/t1-q3.md`, commit `bd7e582`)

## Commands

Run in `1-single-cycle/` at commit `8e871d8`, on the model with the default parameters:

```shell
make verilator
make -C ../software dhrystone LOOPS=300 BUILD=../build/loops300
make -C ../software dhrystone LOOPS=1100 BUILD=../build/loops1100
make sim ELF=../build/loops300/sw/mycpu/rv32i/dhrystone.elf SIM_ARGS=+retire-log=q3-loops300.log
make sim ELF=../build/loops1100/sw/mycpu/rv32i/dhrystone.elf
```

## Results

| Quantity | LOOPS = 300 | LOOPS = 1100 |
|---|---|---|
| `perf: cycles` | 146783 | 537983 |
| `perf: instret` | 146782 | 537982 |
| `perf: cycles/loop` | 489 | 489 |
| `perf: DMIPS/MHz*1000` | 1163 | 1163 |
| whole run `cycles` = `instret` | 178715 | 570523 |
| `check` | PASS | PASS |

## Cycles per loop and outside the loop

From the two measurements alone, with C(L) = aL + b:

- a = (537983 - 146783) / (1100 - 300) = 391200 / 800 = 489 cycles per loop
- b = 146783 - 300 x 489 = 83 cycles outside the loop

The same model gives 500 x 489 + 83 = 244583 for the default `LOOPS` of 500, the `cycles` of
Dhrystone in the README's benchmark table.

Since `perf: cycles/loop` is calculated using integer division, the decimal part is discarded. For `LOOPS` = 300, 146783 / 300 is approximately 489.28. For `LOOPS` = 1100, 537983 / 1100 is approximately 489.08. Therefore, both builds print 489, which is equal to the actual number of cycles per loop.

## Why `perf: cycles` and `perf: instret` differ by 1

The retire log of the `LOOPS` = 300 build has no `idle` line, so every cycle retires one
instruction and the number of a record is its cycle. The reads of SimCtrl `CYCLE_LO` and
`INSTRET_LO` that bound the measured region are:

| | `CYCLE_LO` read | `INSTRET_LO` read | difference in record numbers |
|---|---|---|---|
| start | record 11052 | record 11092 | 40 |
| end | record 157835 | record 157874 | 39 |
| difference | 146783 = `perf: cycles` | 146782 = `perf: instret` | |

Since `CYCLE` is read before `INSTRET` at both the start and the end of the measurement, the two measurement windows are different. The difference between the two reads is 40 instructions at the start and 39 instructions at the end. Therefore, the instruction measurement window is one instruction shorter than the cycle measurement window. This explains why `perf: cycles` is 1 more than `perf: instret` for both builds.

## Comparison with the prediction

| | Prediction | Measured |
|---|---|---|
| growth with `LOOPS` | linear, about 489 cycles per loop | linear, a = 489, b = 83 |
| `perf: cycles/loop` | equal to or greater than the cycles per loop | 489 for both builds, equal to a |
| `perf: cycles` - `perf: instret` | 1 for both builds | 1 for both builds |
