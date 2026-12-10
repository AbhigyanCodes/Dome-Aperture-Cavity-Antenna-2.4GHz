# Simulation Figures, Data Tables & Experimental Results (2.4 GHz)

**Repository:** [Dome-Aperture-Cavity-Antenna-2.4GHz](https://github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz) · **Navigation:** [Main README](../README.md) | [Project Report](../docs/Project_Report.pdf) | [CST Simulations](../sim/README.md) | [Parameter Sweep Notes](../sim/parameter_sweeps/sweep_notes_R1.md)

This directory archives all exported **CST Studio Suite 2024** CAD geometry views, 2D/3D far-field radiation patterns, parametric sweep overlays, return loss (`|S11|`) curves, and machine-readable benchmark tables for the **2.4 GHz Dome-Ended Cylindrical Conducting Cavity Antenna**, alongside a summary of the **5 m hardware RSSI validation campaign**.

---

## Directory Index

| Subdirectory / File | Category | Contents & Technical Scope |
| :--- | :--- | :--- |
| [`geometry/`](geometry/) | 3D CAD Geometry | 2 CST model views (`cad_cavity_front_view.png`, `cad_cavity_dome_side_view.png`) showing internal patch placement and the hemispherical dome aperture. |
| [`radiation_patterns/`](radiation_patterns/) | Far-Field Patterns | 7 plots covering 3D before/after optimization patterns, 2D polar cuts (`30°`, `45°`, `60°` targets), and `R1 = 61..76` sweep cuts (`Φ = 0°` and `Φ = 90°`). |
| [`s11_parameters/`](s11_parameters/) | Return Loss (`\|S11\|`) | 3 broadband frequency sweeps (`0–2.5 GHz`) verifying `\|S11\| < -10 dB` impedance matching across all dome heights. |
| [`tables/design_specifications.csv`](tables/design_specifications.csv) | Parameter Dataset | Complete geometric, dielectric, conductor, and CST solver parameter table comparing the reference flat cavity and proposed dome cavity. |
| [`tables/performance_summary_2.4GHz.csv`](tables/performance_summary_2.4GHz.csv) | Benchmark Dataset | Consolidated simulated and measured HPBW, directivity (dBi), peak SLL (dB), F/B ratio (dB), and SLL improvement metrics. |

---

## 1. CAD Geometry & Structural Visualizations (`results/geometry/`)

Both the baseline flat-aperture cylinder and the proposed dome-ended cavity share identical internal excitation geometry (`R = 60 mm`, `L = 300 mm`, wall thickness `t = 1 mm`, aluminum PEC enclosure, and a `35 μm` copper microstrip patch on FR-4 substrate with `εᵣ = 4.3`, `tan δ = 0.02` positioned `295 mm` from the closed base).

| Artifact | Preview | Technical Description |
| :--- | :---: | :--- |
| **[`cad_cavity_front_view.png`](geometry/cad_cavity_front_view.png)** | <img src="geometry/cad_cavity_front_view.png" alt="CST Front View" width="240"> | Aperture-facing view inside the `60 mm`-radius cylindrical cavity showing the `2.4 GHz` microstrip patch radiator and discrete port feed assembly mounted near the closed end (`295 mm` axial offset). |
| **[`cad_cavity_dome_side_view.png`](geometry/cad_cavity_dome_side_view.png)** | <img src="geometry/cad_cavity_dome_side_view.png" alt="CST Side Dome View" width="240"> | Side isometric view showing the `300 mm` conducting cylinder terminated by the passive hemispherical conducting dome (`R_d ≈ R = 60 mm`, axial height `h_d = 0.3R–0.6R = 18–36 mm`) that smooths rim boundary conditions. |

---

## 2. Far-Field Radiation Patterns & Sweep Cuts (`results/radiation_patterns/`)

### 2.1 3D Radiation Pattern Optimization (Before vs. After Dome Conditioning)

| Artifact | Preview | Electromagnetic Interpretation |
| :--- | :---: | :--- |
| **[`farfield_3d_before_optimization.png`](radiation_patterns/farfield_3d_before_optimization.png)** | <img src="radiation_patterns/farfield_3d_before_optimization.png" alt="3D Pattern Before Optimization" width="240"> | **Unoptimized Baseline (`2.4 GHz`):** Exhibits pronounced concentric azimuthal ripples along the main-beam skirt and strong rear/lateral radiation leakage (`peak ≈ 9.63 dBi`; displayed intermediate CST monitor readout: `Dir. = 8.462 dBi`, `Rad. Effic. = 0.2127 dB`), characteristic of sharp metallic rim diffraction. |
| **[`farfield_3d_after_optimization.png`](radiation_patterns/farfield_3d_after_optimization.png)** | <img src="radiation_patterns/farfield_3d_after_optimization.png" alt="3D Pattern After Optimization" width="240"> | **Optimized Dome Cavity (`2.4 GHz`):** Smooth hemispherical boundary conditioning eliminates concentric edge-diffraction ripples, yielding a clean, rotationally symmetric forward main lobe with steep angular roll-off and `~27 dB` back/side attenuation. |

### 2.2 2D Polar Cuts (`30°`, `45°`, `60°` Target HPBWs & `R1 = 61..76` Sweeps)

All polar directivity cuts below are evaluated at `f = 2.4 GHz` in CST Studio Suite 2024 (Frequency-Domain Solver, `λ/25` mesh, 4 adaptive passes):

| Plot File | Cut Plane & Case | CST Model / Sweep | Plot Readout (Peak / Dir. / HPBW / SLL) | Table II Benchmark & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **[`farfield_30deg_phi0.png`](radiation_patterns/farfield_30deg_phi0.png)** | `Φ = 0°` · `30°` Opt. (`h_d = 0.6R = 36 mm`) | [`dome_cavity_2.4GHz_30deg.cst`](../sim/beamwidth_30deg/dome_cavity_2.4GHz_30deg.cst) | `10.20 dBi` · Main lobe `0.0°` · HPBW `31.2°` · SLL `-10.9 dB` | **F/B:** `12.0 dB` (`+3.5 dB` vs. ref) · **SLL Gain:** `+4.1 dB` · **Measured HPBW:** `33°` |
| **[`farfield_45deg_phi0.png`](radiation_patterns/farfield_45deg_phi0.png)** | `Φ = 0°` · `45°` Opt. (`h_d = 0.45R = 27 mm`) | [`dome_cavity_2.4GHz_45deg.cst`](../sim/beamwidth_45deg/dome_cavity_2.4GHz_45deg.cst) | `10.21 dBi` · Main lobe `3.0°` · HPBW `43.4°` · SLL `-10.2 dB` | **F/B:** `10.1 dB` (`+1.6 dB` vs. ref) · **SLL Gain:** `+0.9 dB` · **Measured HPBW:** `46°` |
| **[`farfield_60deg_phi0.png`](radiation_patterns/farfield_60deg_phi0.png)** | `Φ = 0°` · `60°` Opt. (`h_d = 0.3R = 18 mm`) | [`dome_cavity_2.4GHz_60deg.cst`](../sim/beamwidth_60deg/dome_cavity_2.4GHz_60deg.cst) | `9.61 dBi` · Main lobe `2.0°` · HPBW `61.1°` · SLL `-15.9 dB` | **Table II Summary:** `9.80 dBi` · HPBW `59°` · SLL `-15.0 dB` (`+4.0 dB` gain) · **F/B:** `11.2 dB` · **Measured HPBW:** `60°` |
| **[`sweep_R1_farfield_phi0.png`](radiation_patterns/sweep_R1_farfield_phi0.png)** | `Φ = 0°` · Sweep (`R1 = 61..76`) | [`sweep_notes_R1.md`](../sim/parameter_sweeps/sweep_notes_R1.md) | `9.80 dBi` · Main lobe `4.0°` · HPBW `59.6°` · SLL **`-17.1 dB`** | **16-step sweep (`R1 = 61..76`):** Achieves **`+6.1 dB`** SLL reduction relative to the `-11.0 dB` flat cavity reference. |
| **[`sweep_R1_farfield_phi90.png`](radiation_patterns/sweep_R1_farfield_phi90.png)** | `Φ = 90°` · Sweep (`R1 = 61..76`) | [`sweep_notes_R1.md`](../sim/parameter_sweeps/sweep_notes_R1.md) | `9.75 dBi` · Main lobe `0.0°` · HPBW `61.2°` · SLL **`-17.8 dB`** | **Orthogonal plane sweep (`R1 = 61..76`):** Confirms azimuth-elevation symmetry and **`+6.8 dB`** SLL suppression. |

#### Visual Gallery: 2D Far-Field Radiation Patterns

| `30°` Optimization (`Φ = 0°`) | `45°` Optimization (`Φ = 0°`) | `60°` Optimization (`Φ = 0°`) |
| :---: | :---: | :---: |
| <img src="radiation_patterns/farfield_30deg_phi0.png" alt="30 deg Farfield" width="250"> | <img src="radiation_patterns/farfield_45deg_phi0.png" alt="45 deg Farfield" width="250"> | <img src="radiation_patterns/farfield_60deg_phi0.png" alt="60 deg Farfield" width="250"> |

| `R1 = 61..76` Parameter Sweep (`Φ = 0°`) | `R1 = 61..76` Parameter Sweep (`Φ = 90°`) |
| :---: | :---: |
| <img src="radiation_patterns/sweep_R1_farfield_phi0.png" alt="R1 Sweep Phi 0" width="280"> | <img src="radiation_patterns/sweep_R1_farfield_phi90.png" alt="R1 Sweep Phi 90" width="280"> |

---

## 3. Input Impedance & Return Loss Analysis (`results/s11_parameters/`)

Because the hemispherical dome is located at the open radiating aperture (`295 mm` axial distance from the base patch feed) rather than in the reactive near-field of the radiator, geometric dome tuning introduces minimal resonant frequency detuning and preserves `|S11| < -10 dB` matching around `2.4 GHz`:

| Plot File | Configuration | Frequency Span | Impedance Matching & Resonance Observations |
| :--- | :--- | :---: | :--- |
| **[`s11_30deg.png`](s11_parameters/s11_30deg.png)** | `30°` Opt. (`h_d = 0.6R`) | `0–2.5 GHz` | Maintains `\|S11\| < -10 dB` across the upper ISM band (`~2.15–2.42 GHz`), exhibiting a deep primary resonance of `~-27 dB` near `2.32 GHz` and `~-12 dB` at `2.4 GHz`. |
| **[`s11_45deg.png`](s11_parameters/s11_45deg.png)** | `45°` Opt. (`h_d = 0.45R`) | `0–2.5 GHz` | Displays a sharp high-Q resonant notch reaching `~-15 dB` near `2.36 GHz` with minimal shift from the baseline patch feed response. |
| **[`s11_60deg.png`](s11_parameters/s11_60deg.png)** | `60°` Opt. (`h_d = 0.3R`) | `0–2.5 GHz` | Achieves broadband matching (`\|S11\| < -10 dB` from `~2.20 GHz` through `2.45 GHz`), reaching a peak return loss depth of **`~-23.5 dB` at `2.4 GHz`**. |

#### Visual Gallery: Return Loss (`|S11|`) Curves

| `30°` Optimization (`\|S11\|`) | `45°` Optimization (`\|S11\|`) | `60°` Optimization (`\|S11\|`) |
| :---: | :---: | :---: |
| <img src="s11_parameters/s11_30deg.png" alt="30 deg S11" width="250"> | <img src="s11_parameters/s11_45deg.png" alt="45 deg S11" width="250"> | <img src="s11_parameters/s11_60deg.png" alt="60 deg S11" width="250"> |

---

## 4. Machine-Readable Data Tables (`results/tables/`)

Both CSV files are encoded in UTF-8 so GitHub renders them natively as searchable tables in the browser:

1. **[`tables/design_specifications.csv`](tables/design_specifications.csv):**
   * Lists 12 core physical, material, and solver parameters (`Operating Frequency`, `Cavity Radius R`, `Cavity Length L`, `Wall Thickness t`, `Dome Radius R_d`, `Dome Height h_d`, `Radiator Offset from Base`, `Cavity and Dome Material`, `Radiator Conductor`, `Substrate Material`, `CST Frequency Sweep`, and `CST Mesh and Refinement`) comparing the flat reference cavity against the proposed dome cavity.
2. **[`tables/performance_summary_2.4GHz.csv`](tables/performance_summary_2.4GHz.csv):**
   * Consolidates all 6 benchmark rows: `Reference_Flat_Cavity` (`9.40 dBi`, `-11.0 dB` SLL, `8.5 dB` F/B, `62°` measured HPBW), `Dome_Cavity_60deg` (`9.80 dBi`, `-15.0 dB` SLL, `11.2 dB` F/B, `60°` measured HPBW, `+4.0 dB` SLL improvement), `Dome_Cavity_45deg` (`10.21 dBi`, `-10.2 dB` SLL, `10.1 dB` F/B, `46°` measured HPBW, `+0.9 dB` SLL improvement), `Dome_Cavity_30deg` (`10.20 dBi`, `-10.9 dB` SLL, `12.0 dB` F/B, `33°` measured HPBW, `+4.1 dB` SLL improvement), and the two `R1 = 61..76` sweep cuts (`-17.1 dB` SLL at `Φ = 0°` and `-17.8 dB` SLL at `Φ = 90°`).

---

## 5. Experimental Hardware Validation Summary (`5 m` RSSI Campaign)

To validate full-wave simulations under realistic resource-constrained IoT lab conditions, physical prototypes were built and tested at `2.4 GHz`:

* **Ultra-Low-Cost Fabrication (`< $8` Total Prototype BOM):**
  * **Conducting Cavity:** Folded aluminum sheet (`~$1–2` per unit).
  * **Hemispherical Dome:** Thin aluminum foil formed over a 3D-printed mold (`~$5–10` one-time tooling) and bonded seamlessly to the cavity rim with conductive epoxy/adhesive (`~$2`).
  * **2.4 GHz Transceivers:** Off-the-shelf **ESP-01**, **ESP8266**, and **NRF24L01** modules (`~$1.5–3` per module).
* **Measurement Testbed & Uncertainty Budget:**
  * **Link Geometry & Environments:** `5 m` TX–RX separation evaluated in both an indoor corridor (multipath-present) and an open courtyard.
  * **Angular Sweep Protocol:** Transmitter mounted on a stepper-driven turntable with **`1°` step resolution**; receiver RSSI logged on a laptop in **`2°` increments**, with **3 sweeps averaged per angle** to suppress multipath fluctuations.
  * **Measurement Uncertainties:** `±1 dB` RSSI quantization tolerance and `±0.5°` angular orientation uncertainty.
* **Key Experimental Outcomes:**
  * Measured 3 dB RSSI beamwidths (**`60°`**, **`46°`**, and **`33°`**) agree within `1°–3°` of CST predictions (`59°`, `45°`, and `31°`), demonstrating steeper off-axis roll-off, cleaner azimuthal symmetry, `~27 dB` back/side rejection, and `~40 m` practical directional range at low transmit power.

---

## Related Repository Resources

* **Repository Home:** [github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz](https://github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz)
* **Full Technical Report:** [`docs/Project_Report.pdf`](../docs/Project_Report.pdf)
* **CST Simulation Models & Setup:** [`sim/README.md`](../sim/README.md)
* **Parametric Sweep Notes (`R1 = 61..76`):** [`sim/parameter_sweeps/sweep_notes_R1.md`](../sim/parameter_sweeps/sweep_notes_R1.md)
