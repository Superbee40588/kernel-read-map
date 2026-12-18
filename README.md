# Kernel read map

A visual record of how much of the PS5 kernel has actually been read and
understood so far, milestone by milestone.

<div align="center">

<img src="./assets/kernel-map.svg" width="900" alt="Kernel read map - about 1% of the kernel read so far" />

</div>

## Milestones

| Milestone | Date | What it means |
|---|---|---|
| **1%** | 2026-12-18 | ~150-250 of ~26,000 kernel functions read in depth; ~2.3 MB of live kernel memory read on-console through the GPU stale-PTE reclaim primitive. |

Next update: **2%**.

## How the numbers are derived

- **Kernel image**: 62.4 MB loaded in memory for the 14.22 image used for
  static analysis (13.5 MB text, 13.6 MB rodata, 35.3 MB data+bss).
- **Functions read**: counted from the functions disassembled in depth across
  the project's sessions (AIO, kqueue, sockets, VM, pager, evf, ucontext,
  ksem, and others).
- **Live kernel pages**: 143 confirmed GPU stale-PTE reclaims x 16 KiB.
- Estimates are marked `[E]`, measurements `[M]` in the chart.

The chart is a hand-written SVG: black background, white/grey mono text, red
trim, matching the profile style.

