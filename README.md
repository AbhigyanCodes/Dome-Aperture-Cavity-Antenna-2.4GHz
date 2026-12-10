<div align="center">

# Dome-Ended Cylindrical Cavity Antenna (2.4 GHz)

**Low-Cost Directional Antenna Design Using a Cylindrical Conducting Cavity with Dome-Ended Aperture for WSN and IoT Applications**

[![Frequency](https://img.shields.io/badge/Band-2.4_GHz_ISM-0A66C2?style=flat-square)](#specifications--solver-setup)
[![Solver](https://img.shields.io/badge/EM_Solver-CST_Studio_Suite_2024-1F6FEB?style=flat-square)](sim/README.md)
[![Target HPBW](https://img.shields.io/badge/Target_HPBW-30°_|_45°_|_60°-2EA043?style=flat-square)](#performance-benchmarks-24-ghz)
[![SLL Suppression](https://img.shields.io/badge/SLL_Suppression-4–6_dB-8957E5?style=flat-square)](#performance-benchmarks-24-ghz)
[![Prototype BOM](https://img.shields.io/badge/Prototype_BOM-<_$8_USD-D29922?style=flat-square)](#hardware-prototyping--experimental-validation)

[Overview](#overview--physical-mechanism) · [Visual Showcase](#visual-showcase) · [Specifications](#specifications--solver-setup) · [Benchmarks](#performance-benchmarks-24-ghz) · [Hardware & Testbed](#hardware-prototyping--experimental-validation) · [Repository Map](#repository-architecture) · [Citation](#authors--citation)

</div>

---

## Overview & Physical Mechanism

Omnidirectional antennas used on standard Wireless Sensor Network (WSN) and Internet of Things (IoT) nodes waste energy by radiating uniformly in all directions, elevating co-channel interference and reducing network lifetime. While conventional flat-ended cylindrical conducting cavities (such as the benchmark design by Gautam et al., *IEEE Sensors Letters*, 2022) focus energy into a directional beam at **2.4 GHz**, abrupt metallic edges at the open circular rim induce strong edge currents, secondary diffraction, azimuthal pattern ripples, and elevated sidelobe levels (SLL).

This research artifact introduces a **passive hemispherical conducting dome** (`R_d ≈ R = 60 mm`, height `h_d = 0.3R–0.6R = 18–36 mm`) at the open aperture of a `300 mm` aluminum cylindrical cavity—achieving substantial pattern conditioning without phased arrays, metasurfaces, or multilayer substrates:

* **Boundary Condition Smoothing:** Replaces the sharp metallic aperture rim with a continuous curved transition, lowering the tangential electric-field derivative at the edge.
* **Quasi-Tapered Aperture Illumination:** Redistributes surface currents over a broader rim area, approximating a smooth radial amplitude and phase taper across the radiating aperture.
* **Off-Axis EMI & Sidelobe Suppression:** Reduces diffraction-induced sidelobes by **4–6 dB** (down to **-15.0 dB** at 60° HPBW and **-17.1 dB / -17.8 dB** in `R1 = 61..76` parameter sweeps) while redirecting lateral leakage into the forward main lobe.
* **Impedance Decoupling:** Because the dome sits `295 mm` from the base microstrip patch feed, dome curvature tuning preserves **|S11| < -10 dB** matching at **2.4 GHz** with negligible resonant detuning.

### Key Highlights at a Glance

| Metric | Reference Flat Cavity | Proposed Dome Cavity | Net Improvement / Impact |
| :--- | :---: | :---: | :--- |
| **Peak Sidelobe Level (SLL)** | -11.0 dB | -15.0 dB (Opt.) / -17.8 dB (Sweep) | **4–6 dB** sidelobe suppression |
| **Main-Lobe Directivity** | 9.40 dBi | 9.80–10.21 dBi | **+0.4 to +0.9 dB** boresight gain |
| **Front-to-Back (F/B) Ratio** | 8.5 dB | 10.1–12.0 dB | **+3 to +4 dB** (~27 dB side/back rejection) |
| **Beamwidth Control (HPBW)** | 60° (Fixed) | 30°, 45°, 60° Tunable | Maintained within **±2°** of target |
| **Return Loss (`\|S11\|` at 2.4 GHz)** | < -10 dB | < -10 dB (down to -23.5 dB) | Minimal resonant frequency shift |
| **Prototype Hardware Cost** | — | **< $8 USD** per unit | ~40 m directional range with ESP-01 / NRF24L01 |

---

## Visual Showcase

### 1. 3D CAD Geometry & Optimization Impact

<table>
  <tr>
    <td align="center" width="50%">
      <img src="results/geometry/cad_cavity_front_view.png" alt="CST Front View" width="100%">
      <br>
      <b>Internal Patch Feed & Cavity Aperture</b><br>
      <sub>2.4 GHz microstrip patch mounted 295 mm inside the 60 mm-radius cylinder (<a href="results/geometry/cad_cavity_front_view.png">view full</a>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="results/geometry/cad_cavity_dome_side_view.png" alt="CST Side Dome View" width="100%">
      <br>
      <b>Dome-Ended Cylindrical Cavity</b><br>
      <sub>300 mm aluminum cylinder terminated by passive hemispherical dome (<a href="results/geometry/cad_cavity_dome_side_view.png">view full</a>)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="results/radiation_patterns/farfield_3d_before_optimization.png" alt="3D Pattern Before Optimization" width="100%">
      <br>
      <b>3D Far-Field: Before Optimization (2.4 GHz)</b><br>
      <sub>Pronounced azimuthal edge-diffraction ripples and rear lobe leakage (<a href="results/radiation_patterns/farfield_3d_before_optimization.png">view full</a>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="results/radiation_patterns/farfield_3d_after_optimization.png" alt="3D Pattern After Optimization" width="100%">
      <br>
      <b>3D Far-Field: After Dome Optimization (2.4 GHz)</b><br>
      <sub>Smooth, symmetric main beam with suppressed sidelobes and ~27 dB rear attenuation (<a href="results/radiation_patterns/farfield_3d_after_optimization.png">view full</a>)</sub>
    </td>
  </tr>
</table>

### 2. Multi-Beamwidth Far-Field Polar Cuts (`Φ = 0°` at 2.4 GHz)

<table>
  <tr>
    <td align="center" width="33.3%">
      <img src="results/radiation_patterns/farfield_30deg_phi0.png" alt="30 deg Farfield" width="100%">
      <br>
      <b>30° Target (h_d = 0.6R)</b><br>
      <sub>Dir: 10.20 dBi · HPBW: 31.2° · SLL: -10.9 dB</sub>
    </td>
    <td align="center" width="33.3%">
      <img src="results/radiation_patterns/farfield_45deg_phi0.png" alt="45 deg Farfield" width="100%">
      <br>
      <b>45° Target (h_d = 0.45R)</b><br>
      <sub>Dir: 10.21 dBi · HPBW: 43.4° · SLL: -10.2 dB</sub>
    </td>
    <td align="center" width="33.3%">
      <img src="results/radiation_patterns/farfield_60deg_phi0.png" alt="60 deg Farfield" width="100%">
      <br>
      <b>60° Target (h_d = 0.3R)</b><br>
      <sub>Dir: 9.61 dBi · HPBW: 61.1° · SLL: -15.9 dB</sub>
    </td>
  </tr>
</table>

---

## Specifications & Solver Setup

All models were simulated in **CST Studio Suite 2024** using the **Frequency-Domain Solver** (`2.2–2.6 GHz` sweep, open boundary conditions, discrete port excitation, **λ/25** mesh density at 2.4 GHz, and **4 adaptive mesh refinement passes**). Full specifications are stored in [`results/tables/design_specifications.csv`](results/tables/design_specifications.csv).

| Parameter | Reference Flat Cavity | Proposed Dome Cavity | Engineering Notes |
| :--- | :--- | :--- | :--- |
| **Operating Frequency** | 2.4 GHz | 2.4 GHz | 2.4 GHz ISM band |
| **Cavity Inner Radius (R)** | 60 mm | 60 mm | Conducting cylindrical enclosure radius |
| **Nominal Cavity Length (L)** | 300 mm | 300 mm | Co-varied during beamwidth tuning |
| **Wall Thickness (t)** | 1 mm | 1 mm | Metallic enclosure wall thickness |
| **Dome Radius (R_d)** | N/A | 60 mm | Matched to cavity radius (`R_d ≈ R`) |
| **Dome Height (h_d)** | 0 mm (Flat) | 18–36 mm (0.3R–0.6R) | Parameterized via `h_d = κ·R = R(1 − cos φ)`, `κ ∈ [0.3, 0.6]` |
| **Radiator Offset from Base** | 295 mm | 295 mm | Axial microstrip patch feed position |
| **Cavity & Dome Material** | Aluminum (PEC) | Aluminum (PEC) | Conducting enclosure and dome shell |
| **Radiator & Substrate** | Copper (35 μm) / FR-4 | Copper (35 μm) / FR-4 | FR-4 dielectric (`εᵣ = 4.3`, `tan δ = 0.02`) |

---

## Performance Benchmarks (2.4 GHz)

Consolidated simulation and experimental metrics from [`results/tables/performance_summary_2.4GHz.csv`](results/tables/performance_summary_2.4GHz.csv) (see [`results/README.md`](results/README.md) for individual plot readouts and `|S11|` curves):

| Configuration | Dome Height (h_d) | Target HPBW | Sim. HPBW | Directivity | Peak SLL | F/B Ratio | Meas. HPBW (5 m) | SLL Reduction vs. Ref |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Reference Flat Cavity** | 0 mm (Flat) | 60° | 60° | 9.40 dBi | -11.0 dB | 8.5 dB | 62° | Baseline |
| **Dome Cavity (60° Opt.)** | 0.3R (18 mm) | 60° | 59° | 9.80 dBi | -15.0 dB | 11.2 dB | 60° | **+4.0 dB** |
| **Dome Cavity (45° Opt.)** | 0.45R (27 mm) | 45° | 45° | 10.21 dBi | -10.2 dB | 10.1 dB | 46° | **+0.9 dB** |
| **Dome Cavity (30° Opt.)** | 0.6R (36 mm) | 30° | 31° | 10.20 dBi | -10.9 dB | 12.0 dB | 33° | **+4.1 dB** |
| **R1 Sweep (`Φ = 0°`)** | `R1 = 61..76` | 60° | 59.6° | 9.80 dBi | **-17.1 dB** | — | — | **+6.1 dB** |
| **R1 Sweep (`Φ = 90°`)** | `R1 = 61..76` | 60° | 61.2° | 9.75 dBi | **-17.8 dB** | — | — | **+6.8 dB** |

---

## Hardware Prototyping & Experimental Validation

To verify real-world feasibility for constrained IoT testbeds, prototypes were fabricated and evaluated at **2.4 GHz**:

* **Ultra-Low-Cost Bill of Materials (`< $8 USD` per prototype):**
  * **Cylindrical Cavity:** Folded aluminum sheet (`~$1–2` per unit).
  * **Hemispherical Dome:** Thin aluminum foil formed over a 3D-printed mold (`~$5–10` one-time tooling) and bonded seamlessly to the cavity rim using conductive epoxy (`~$2`).
  * **RF Transceiver Modules:** Off-the-shelf **ESP-01**, **ESP8266**, and **NRF24L01** modules (`~$1.5–3` each).
* **5 m Angular RSSI Measurement Campaign:**
  * **Setup:** Transmitter mounted on a stepper-driven turntable (**1° step resolution**) separated by **5 m** from an identical receiver logging RSSI in **2° increments** (3 sweeps averaged per angle).
  * **Environments & Uncertainties:** Evaluated in both an indoor corridor (multipath-present) and an open courtyard, within `±1 dB` RSSI quantization tolerance and `±0.5°` angular alignment error.
  * **Experimental Findings:** Measured 3 dB RSSI beamwidths (**60°**, **46°**, and **33°**) match simulated HPBWs within `1°–3°`, demonstrating steeper off-axis roll-off, fewer parasitic sidelobes, and **~40 m** directional link range at low transmit power.

---

## Repository Architecture

```text
Dome-Aperture-Cavity-Antenna-2.4GHz/
├── README.md                                  # Main project overview, visual showcase, and benchmarks
├── .gitignore                                 # Excludes CST solver caches (Result/, ModelCache/, Temp/)
├── docs/
│   └── Project_Report.pdf                     # Complete technical report & analytical derivations
├── sim/
│   ├── README.md                              # CST Studio Suite 2024 solver setup & simulation guide
│   ├── beamwidth_30deg/
│   │   └── dome_cavity_2.4GHz_30deg.cst       # CST model for 30° HPBW target (h_d = 0.6R = 36 mm)
│   ├── beamwidth_45deg/
│   │   └── dome_cavity_2.4GHz_45deg.cst       # CST model for 45° HPBW target (h_d = 0.45R = 27 mm)
│   ├── beamwidth_60deg/
│   │   └── dome_cavity_2.4GHz_60deg.cst       # CST model for 60° HPBW target (h_d = 0.3R = 18 mm)
│   └── parameter_sweeps/
│       └── sweep_notes_R1.md                  # Analytical taper notes & R1 = 61..76 sweep analysis
└── results/
    ├── README.md                              # Complete figure gallery, plot readouts & hardware summary
    ├── geometry/
    │   ├── cad_cavity_front_view.png          # CST front aperture & internal patch view
    │   └── cad_cavity_dome_side_view.png      # CST isometric side view with hemispherical dome
    ├── radiation_patterns/
    │   ├── farfield_3d_before_optimization.png# 3D directivity pattern prior to dome optimization
    │   ├── farfield_3d_after_optimization.png # 3D far-field pattern after dome optimization
    │   ├── farfield_30deg_phi0.png            # 2D polar cut (Φ = 0°) for 30° configuration
    │   ├── farfield_45deg_phi0.png            # 2D polar cut (Φ = 0°) for 45° configuration
    │   ├── farfield_60deg_phi0.png            # 2D polar cut (Φ = 0°) for 60° configuration
    │   ├── sweep_R1_farfield_phi0.png         # R1 = 61..76 parametric sweep polar cut (Φ = 0°)
    │   └── sweep_R1_farfield_phi90.png        # R1 = 61..76 parametric sweep polar cut (Φ = 90°)
    ├── s11_parameters/
    │   ├── s11_30deg.png                      # |S11| return loss vs. frequency (30° optimization)
    │   ├── s11_45deg.png                      # |S11| return loss vs. frequency (45° optimization)
    │   └── s11_60deg.png                      # |S11| return loss vs. frequency (60° optimization)
    └── tables/
        ├── design_specifications.csv          # Machine-readable geometry, material & solver table
        └── performance_summary_2.4GHz.csv     # Machine-readable simulated & measured metrics table
```

---

## Reproducibility & Practitioner Design Guidelines

1. **Running CST Simulations:** Open any `.cst` model in [`sim/`](sim/README.md) using **CST Studio Suite 2024** or newer, confirm the Frequency-Domain Solver span (`2.2–2.6 GHz`) and `2.4 GHz` far-field monitor are active, and execute the solver.
2. **Selecting Cavity & Dome Dimensions:** At `2.4 GHz`, use `R = 60 mm` for `50°–70°` sector coverage; select `h_d = 0.3R` (`18 mm`) to maximize SLL suppression at ~60° HPBW, or `h_d = 0.6R` (`36 mm`) for narrower ~30° beams and peak F/B isolation.
3. **Mechanical Assembly & Feed Tuning:** Ensure a smooth, gap-free conducting seam between the cylinder rim and foil dome to avoid parasitic slot scattering, and adjust radiator axial offset in `2–5 mm` steps for optimal return loss.

---

## Authors & Citation

**Authors:** Abhigyan Patnaik, Alankar Saxena, Anshu Kashyap, Juttuka Saaketh, Ketan Sahu, Neeraj Gautam  
**Supervisor:** Dr. Archana Sharma  
**Affiliation:** Department of Electronics and Communication Engineering (ECE), Dr. Shyama Prasad Mukherjee International Institute of Information Technology (IIIT), Naya Raipur, Chhattisgarh, India

### BibTeX Citation

```bibtex
@techreport{patnaik2025domecavity,
  title       = {Low-Cost Directional Antenna Design Using Cylindrical Conducting Cavity with Dome-Ended Aperture for WSN and IoT Applications},
  author      = {Patnaik, Abhigyan and Saxena, Alankar and Kashyap, Anshu and Saaketh, Juttuka and Sahu, Ketan and Gautam, Neeraj and Sharma, Archana},
  institution = {Dr. Shyama Prasad Mukherjee International Institute of Information Technology (IIIT), Naya Raipur},
  year        = {2025},
  month       = {November},
  url         = {[https://github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz](https://github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz)}
}
```

### Primary Baseline Reference

* P. R. Gautam, A. Verma, S. Kumar, D. Prasad, and A. Kumar, *"Design of Directional Antennas for Wireless Sensor Networks and the Internet of Things Experiments,"* **IEEE Sensors Letters**, vol. 6, no. 9, art. no. 6003404, pp. 1–4, Sept. 2022. DOI: [`10.1109/LSENS.2022.3202919`](https://doi.org/10.1109/LSENS.2022.3202919)
