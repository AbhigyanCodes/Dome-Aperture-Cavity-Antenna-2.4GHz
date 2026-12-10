# Full-Wave 3D Electromagnetic Simulations (CST Studio Suite 2024)

**Repository:** [Dome-Aperture-Cavity-Antenna-2.4GHz](https://github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz) · **Navigation:** [Main README](../README.md) | [Project Report](../docs/Project_Report.pdf) | [Simulation Results](../results/README.md)

This directory contains the full-wave 3D electromagnetic simulation models and parametric optimization documentation for the **2.4 GHz Dome-Ended Cylindrical Conducting Cavity Antenna**, developed for low-cost, energy-efficient Wireless Sensor Network (WSN) and Internet of Things (IoT) deployments.

---

## Electromagnetic Problem & Aperture Conditioning Mechanism

Conventional cylindrical conducting cavity antennas (such as the benchmark design by Gautam et al., *IEEE Sensors Letters*, 2022) focus energy into a directional beam at 2.4 GHz, but abrupt metallic edges at the open circular rim induce strong edge currents, secondary diffraction, azimuthal pattern ripples, and elevated sidelobe levels (SLL).

To overcome this without phased arrays, multilayer substrates, or complex feed networks, this design introduces a **passive hemispherical conducting dome** (`R_d ≈ R`, height `h_d = 0.3R–0.6R`) at the open aperture of the cylindrical cavity:
* **Boundary Condition Smoothing:** Replaces the sharp metallic rim discontinuity with a continuous curved transition, reducing the tangential electric-field derivative at the edge.
* **Quasi-Tapered Aperture Illumination:** Redistributes surface currents over a broader rim area, approximating a smooth radial amplitude and phase taper across the radiating aperture.
* **Off-Axis Interference (EMI) Suppression:** Suppresses diffraction-induced sidelobes by **4–6 dB** and redirects lateral/rear leakage toward boresight, improving both Front-to-Back (F/B) ratio and main-lobe directivity while leaving input impedance matching (`|S11|`) virtually unaffected.

---

## Directory Contents & Interlinked Artifacts

| Simulation File / Guide | Target Regime | Associated Plots |
| :--- | :--- | :--- |
| [`beamwidth_30deg/dome_cavity_2.4GHz_30deg.cst`](beamwidth_30deg/dome_cavity_2.4GHz_30deg.cst) | **30° HPBW** (`h_d = 0.6R = 36 mm`) | [Far-Field Cut (Φ = 0°)](../results/radiation_patterns/farfield_30deg_phi0.png) · [Return Loss S11](../results/s11_parameters/s11_30deg.png) |
| [`beamwidth_45deg/dome_cavity_2.4GHz_45deg.cst`](beamwidth_45deg/dome_cavity_2.4GHz_45deg.cst) | **45° HPBW** (`h_d = 0.45R = 27 mm`) | [Far-Field Cut (Φ = 0°)](../results/radiation_patterns/farfield_45deg_phi0.png) · [Return Loss S11](../results/s11_parameters/s11_45deg.png) |
| [`beamwidth_60deg/dome_cavity_2.4GHz_60deg.cst`](beamwidth_60deg/dome_cavity_2.4GHz_60deg.cst) | **60° HPBW** (`h_d = 0.3R = 18 mm`) | [Far-Field Cut (Φ = 0°)](../results/radiation_patterns/farfield_60deg_phi0.png) · [Return Loss S11](../results/s11_parameters/s11_60deg.png) |
| [`parameter_sweeps/sweep_notes_R1.md`](parameter_sweeps/sweep_notes_R1.md) | **Parametric Sweep (`R1 = 61..76`)** | [Sweep Φ = 0°](../results/radiation_patterns/sweep_R1_farfield_phi0.png) · [Sweep Φ = 90°](../results/radiation_patterns/sweep_R1_farfield_phi90.png) |

---

## Antenna Geometry & Material Specifications

All three beamwidth configurations share the same base cylindrical cavity ([Front CAD View](../results/geometry/cad_cavity_front_view.png), [Side Dome CAD View](../results/geometry/cad_cavity_dome_side_view.png)) and microstrip patch feed architecture for consistent benchmarking against the flat-aperture reference cavity. Full tabular data is available in [`results/tables/design_specifications.csv`](../results/tables/design_specifications.csv).

| Parameter | Reference Flat Cavity | Proposed Dome Cavity | Notes |
| :--- | :--- | :--- | :--- |
| **Operating Frequency** | 2.4 GHz | 2.4 GHz | 2.4 GHz ISM band |
| **Cavity Inner Radius (R)** | 60 mm | 60 mm | Conducting cylindrical enclosure radius |
| **Nominal Cavity Length (L)** | 300 mm | 300 mm | Co-varied during beamwidth tuning |
| **Wall Thickness (t)** | 1 mm | 1 mm | Metallic enclosure thickness |
| **Dome Radius (R_d)** | N/A | 60 mm | Matched to cavity radius (`R_d ≈ R`) |
| **Dome Height (h_d)** | 0 mm (Flat) | 18–36 mm (0.3R–0.6R) | Parameterized via `h_d = κ·R = R(1 − cos φ)`, `κ ∈ [0.3, 0.6]` |
| **Radiator Offset from Base** | 295 mm | 295 mm | Axial patch feed location inside cavity |
| **Cavity & Dome Material** | Aluminum (PEC) | Aluminum (PEC) | Modeled as Perfect Electric Conductor |
| **Radiator Conductor** | Copper (35 μm) | Copper (35 μm) | Microstrip patch radiator trace |
| **Dielectric Substrate** | FR-4 (εᵣ = 4.3, tan δ = 0.02) | FR-4 (εᵣ = 4.3, tan δ = 0.02) | Patch antenna dielectric substrate |

---

## CST Studio Suite 2024 Solver & Meshing Setup

All electromagnetic simulations were executed in **CST Studio Suite 2024** under identical boundary, port, and convergence settings:
* **Solver:** Frequency-Domain Solver
* **Simulated Frequency Band:** 2.2–2.6 GHz (far-field monitors evaluated at `f = 2.4 GHz`; broadband `|S11|` evaluated across 0–2.5 GHz)
* **Excitation:** Discrete port feed exciting the 2.4 GHz microstrip patch radiator
* **Boundary Conditions:** Open (add space) boundary conditions on all bounding faces to simulate free-space radiation
* **Mesh & Convergence:** Spatial mesh discretization of **λ/25** at 2.4 GHz with **4 adaptive mesh refinement passes** to accurately resolve current crowding and field gradients along the hemispherical dome curvature

---

## Simulation Performance Summary (2.4 GHz)

### Optimized Beamwidth Configurations vs. Flat-Cavity Baseline

Complete tabular metrics are stored in [`results/tables/performance_summary_2.4GHz.csv`](../results/tables/performance_summary_2.4GHz.csv).

| Configuration | Dome Height (h_d) | Target HPBW | Simulated HPBW | Peak Directivity | Peak SLL | F/B Ratio | Measured HPBW (5 m RSSI) | SLL Improvement vs. Ref |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Reference Flat Cavity** | 0 mm (Flat) | 60° | 60° | 9.40 dBi | -11.0 dB | 8.5 dB | 62° | Baseline |
| **Dome Cavity (60° Opt.)** | 0.3R (18 mm) | 60° | 59° | 9.80 dBi | -15.0 dB | 11.2 dB | 60° | **+4.0 dB** |
| **Dome Cavity (45° Opt.)** | 0.45R (27 mm) | 45° | 45° | 10.21 dBi | -10.2 dB | 10.1 dB | 46° | **+0.9 dB** |
| **Dome Cavity (30° Opt.)** | 0.6R (36 mm) | 30° | 31° | 10.20 dBi | -10.9 dB | 12.0 dB | 33° | **+4.1 dB** |

### Key Electromagnetic Observations
1. **Sidelobe Suppression:** Adding the hemispherical dome reduces peak sidelobe levels by **4–6 dB** in optimal regimes (reaching **-15.0 dB** at `h_d = 0.3R` and down to **-17.1 dB / -17.8 dB** during [`R1` parameter sweeps](parameter_sweeps/sweep_notes_R1.md)).
2. **Directivity & F/B Enhancement:** Energy redirected from suppressed diffraction sidelobes increases main-lobe directivity by **0.4–0.9 dB** (up to **10.21 dBi**) and boosts Front-to-Back ratio by **3–4 dB** (up to **12.0 dB**), yielding ~27 dB back/side attenuation and extending low-power directional range to ~40 m.
3. **Beamwidth & Impedance Stability:** Simulated HPBWs remain within **±2°** of target values (31°, 45°, 59°), and return loss remains well matched (**`|S11| < -10 dB`** at 2.4 GHz) across all configurations ([30° S11](../results/s11_parameters/s11_30deg.png), [45° S11](../results/s11_parameters/s11_45deg.png), [60° S11](../results/s11_parameters/s11_60deg.png)).
4. **Experimental Alignment:** Indoor corridor and courtyard RSSI sweeps at 5 m separation (1°-resolution stepper turntable, 2° logging steps, 3 sweeps averaged) using ESP-01, ESP8266, and NRF24L01 modules closely track simulated beamwidths (60°, 46°, and 33°).

---

## Reproducibility & Usage Notes

1. **Opening Models:** Open [`dome_cavity_2.4GHz_30deg.cst`](beamwidth_30deg/dome_cavity_2.4GHz_30deg.cst), [`dome_cavity_2.4GHz_45deg.cst`](beamwidth_45deg/dome_cavity_2.4GHz_45deg.cst), or [`dome_cavity_2.4GHz_60deg.cst`](beamwidth_60deg/dome_cavity_2.4GHz_60deg.cst) in **CST Studio Suite 2024** or later.
2. **Running the Solver:** Verify the Frequency-Domain Solver range is set to `2.2–2.6 GHz` with the far-field monitor active at `2.4 GHz`, then run the simulation to regenerate S-parameters, 2D polar cuts (`Φ = 0°` and `Φ = 90°`), and 3D radiation patterns.
3. **Repository Hygiene:** Solver caches (`Result/`, `ModelCache/`, `Temp/`, `*.bak`, `*.lock`) are excluded via [`.gitignore`](../.gitignore) to keep the repository lightweight.

---

## Related Repository Resources

* **Repository Home:** [github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz](https://github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz)
* **Full Technical Report:** [`docs/Project_Report.pdf`](../docs/Project_Report.pdf)
* **3D Optimization Comparison:** [Before Optimization](../results/radiation_patterns/farfield_3d_before_optimization.png) vs. [After Optimization](../results/radiation_patterns/farfield_3d_after_optimization.png)
* **Results Index:** [`results/README.md`](../results/README.md)
