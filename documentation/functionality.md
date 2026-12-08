# Functionality

External behaviour, operating procedure and verification status.

Related: [architecture.md](architecture.md), [code_walkthrough.md](code_walkthrough.md).

## 1. Pinout

| Pin | Signal | Behaviour |
|---|---|---|
| `ui_in[1:0]` | `speed` | Burst length 2^speed (1, 2, 4, 8) |
| `ui_in[3:2]` | — | unused |
| `ui_in[4]` | `load_data` | Serial data, sampled every clock while `load_en=1` |
| `ui_in[5]` | `load_en` | Shift mode; cancels any burst, blocks generation start and `step` |
| `ui_in[6]` | `run` | reserved |
| `ui_in[7]` | `step` | Async; rising edge arms a burst |
| `uo_out[7:0]` | TinyVGA | `{HSync, B0, G0, R0, VSync, B1, G1, R1}` (bit 7→0), registered |
| `uio[7:0]` | — | `uio_out=0`, `uio_oe=0` |
| `clk` | | 25.175 MHz |
| `rst_n` | | Sync, active low; clears grid and sequencer |

## 2. Loading

Hold `load_en=1` for 25 clocks, one bit per clock on `load_data`, then
deassert. Cell index = `row*5 + col` (row 0 top). Transmit order:

```
24, 23, 22, 21, 20, 15, 16, 17, 18, 19, 14, 13, 12,
11, 10, 5, 6, 7, 8, 9, 4, 3, 2, 1, 0
```

The display shows the chain shifting during load.

Raising `load_en` cancels a burst in progress and aborts a generation
part-way through, so a freshly loaded grid never advances until the next
`step`.

## 3. Stepping

- `step` rising edge (after 2-FF sync) sets `gens_left = 2**speed`.
- One generation is computed per frame, starting at `vblank_start`, until
  `gens_left = 0`. Burst of 8 ≈ 133 ms.
- Edge during an active burst reloads `gens_left` (does not add).
- Level-insensitive: holding `step` high has no further effect.
- Edges while `load_en=1` are ignored.
- `step` held high through reset does not count as an edge.

Example: load cells {7, 12, 17} (stream `0000000100001000010000000`),
`speed=0`, step → {11, 12, 13}; step → {7, 12, 17}.

## 4. Display

640×480 @ 60 Hz, negative syncs. Full-screen 5×5, 128×96 px per cell,
4 px separators on the top/left of each cell.

| Region | RRGGBB |
|---|---|
| Blanking | 00 00 00 |
| Separator | 01 01 01 |
| Live | 11 11 11 |
| Dead | 00 00 01 |

Grid updates only during vertical blanking; no partial generations are
displayed. During reset `uo_out = 8'b1000_1000`: both syncs idle high,
colour black.

## 5. Board setup

- TinyVGA Pmod on the output header.
- Project clock 25.175 MHz.
- Inputs from the RP2040 or DIP switches/button. `step` bounce only re-arms
  the burst.

## 6. Verification

cocotb 2.0.1 + Icarus Verilog, Python B3/S23 reference model.

| Suite | Scope | Result |
|---|---|---|
| `test/test.py` (24), `SIM_FAST_FRAME` | system | 24/24, ~30 s |
| `test/test.py` (24), full frame | system, `test` workflow | 24/24, ~38 min |
| Gate level (5 port-only tests) | GF180 netlist, `gds` workflow `gl_test` | 5/5 pass, 19 skipped |
| Gate-level waveform | cycle-by-cycle consistency check of the `gatelevel_test_results` dump | no mismatches over 3.2 M cycles |

Gate-level tests: `test_hsync_period`, `test_vsync_period`,
`test_sync_pulse_widths`, `test_ports_only_step`,
`test_sync_idle_during_reset`. The rest read internal signals that synthesis
renames or removes and are marked `skip=GL`.

The waveform check replays every rising clock edge against the RTL rules:
`hpos`/`vpos` wrap, phase FSM, `gens_left`, grid update (load shift and Life
rule), commit inside blanking, and the expected `uo_out` byte.

`test/test.py` coverage: reset; serial load (full and per cell); load blocks
step and generation; load cancels a running burst; single generation; burst
lengths for speed 1–3; edge triggering; step held through reset; reload
during burst; reset mid-burst; random patterns vs model; dead-border cases;
commit only in vblank; H/V periods and sync widths; syncs idle during reset;
black blanking; per-cell rendering; ports-only (GL-safe) test.

```sh
cd test
GUI_FAST_FRAME=1 make -B COMPILE_ARGS+=-DSIM_FAST_FRAME
make -B
```

