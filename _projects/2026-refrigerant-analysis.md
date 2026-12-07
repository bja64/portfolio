---
layout: project
title: Automobile Air-Conditioning and Refrigerant Analysis
description: Comparing the use of R-1234yf to a baseline of R-134a in an air conditioner.
technologies:
  - Thermodyamics
  - Property Tables
featured: false   # change to true to always show this project on your home page
image: [/assets/images/spaceship-design.jpg]
imagealt: [Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons]
---

## Part A - Operating Pressures
1. Evaporator pressure:
* P₁ = P₄ = P<sub>sat</sub>(5°C) = 3.731 bar abs
2. Condenser pressure:
* P₂ = P₃ = P<sub>sat</sub>(50°C) = 13.023 bar abs
3. Compressor pressure ratio:
* r<sub>p</sub> = 13.023/3.731 = 3.49
* The given R-134a ratio is 3.64, so the R-1234yf ratio is lower by 0.15 (4.12%)

## Part B - Thermodynamic States
1. State 1 (saturated vapor, 5°C):
* h₁ = h<sub>g</sub>(5°C) = 366.52 kJ/kg
* s₁ = s<sub>g</sub>(5°C) = 1.5987 kJ/(kg·K)
* v₁ = v<sub>g</sub>(5°C) = 0.048235 m³/kg
2. State 3 (saturated liquid, 50°C):
* h₃ = h<sub>f</sub>(50°C) = 269.85 kJ/kg
3. State 4 (expansion valve outlet):
* h₄ = h₃ = 269.85 kJ/kg (because the valve is isenthalpic)
* At T₄ = 5°C, h<sub>f</sub> = 206.51 kJ/kg and h<sub>g</sub> = 366.52 kJ/kg. Then State 4 is a two-phase mixture with:
  * x₄ = (269.85-206.51)/(366.52-206.51) = 0.396
4. State 2s (isentropic compressor outlet):
* s<sub>2s</sub> = s₁ = 1.5987 kJ/(kg·K)
* s<sub>f</sub>(50°C) = 1.2312 kJ/(kg·K) and s<sub>g</sub>(50°C) = 1.6092 kJ/(kg·K)
* Because s<sub>2s</sub> < s<sub>g</sub>, this state is inside the saturation dome. Therefore:
  * x<sub>2s</sub> = (1.5987-1.2312)/(1.6092-1.2312) = 0.9722<br>
  * Then h<sub>2s</sub> = h<sub>f</sub>(50°C) + x<sub>2s</sub>(h<sub>g</sub>(50°C)-h<sub>f</sub>(50°C)) = 269.85 + 0.9722(391.98-269.85) = 388.58 kJ/kg
5. State 2 (actual compressor outlet)
* Given η<sub>c</sub> = 0.75, h₁ = 366.52 kJ/kg, and h<sub>2s</sub> = 388.58:
* h₂ = 366.52 + (388.58-366.52)/0.75 = 395.93 kJ/kg
* Since h₂ > h<sub>g</sub>(50°C) = 391.98 kJ/kg, state 2 is superheated vapor.
* For T₂, interpolate in the superheated table:
  * At 13 bar, between 50°C (h = 392.0) and 55°C (h = 398.3): T = 50 + 5(395.93 − 392.0)/(398.3 − 392.0) = 53.12°C
  * At 14 bar, between 55°C (h = 395.8) and 60°C (h = 402.2): T = 55 + 5(395.93 − 395.8)/(402.2 − 395.8) = 55.10°C
  * At 13.023 bar: T₂ = 53.12 + 0.023(55.10 − 53.12) = 53.2°C

### State Summary Table

| <span style="white-space: nowrap;">State</span> | Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) |
|---|---|---|---|---|---|---|
| 1 | Saturated vapor | 3.731 | 5 | 366.52 | 1.5987 | <span style="white-space: nowrap;">0.048235</span> |
| 2s | Two-phase mixture, x = 0.9722 | 13.023 | 50 | 388.58 | 1.5987 | – |
| 2 | Superheated vapor | 13.023 | 53.2 | 395.93 | – | – |
| 3 | Saturated liquid | 13.023 | 50 | 269.85 | – | – |
| 4 | Two-phase mixture, x = 0.396 | 3.731 | 5 | 269.85 | – | – |

## Part C - R-1234yf System Performance Calculations

1. Refrigeration effect:
* q<sub>e</sub> = h₁ − h₄ = 366.52 − 269.85 = 96.67 kJ/kg
2. Required refrigerant mass flow rate:
* ṁ = Q̇<sub>e</sub> / q<sub>e</sub> = 6.50 / 96.67 = 0.06724 kg/s
3. Compressor power:
* Ẇ<sub>c</sub> = ṁ(h₂ − h₁) = 0.06724 × (395.93 − 366.52) = 1.9775 kW
4. Cooling COP:
* COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 / 1.9775 = 3.29
5. Condenser heat-rejection rate:
* Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 + 1.9775 = 8.48 kW
6. Compressor inlet volumetric flow rate:
* V̇₁ = ṁv₁ = 0.06724 × 0.048235 × 3600 s/h = 11.68 m³/h

## Part D - Comparisons and Conversion Evaluation

All percent changes are calculated by (x<sub>yf</sub> - x<sub>a</sub>)/x<sub>a</sub>, where x<sub>yf</sub> is some value for R-1234yf and x<sub>a</sub> is the corresponding value for R-134a. R-134a values are taken from the values provided in the instructions.

### Value Comparision Table

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +0.105 bar (+2.9%) |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −0.166 bar (−1.3%) |
| Pressure ratio | 3.64 | 3.49 | −0.15 (−4.1%) |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Quality at state 4, x₄ | 0.329 | 0.396 | +0.067 |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.93 | +109.71 kJ/kg |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP | 3.63 | 3.29 | −9.4% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet flow (m³/h) | 10.19 | 11.68 | +14.6% |

