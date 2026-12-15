# CMOS Ring Oscillator PVT Characterization (SKY130, ngspice)

Pre-layout SPICE characterization of an 11-stage CMOS ring oscillator across process, voltage and temperature (PVT) corners, using the open-source SkyWater SKY130 1.8 V transistor models and ngspice, automated with Python.

## Circuit

```
   +--> [INV1] -> [INV2] -> [INV3] -> ... -> [INV11] --+
   |                                                    |
   +----------------------------------------------------+      measured node: n1

   Each inverter:      VDD
                        |
                   PMOS (W = 1.0 um, L = 0.15 um)
                        |--- out
                   NMOS (W = 0.5 um, L = 0.15 um)
                        |
                       GND
```

- 11 stages (an odd count is required for oscillation), PMOS width 2x NMOS to balance rise and fall delay.
- Devices: `sky130_fd_pr__pfet_01v8` and `sky130_fd_pr__nfet_01v8` (open-source 130 nm PDK).
- Start-up: initial condition `v(n1) = 0`.
- Measured by ngspice `.meas`: oscillation period (rising edge 6 to rising edge 7 at VDD/2) and average supply current after 10 ns.

## Method

Python generates one netlist per condition and runs ngspice in batch mode:

| Parameter | Values |
|---|---|
| Process corner | tt, ss, ff, sf, fs |
| Supply (VDD) | 1.62 V, 1.80 V, 1.98 V (nominal -10% / +10%) |
| Temperature | -40 C, 25 C, 125 C |

5 x 3 x 3 = **45 simulations**, all completed. Derived metrics: frequency = 1/period, stage delay = period / (2 x 11), power = VDD x average current, energy per cycle = power x period (whole ring).

## Results

Nominal (tt, 1.80 V, 25 C): **2210 MHz**, **20.6 ps** stage delay, 219 uW.

| | Corner / VDD / Temp | Frequency | Stage delay |
|---|---|---|---|
| Slowest | ss / 1.62 V / -40 C | 1160 MHz | 39.2 ps |
| Fastest | ff / 1.98 V / -40 C | 3507 MHz | 13.0 ps |

The fastest-to-slowest spread across all 45 conditions is **3.02x**.

![Frequency heatmap](01_freq_heatmap.png)

Per-corner frequency and energy-per-cycle ranges (all VDD and temperatures):

| Corner | Frequency (MHz) | Energy per cycle (fJ) |
|---|---|---|
| ff | 2518.5 to 3507.3 | 75.7 to 125.9 |
| tt | 1839.8 to 2617.9 | 77.1 to 126.5 |
| fs | 1709.0 to 2767.6 | 73.2 to 120.6 |
| sf | 1512.7 to 2329.1 | 80.5 to 134.0 |
| ss | 1159.9 to 1819.6 | 78.4 to 128.1 |

![Speed versus energy](03_speed_vs_energy.png)

### Temperature behavior
Change in stage delay from -40 C to 125 C (ps; positive = slower when hot):

| Corner | 1.62 V | 1.80 V | 1.98 V |
|---|---|---|---|
| ff | 1.34 | 1.60 | 1.68 |
| fs | 3.41 | 3.51 | 3.37 |
| sf | -2.56 | 0.07 | 1.17 |
| ss | -0.85 | 1.67 | 2.62 |
| tt | 0.05 | 1.17 | 1.62 |

At 1.98 V every corner gets slower when hot, the usual behavior. At the lowest supply (1.62 V) the sf and ss corners get slightly **faster** when hot, and the tt corner is nearly flat. This is consistent with temperature inversion: at low overdrive, the threshold voltage decrease with temperature outweighs the mobility loss. As a result the slowest condition in this sweep is the **cold** one (ss / 1.62 V / -40 C), not the hot one, so a timing check that only looks at the hot corner would miss it.

![Delay versus temperature](02_delay_vs_temp.png)

## Limitations
- **Pre-layout only**: no extracted parasitic capacitance or resistance, so absolute frequencies are optimistic compared with silicon.
- **Open-source PDK**: SKY130 (130 nm) is not a foundry-proprietary process, and these results say nothing about any specific commercial process.
- One nominal device size, no device-mismatch (local variation) Monte Carlo, and a single measured period per run.
- Corner models only; no statistical process variation beyond the five corner files.

## Reproduce
1. Open `ring_osc_project.ipynb` in Google Colab (free) and run all cells. It installs ngspice, downloads the two transistor model folders from the SkyWater PDK repository, runs the 45 simulations (a few minutes), and saves plots and CSV files.
2. Outputs: `outputs/` contains three plots and three CSV files (`ro_pvt_results.csv` holds all 45 results).

## Tools
ngspice, SkyWater SKY130 PDK (open-source), Python (pandas, NumPy, Matplotlib), Google Colab.

## Next steps
- Add local-mismatch Monte Carlo and report frequency sigma/mean.
- Sweep transistor widths and stage count.
- Add extracted parasitics to compare pre-layout and post-layout frequency.
