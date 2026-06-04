Here is the completely flat text version of the `README.md` file, stripped of all sub-directory logic and visual image syntax. It focuses entirely on the text, tables, and math formatting for immediate deployment into your GitHub repository:

---

# Microwave Link Feasibility Analysis at 7 GHz over a 56 km Path

**Author:** Abdullah Wahdain

**Study Area:** Jeddah, Makkah Province, Saudi Arabia

**Data Source:** SRTM GL1 DEM (n21_e039_1arc_v3)

---

## Abstract

This repository contains a comprehensive microwave link planning study conducted for a 56.34 km path in the heavy rain region of Jeddah, Saudi Arabia (where a rain rate of 40 mm/h is exceeded 0.01% of the year).

While higher frequencies like 18 GHz suffer from prohibitive, catastrophic rain fade, this project demonstrates the feasibility of a 7 GHz link. Utilizing an ITU-R P.530-17 compliant engineering tool corrected for earth curvature, atmospheric refraction, and localized rain attenuation, the study proves that a 100 m tower configuration paired with 1.2 m parabolic dishes successfully clears the 1st Fresnel zone. This optimal layout secures a positive fade margin of +6.9 dB, fully satisfying the rigorous 99.999% network availability target.

The detrimental impact of substandard tower clearance (30 m / 35 m) is comprehensively illustrated through comparative terrain profiles and geographical clearance maps.

---

## Methodology & Technical Parameters

### 1. System Specifications

* **Carrier Frequency:** 7 GHz (Final Optimized Selection)
* **Path Distance:** 56.34 km
* **Transmit Power:** 30 dBm
* **Antenna Dish Diameter:** 1.2 m
* **Antenna Aperture Efficiency:** 0.55
* **Calculated Antenna Gain:** 36.3 dBi each
* **Signal Polarization:** Horizontal
* **Rain Rate (0.01% of year):** 40 mm/h
* **Target Link Availability:** 99.999% (Annual Unavailability p = 0.001%)
* **Miscellaneous Branch/Feeder Losses:** 3.0 dB
* **Hardware Receiver Sensitivity Threshold:** -70.0 dBm

### 2. Evaluated Tower Configurations

* **Configuration A (Low Towers - Failed Baseline):** Tower A = 30 m AGL | Tower B = 35 m AGL
* **Configuration B (High Towers - Optimized Design):** Tower A = 100 m AGL | Tower B = 100 m AGL

### 3. Core Propagation Models Applied

* **Free-Space Path Loss (FSPL):** Calculated via the standard geometric log-scale law:

$$\text{FSPL } (\text{dB}) = 20\log_{10}(d_{\text{km}}) + 20\log_{10}(f_{\text{MHz}}) + 32.44$$



Result for 56.34 km at 7000 MHz: **144.4 dB**
* **Parabolic Dish Gain:** Evaluated using the physical aperture area and operating wavelength ($\lambda = c/f = 0.0428\text{ m}$):

$$G = 10\log_{10}\left( \eta \cdot \frac{4\pi A}{\lambda^2} \right) \quad \text{where } A = \pi \left(\frac{D_{\text{dish}}}{2}\right)^2$$



Result: **36.3 dBi**
* **Diffraction Loss:** Calculated utilizing Lee's empirical approximation of the single Knife-Edge Diffraction model, mapped to the single most punishing sub-path obstacle piercing the line-of-sight vector.
* **Rain Attenuation (ITU-R P.530-17 / P.838-3):** Incorporates specific horizontal attenuation scaling ($\gamma_R = k R^{\alpha}$) alongside a path length reduction factor ($r_{0.01}$) to account for non-uniform, localized rain cells:

$$r_{0.01} = \frac{1}{1 + d_{\text{km}}/d_0} \quad \text{where } d_0 = 35e^{-0.015 R_{0.01}}$$


$$A_{0.01} = \gamma_R \cdot d_{\text{km}} \cdot r_{0.01}$$



To achieve the strict 99.999% availability (p = 0.001%), the baseline is scaled according to ITU-R recommendations:

$$A_p = A_{0.01} \cdot \left(\frac{p}{0.01}\right)^{-0.5}$$



Result: **18.4 dB**

---

## Analysis & Comparative Results

### Case 1: Low Towers (30 m / 35 m) — Obstructed Path

When using typical utility-scale tower heights, the link budget breaks down entirely due to severe topological intrusions into the core line-of-sight vector and the surrounding 1st Fresnel zone.

* **Diffraction Loss:** 31.2 dB
* **Total System Path Loss:** 144.4 (FSPL) + 31.2 (Diff) + 18.4 (Rain) + 3.0 (Misc) = **197.0 dB**
* **Received Signal Level (RSL):** 30 (TX Power) + 36.3 (TX Gain) + 36.3 (RX Gain) - 197.0 = **-94.4 dBm**
* **Link Fade Margin:** -94.4 dBm - (-70.0 dBm Sensitivity) = **-24.4 dB**
* **Engineering Status:** FAIL (Severe path obstruction and signal blackout)

### Case 2: High Towers (100 m / 100 m) — Clear Line-of-Sight

Raising both structural tower heights to 100 m elevates the main beam axis safely above the local topography, completely eliminating terrain interaction.

* **Diffraction Loss:** 0.0 dB
* **Total System Path Loss:** 144.4 (FSPL) + 0.0 (Diff) + 18.4 (Rain) + 3.0 (Misc) = **165.7 dB**
* **Received Signal Level (RSL):** 30 (TX Power) + 36.3 (TX Gain) + 36.3 (RX Gain) - 165.7 = **-63.1 dBm**
* **Link Fade Margin:** -63.1 dBm - (-70.0 dBm Sensitivity) = **+6.9 dB**
* **Engineering Status:** PASS (Meets strict 99.999% network availability criteria)

---

## Key Engineering Insights

1. **Decisive Frequency Selection:** Operating long-distance microwave hops in rainy environments at high frequencies is fundamentally impossible. An evaluation at 18 GHz yielded >389 dB of rain attenuation, which is an insurmountable penalty. Dropping down to 7 GHz reduces rain loss to a manageable 18.4 dB.
2. **Clearance Control:** Tower heights directly dictate diffraction overhead. Substandard heights penalize the network with an additional 31.2 dB loss, causing terminal outage. Engineering structures up to 100 m completely clear the 1st Fresnel zone ($F_1 \ge 0.6$), minimizing path losses.
3. **Optimized Link Viability:** The final deployment template (7 GHz frequency + 1.2 m dishes + 100 m towers) delivers a reliable, positive fade margin layout capable of handling heavy precipitation events in Jeddah without dropping cellular backhaul traffic.
