---
layout: project
title: Automobile Air-Conditioning and Refrigerant Analysis
description: Comparing the use of R-1234yf to a baseline of R-134a in an air conditioner.
technologies:
  - Thermodynamics
  - Property Tables
featured: false   # change to true to always show this project on your home page
image: [/assets/images/spaceship-design.jpg]
imagealt: [Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons]
---

## Part A - Operating Pressures

R-1234yf properties come from the supplied tables. P<sub>sat</sub> and the state properties at 5°C and 50°C are read directly from the rows, and only solving for T₂ required interpolation.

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
  * x<sub>2s</sub> = (1.5987-1.2312)/(1.6092-1.2312) = 0.9722
  * Then h<sub>2s</sub> = h<sub>f</sub>(50°C) + x<sub>2s</sub>(h<sub>g</sub>(50°C)-h<sub>f</sub>(50°C)) = 269.85 + 0.9722(391.98-269.85) = 388.58 kJ/kg
5. State 2 (actual compressor outlet):
* Given η<sub>c</sub> = 0.75, h₁ = 366.52 kJ/kg, and h<sub>2s</sub> = 388.58 kJ/kg:
* h₂ = 366.52 + (388.58-366.52)/0.75 = 395.93 kJ/kg
* Since h₂ > h<sub>g</sub>(50°C) = 391.98 kJ/kg, state 2 is superheated vapor.
* For T₂, interpolate in the superheated table:
  * At 13 bar, between 50°C (h = 392.0 kJ/kg) and 55°C (h = 398.3 kJ/kg): T = 50 + 5(395.93 - 392.0)/(398.3 - 392.0) = 53.12°C
  * At 14 bar, between 55°C (h = 395.8 kJ/kg) and 60°C (h = 402.2 kJ/kg): T = 55 + 5(395.93 - 395.8)/(402.2 - 395.8) = 55.10°C
  * At 13.023 bar: T₂ = 53.12 + 0.023(55.10 - 53.12) = 53.2°C

### State Summary Table

| <span style="white-space: nowrap;">State</span> | Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) |
|---|---|---|---|---|---|---|
| 1 | Saturated vapor | 3.731 | 5 | 366.52 | 1.5987 | <span style="white-space: nowrap;">0.048235</span> |
| 2s | Two-phase mixture, x = 0.9722 | 13.023 | 50 | 388.58 | 1.5987 | – |
| 2 | Superheated vapor | 13.023 | 53.2 | 395.93 | – | – |
| 3 | Saturated liquid | 13.023 | 50 | 269.85 | – | – |
| 4 | Two-phase mixture, x = 0.396 | 3.731 | 5 | 269.85 | – | – |

T for states 2s, 3, and 4 is the saturation temperature at the stated pressure.

## Part C - R-1234yf System Performance Calculations

1. Refrigeration effect:
* q<sub>e</sub> = h₁ - h₄ = 366.52 - 269.85 = 96.67 kJ/kg
2. Required refrigerant mass flow rate:
* ṁ = Q̇<sub>e</sub> / q<sub>e</sub> = (6.50 kW) / (96.67 kJ/kg) = 0.06724 kg/s
3. Compressor power:
* Ẇ<sub>c</sub> = ṁ(h₂ - h₁) = 0.06724 kg/s × (395.93 - 366.52) kJ/kg = 1.9775 kW
4. Cooling COP:
* COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 / 1.9775 = 3.29
5. Condenser heat-rejection rate:
* Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 + 1.9775 = 8.48 kW
6. Compressor inlet volumetric flow rate:
* V̇₁ = ṁv₁ = 0.06724 × 0.048235 × 3600 s/h = 11.68 m³/h

## Part D - Comparisons and Conversion Evaluation

### Basic Comparison Calculations (R-1234yf results to R-134a baseline)

1. Change in mass flow rate:
* (0.06724 - 0.05031) / 0.05031 = +33.7%
2. Change in compressor inlet volumetric flow rate:
* (11.68 - 10.19) / 10.19 = +14.6%
3. Required change in compressor displacement:
* V<sub>d,yf</sub> / V<sub>d,134a</sub> = V̇<sub>1,yf</sub> / V̇<sub>1,134a</sub> = 11.68 / 10.19 = 1.146
* The compressor displacement must increase by about 14.6%.
4. Change in compressor power:
* (1.98 - 1.79) / 1.79 = +10.6%
5. Change in cooling COP:
* (3.29 - 3.63) / 3.63 = -9.4%
6. Change in condenser heat rejection:
* (8.48 - 8.29) / 8.29 = +2.3%
7. Change in operating pressures:
* The evaporator pressure is higher by 3.731 - 3.626 = 0.105 bar (+2.9%).
* The condenser pressure is lower by 13.189 - 13.023 = 0.166 bar (-1.3%).
8. Why the compressor and expansion valve may need to change:
* The compressor inlet volume flow rises 14.6%, so about 14.6% more displacement is needed at the same speed and volumetric efficiency, and power input is about 10.6% higher.
* The expansion valve must pass 33.7% more mass flow (due to R-1234yf's smaller refrigeration effect), with a slightly smaller pressure drop (9.292 vs 9.563 bar) and more vapor at its outlet (x₄ = 0.396 vs 0.329).

### Value Comparison Table

All percent changes are calculated by [(x<sub>yf</sub> - x<sub>a</sub>)/(x<sub>a</sub>)] × 100%, where x<sub>yf</sub> is some value for R-1234yf and x<sub>a</sub> is the corresponding value for R-134a. Non-percentage changes are simply x<sub>yf</sub> - x<sub>a</sub>. R-134a values are taken from the values provided in the instructions.

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Mass flow rate (ṁ, kg/s) | 0.05031 | 0.06724 | +33.7% |
| Compressor inlet flow (V̇₁, m³/h) | 10.19 | 11.68 | +14.6% |
| Compressor power (Ẇ<sub>c</sub>, kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP (COP<sub>R</sub>)| 3.63 | 3.29 | -9.4% |
| Condenser heat rejection (Q̇<sub>c</sub>, kW) | 8.29 | 8.48 | +2.3% |
| Evaporator pressure (P₁, bar abs) | 3.626 | 3.731 | +0.105 bar (+2.9%) |
| Condenser pressure (P₂, bar abs) | 13.189 | 13.023 | -0.166 bar (-1.3%) |
| Pressure ratio (r<sub>p</sub>) | 3.64 | 3.49 | -0.15 (-4.1%) |
| Refrigeration effect (q<sub>e</sub>, kJ/kg) | 129.20 | 96.67 | -25.2% |
| Quality at valve outlet (x₄) | 0.329 | 0.396 | +0.067 |
| Compressor discharge enthalpy (h₂, kJ/kg) | 286.22 | 395.93 | --- |

### Engineering Discussion
Converting this system at the same cooling capacity and temperatures is more than just swapping the refrigerant. R-1234yf's refrigeration effect is about 25% smaller, so the mass flow rises 33.7% and the compressor inlet volume flow rises 14.6%. The compressor therefore needs about 14.6% more displacement (or a higher speed) and about 10.6% more input power. The expansion valve must pass 33.7% more mass flow with a slightly smaller pressure drop and more vapor at its outlet, so it must be re-sized. The condenser must reject about 2.3% more heat, and the cooling COP falls about 9.4%, so the efficiency penalty should be considered. Operating pressures also change, though only slightly (evaporator +0.105 bar, condenser -0.166 bar).