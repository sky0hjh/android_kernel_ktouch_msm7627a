# K-Touch W619 prebuilt kernel

`zImage` is the W619 Android 4.0 manufacturer kernel with the experimental
960 MHz CPU operating point added while retaining every original table row,
including 800 MHz.

| Item | SHA-256 |
| --- | --- |
| Original stock zImage | `210a373d966729cbccbe67aa7a37f5899c5a7f4d348bed82ab0a1073a25d1ac4` |
| `zImage` in this repository | `ed471fc6fc638d99d3bb9cff5d8075c85d979d266b54152e9b572a0c9fc750dc` |

The exact W619 3.0.21 kernel source is not present in this workspace. This
image is therefore a controlled data-table modification of the stock binary,
not a rebuild from the available MSM7627A reference sources. The first
running-frequency table keeps its original rows and gains one 960000 kHz row
using PLL0 direct drive with AHB 120 MHz, AXI 200 MHz and VDD index 7. The
unused sentinel slot is moved to the following CDMA fallback table entry.

960 MHz exceeds the native 800 MHz rating of the tested part. Keep the stock
image available for rollback when validating heat, battery life and stability.
