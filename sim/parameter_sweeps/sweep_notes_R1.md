# Parametric Sweep Study & Aperture Optimization Notes (`R1 = 61–76`)

**Repository:** [Dome-Aperture-Cavity-Antenna-2.4GHz](https://github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz) · **Navigation:** [Main README](../../README.md) | [Simulations Overview](../README.md) | [Project Report](../../docs/Project_Report.pdf) | [Results Index](../../results/README.md)

This document details the analytical formulation, parametric sweep setup, and far-field radiation findings from the CST Studio Suite 2024 optimization campaign for the **2.4 GHz Dome-Ended Cylindrical Conducting Cavity Antenna**.

---

## 1. Theoretical Motivation: Geometric Aperture Tapering

In a conventional flat-ended cylindrical cavity of radius `a = R`, abrupt truncation of the metallic wall at `ρ = a` creates a sharp boundary discontinuity. Classical aperture and diffraction theory establishes that this discontinuity generates strong edge currents and secondary radiation, producing azimuthal pattern ripples and high sidelobes.

### Key Analytical Relationships
> * **Uniform Circular Aperture First Null:** `θ_null ≈ 1.22 · (λ / 2a)`
> * **Aperture Directivity:** `D ≈ (4π · A_eff) / λ²` and `D (dBi) ≈ 10 · log₁₀((4π · η · π · a²) / λ²)`
> * **Heuristic Half-Power Beamwidth (HPBW):** `HPBW ≈ 50.8 · (λ / D_aperture)`
> * **Peak Sidelobe Level (SLL):** `SLL (dB) = 20 · log₁₀(P_sidelobe_peak / P_main_lobe_peak)`
> * **Front-to-Back (F/B) Ratio:** `F/B (dB) = 20 · log₁₀(|E(0°)| / |E(180°)|)`
> * **Radial Aperture Taper Model (Hankel Transform):** `E(θ) ∝ ∫₀ᵃ A(ρ) · J₀(k · ρ · sin θ) · ρ dρ`, where `J₀(·)` is the zeroth-order Bessel function and `A(ρ)` is the effective radial aperture field amplitude distribution.

### Role of the Hemispherical Dome
Parameterizing the dome with radius `R_d ≈ R` and axial height:
* `h_d = κ·R = R(1 − cos φ)`, where `κ ∈ [0.3, 0.6]`

smooths the electromagnetic boundary transition at the cavity exit. Rather than truncating abruptly at `ρ = a`, the effective radial field profile `A(ρ)` decays smoothly toward the rim—approximating a raised-cosine or Taylor taper without modifying the internal microstrip patch radiator or feed network.

---

## 2. Parametric Sweep Setup & Swept Variables

To evaluate beam-shaping control and sidelobe suppression across multiple angular regimes, parametric sweeps were executed in **CST Studio Suite 2024** (Frequency-Domain Solver, `2.2–2.6 GHz` sweep, open boundaries, discrete port feed, `λ/25` mesh density, and 4 adaptive refinement passes; see [`sim/README.md`](../README.md) for full solver settings):

1. **Primary Geometric Sweep (`R1 = 61` to `76`):**
   * Swept across **16 discrete parameter steps** (`R1 = 61, 62, 63, ..., 76`) at `f = 2.4 GHz`.
   * Evaluated simultaneously across both principal orthogonal radiation planes: **Φ = 0°** ([`sweep_R1_farfield_phi0.png`](../../results/radiation_patterns/sweep_R1_farfield_phi0.png)) and **Φ = 90°** ([`sweep_R1_farfield_phi90.png`](../../results/radiation_patterns/sweep_R1_farfield_phi90.png)).
2. **Co-Varied Beamwidth-Shaping Parameters (30°, 45°, and 60° Targets):**
   * **Dome Height (h_d):** Evaluated at `0.3R` (18 mm), `0.45R` (27 mm), and `0.6R` (36 mm) to vary edge curvature severity.
   * **Cavity Length (L):** Tuned around the nominal 300 mm cylinder length to control axial phase progression and waveguide-to-aperture transition.
   * **Radiator Axial Offset:** Adjusted relative to the cavity base around the nominal 295 mm feed position to maintain constructive boresight interference and input impedance matching.

---

## 3. Quantitative Sweep Findings (`R1 = 61–76` at 2.4 GHz)

### Principal-Plane Far-Field Sweep Metrics

All values below are also recorded in [`results/tables/performance_summary_2.4GHz.csv`](../../results/tables/performance_summary_2.4GHz.csv).

| Sweep Cut Plane | Swept Variable Range | Operating Frequency | Main Lobe Magnitude | Main Lobe Direction | Angular Width (3 dB HPBW) | Peak Sidelobe Level (SLL) | SLL Improvement vs. Flat Ref (-11.0 dB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Φ = 0° Cut** ([Plot](../../results/radiation_patterns/sweep_R1_farfield_phi0.png)) | `R1 = 61..76` | 2.4 GHz | 9.80 dBi | 4.0° | 59.6° | **-17.1 dB** | **+6.1 dB** |
| **Φ = 90° Cut** ([Plot](../../results/radiation_patterns/sweep_R1_farfield_phi90.png)) | `R1 = 61..76` | 2.4 GHz | 9.75 dBi | 0.0° | 61.2° | **-17.8 dB** | **+6.8 dB** |

### 3D Radiation Pattern Transformation (Before vs. After Optimization)
* **Before Optimization ([`farfield_3d_before_optimization.png`](../../results/radiation_patterns/farfield_3d_before_optimization.png)):** Exhibits pronounced concentric azimuthal ripples along the main beam skirt and substantial rear/lateral lobe leakage (peak directivity ≈ 9.63 dBi), characteristic of sharp-rim aperture diffraction.
* **After Optimization ([`farfield_3d_after_optimization.png`](../../results/radiation_patterns/farfield_3d_after_optimization.png)):** Concentric diffraction ripples are eliminated, yielding a clean, rotationally symmetric main beam with steep angular roll-off and suppressed back lobes (~27 dB back/side attenuation).

---

## 4. Key Engineering Trade-Offs & Design Guidelines

* **SLL Suppression vs. Beamwidth Compression:**
  * Moderate dome curvature (`h_d = 0.3R`) paired with `R1` aperture tuning achieves maximum sidelobe suppression (**-15.0 dB** in discrete table runs; down to **-17.1 dB** at `Φ = 0°` and **-17.8 dB** at `Φ = 90°` in parameter sweeps) while maintaining a ~60° sector HPBW.
  * Deeper dome curvature (`h_d = 0.6R`) narrows the beam to 30°–31° and maximizes the Front-to-Back ratio (**12.0 dB** vs. 8.5 dB baseline), mitigating the stronger edge diffraction inherent to narrower apertures.
* **Directivity Gain without Aperture Efficiency Penalty:**
  * Unlike electronic amplitude tapering in array antennas—which reduces effective aperture area and lowers peak gain—passive dome conditioning redirects energy removed from diffraction sidelobes back into the forward main lobe, increasing directivity by **0.4–0.9 dB** (9.80–10.21 dBi vs. 9.40 dBi baseline).
* **Impedance Decoupling (`|S11| < -10 dB`):**
  * Because the dome is positioned 295 mm away from the base radiator in the radiating aperture region rather than the reactive near-field of the patch feed, parametric variations in dome geometry introduce negligible resonant frequency shift and preserve `|S11| < -10 dB` at 2.4 GHz.
* **Practical Prototyping Guidelines:**
  1. Use `R = 60 mm` at 2.4 GHz as a baseline radius for 50°–70° sector beamwidths.
  2. Choose `h_d = 0.3R` (18 mm) when prioritizing maximum SLL suppression at ~60° HPBW, or `h_d = 0.6R` (36 mm) for narrower ~30° beams and maximum F/B isolation.
  3. Maintain a smooth, gap-free conducting seam at the cylinder-to-dome rim to prevent parasitic slot scattering.
  4. Fine-tune the patch radiator axial offset in **2–5 mm** increments relative to the cavity base for optimal return loss.

---

## 5. Associated Simulation & Plot Artifacts

* **Repository Home:** [github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz](https://github.com/AbhigyanCodes/Dome-Aperture-Cavity-Antenna-2.4GHz)
* **2D Sweep Far-Field Cuts:**
  * [`results/radiation_patterns/sweep_R1_farfield_phi0.png`](../../results/radiation_patterns/sweep_R1_farfield_phi0.png)
  * [`results/radiation_patterns/sweep_R1_farfield_phi90.png`](../../results/radiation_patterns/sweep_R1_farfield_phi90.png)
* **3D Optimization Comparison Plots:**
  * [`results/radiation_patterns/farfield_3d_before_optimization.png`](../../results/radiation_patterns/farfield_3d_before_optimization.png)
  * [`results/radiation_patterns/farfield_3d_after_optimization.png`](../../results/radiation_patterns/farfield_3d_after_optimization.png)
* **Optimized Beamwidth Models:**
  * [`sim/beamwidth_30deg/dome_cavity_2.4GHz_30deg.cst`](../beamwidth_30deg/dome_cavity_2.4GHz_30deg.cst)
  * [`sim/beamwidth_45deg/dome_cavity_2.4GHz_45deg.cst`](../beamwidth_45deg/dome_cavity_2.4GHz_45deg.cst)
  * [`sim/beamwidth_60deg/dome_cavity_2.4GHz_60deg.cst`](../beamwidth_60deg/dome_cavity_2.4GHz_60deg.cst)
* **Tabular Data & Report:**
  * [`results/tables/design_specifications.csv`](../../results/tables/design_specifications.csv)
  * [`results/tables/performance_summary_2.4GHz.csv`](../../results/tables/performance_summary_2.4GHz.csv)
  * [`docs/Project_Report.pdf`](../../docs/Project_Report.pdf)
