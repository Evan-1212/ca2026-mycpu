## Parameter

RAM_BYTES = 1048576 (1 MiB) (prediction: `notes/t1-q2.md`, commit `e3de73e`)

## Commands

Run in `1-single-cycle/` at commit `2c849e6`, with the `quicksort.elf` of the normal build (linked by `software/runtime/link.ld` for 4 MiB):

```shell
make verilator RAM_BYTES=1048576
make sim RAM_BYTES=1048576 ELF=../build/sw/mycpu/rv32i/quicksort.elf SIM_ARGS=+retire-log=q2.log
```

The prediction was pushed before the simulation, and the run stamp contains `pred=T1.Q2@e3de73e895`.

## Results

- Harness exit code: 69 (64 + cause 5, bad address)
- Last line: `sim: halted: cause=5 (bad-address) pc=0x80000194 cycles=820 instret=819`

The last lines of the retire log:

```
pc=80000190 inst=fe010113 next=80000194 rd=2 val=803fffe0 mem=- csr=- trap=- halt=0 mip=-
pc=80000194 inst=00912a23 next=80000194 rd=0 val=00000000 mem=- csr=- trap=- halt=5 mip=-
idle 1
end cycles=820 instret=819 halt=5
```

The last instruction record is `sw s1,20(sp)`. In `_start`, `sp` is initialized to `0x80400000` (`__stack_top`). When the core enters `main`, `addi sp,sp,-32` changes `sp` to `0x803fffe0`. Therefore, the store attempts to write to address `0x803ffff4`.

Since the instruction causes the core to halt, the record contains `mem=-`, `rd=0`, and `next` = `pc`. The `idle 1` line indicates that one cycle has no retire record after the halt record.

## Comparison with the prediction

| | Prediction | Measured |
|---|---|---|
| outcome | fault (no hang) | halt with cause 5 (bad address), exit 69 |
| address | `0x803FFFF4` (`sw s1,20(sp)`) | `0x803ffff4` (`sw s1,20(sp)` at `0x80000194`) |

## The smallest change outside the RTL

The program assumes 4 MiB because of one line of the linker script. Linking `quicksort` with a
copy of `software/runtime/link.ld` that differs in that line only:

```diff
-    RAM (rwx) : ORIGIN = 0x80000000, LENGTH = 4M
+    RAM (rwx) : ORIGIN = 0x80000000, LENGTH = 1M
```

puts `__stack_top` at `0x80100000` and `__heap_end` at `0x800f0000`, matching the 1 MiB RAM configuration. The
tracked linker script stays unchanged; the copy is passed through `LDFLAGS`:

```shell
Q2="$HOME/ca2026-hw3/sync/logs/t1/q2"
mkdir -p "$Q2"
sed 's/LENGTH = 4M/LENGTH = 1M/' ../software/runtime/link.ld > "$Q2/link-1m.ld"

make -C ../software quicksort BUILD=../build/ram1m \
  LDFLAGS="-march=rv32i -mabi=ilp32 -nostdlib -static -T $Q2/link-1m.ld -Wl,--no-warn-rwx-segments"

make sim RAM_BYTES=1048576 ELF=../build/ram1m/sw/mycpu/rv32i/quicksort.elf
```

The program then runs on the 1 MiB RAM and exits with 0:

```
n=200 min=-8376441 max=8366059
sorted=1 checksum=0xbbb77bac
cycles=31237 instret=31237
```

The output, `cycles`, and `instret` are the same as those of the normal build on the default 4 MiB RAM. This shows that the program can run correctly on the smaller RAM without modifying the RTL.
