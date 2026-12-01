# FPGA-Based Image Capturing & Processing System

## Overview

A hardware-accelerated image noise removal system on an Altera Cyclone IV FPGA (Terasic DE2-115). A Python script sends a grayscale image to the FPGA over UART, the FPGA filters it in hardware, and the result is sent back and reassembled.

Two filters are implemented in SystemVerilog:

- **Averaging filter** – parallel addition tree over a 7×7 window
- **Median filter** – bitonic sorting network over a 7×7 window

Both were verified in ModelSim with self-checking testbenches, then tested on real hardware.

## How It Works

```
Python host ⇄ CH340 (USB–UART) ⇄ FPGA:
UART RX → AXIS → Skid Buffer → Filter (Avg / Median) → AXIS → UART TX
```

![Block diagram](docs/images/block.png)

| Module | Purpose |
|---|---|
| UART → AXIS | Receives serial bytes and turns them into AXI Stream data |
| Skid Buffer | Handles backpressure so no data is lost |
| Averaging / Median Filter | Processes a 7×7 block and outputs a 5×5 result |
| AXIS → UART | Sends the filtered bytes back over serial |
| `fpga_module` | Top-level wrapper connecting everything |

### The filters

- **Averaging (addition tree):** sums 49 pixels in ~6 parallel adder stages instead of 48 sequential additions.
- **Median (bitonic sort):** a fixed sorting network sorts all 49 pixels in parallel; the median is the 25th value.
- **Why median is better for salt-and-pepper noise:** the median ignores extreme outliers, so noise is removed and edges stay sharp. Averaging blurs edges and leaves residual noise.

## Hardware Setup

| Signal | FPGA Pin | Connects To |
|---|---|---|
| `rx` (FPGA input) | GPIO[18] (AE22) | CH340 TX |
| `tx` (FPGA output) | GPIO[19] (AF21) | CH340 RX |

Also connect 3.3 V and GND between the CH340 module and the DE2-115 GPIO header. No level shifter is needed (both sides are 3.3 V).

**UART settings:** 115,200 baud, 8 data bits, 1 stop bit, no parity.

## Host Script (`scripts/script.py`)

1. Load the image as grayscale (OpenCV).
2. Pad it so width and height are multiples of 5, then add a 1-pixel border.
3. Split it into overlapping 7×7 blocks.
4. For each block: send 49 bytes → receive 49 bytes.
5. Keep the central 5×5 of each result and stitch them together.
6. Remove the padding and save the output image.

**Requirements:** Python 3.12, OpenCV 4.8.0, NumPy 1.21.0, PySerial 3.5

## Results

Test image: 430×320 grayscale with salt-and-pepper noise.

| | Averaging Filter | Median Filter |
|---|---|---|
| Noise removal | Partial | Complete |
| Edge preservation | Blurred | Sharp |
| Type | Linear | Non-linear |

![Median output](docs/images/result_median_output.png)

## Performance

- Image: 430×320 = 5,504 blocks of 5×5 output pixels
- Measured time: **~44 s** (theoretical ~37 s counting only 8 data bits per byte)
- **The bottleneck is UART, not the FPGA.** The filter itself runs in nanoseconds. A faster link such as Gigabit Ethernet would bring this down to milliseconds.

## Tools

- **Board:** Terasic DE2-115 (Cyclone IV EP4CE115F29C7N, 50 MHz oscillator)
- **HDL:** SystemVerilog (RTL and testbenches), Verilog (top-level wrapper)
- **EDA:** Intel Quartus Prime Lite 20.1.1, ModelSim
- **Other hardware:** CH340 USB-to-UART converter, 2 jumper wires

## Repository Structure

```
├── rtl/
│   ├── averaging_filter_system/   # Averaging filter + UART/AXIS/skid buffer modules
│   └── median_filter_system/      # Median filter + UART/AXIS/skid buffer modules
├── tb/                            # ModelSim testbenches for both systems
├── scripts/script.py              # Host script (send / receive / reconstruct)
├── docs/images/                   # Figures
└── README.md
```