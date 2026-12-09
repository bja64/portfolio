---
layout: project
title: Pedestrian Truss Bridge
description: Designing a safe 12 m truss bridge for pedestrians while minimizing material used.
technologies:
  - Statics
  - Truss Analysis
featured: false   # change to true to always show this project on your home page
image: /assets/images/chosen-fbd.png
imagealt: [Final bridge selection]
---

## Design Objective

 The goal is to design a pedestrian bridge truss under certain specifications. The necessary steps are to propose a truss configuration, select a material and cross section, verify the required factor of safety and deflection limit, and keep the total weight as low as possible. The bridge will be carried by two identical longitudinal trusses, separated by a width of 2 m, that match the recommended design.

Design requirements:
* Span 12 m, truss height 2.0-3.0 m, bridge width 2.0 m
* Maximum vertical load of 30 kN (uniformly distributed, shared equally by the two trusses)
* Minimum factor of safety of 2.0 and maximum vertical deflection of 25 mm
* Rigid and straight members, ideal pin joints, pin and roller support conditions, symmetric about bridge centerline
* Buckling is not considered in this project

## Designing Truss Configuration

### Choosing Geometry 
In my research on bridges I came across the Warren truss, a relatively simple yet common type of bridge truss consisting of repeating triangles. Given the range in potential height of the bridge, I decided to consider three four-panel Warren trusses with a 12 m span. I chose one at the minimum height, one at the maximum height, and one in the middle made up of equilateral triangles. The specific values are h = 2 m, h = 3 m, and h = 2.598 m (with all members 3 m) respectively.

![General FBD of Warren truss]({{ "/assets/images/general-fbd.png" | relative_url }})

I decided to write a general formula for each member of this truss in terms of h so I could easily plug in the three different h values and compare the results. All drawings on this page will use the same coordinate system as shown here in the top left.

### Assumptions and Equilibrium
1. Assumptions:
* The 30 kN load is split symmetrically between the two trusses, so each truss carries 15 kN, and I'll consider one truss.
* Instructions stated that it was appropriate to assume the load is distributed evenly across all five bottom pins, so 3 kN acts downward at each of A, B, C, D, and E.
* All member forces are assumed to be in tension. A negative result means the member is in compression.
2. Equilibrium:
* Pin support at A and roller support at E: 
  * ΣF<sub>x</sub> = 0 gives A<sub>x</sub> = 0
  * By symmetry A<sub>y</sub> = E<sub>y</sub> = 15/2 = 7.5 kN.

![Forces FBD of Warren truss]({{ "/assets/images/solved-fbd.png" | relative_url }})

### General Method of Joints

#### Joint A (A<sub>y</sub> = 7.5 kN up, 3 kN load down):

![Free-body diagram of joint A]({{ "/assets/images/truss-fbd-A.png" | relative_url }})

* ΣF<sub>y</sub> = 0: F<sub>AF</sub> sin θ + 7.5 - 3 = 0, so F<sub>AF</sub> = -4.5/sin θ
* ΣF<sub>x</sub> = 0: F<sub>AB</sub> + F<sub>AF</sub> cos θ = 0, so F<sub>AB</sub> = 4.5/tan θ

#### Joint F (no external load):

![Free-body diagram of joint F]({{ "/assets/images/truss-fbd-F.png" | relative_url }})

* ΣF<sub>y</sub> = 0: -F<sub>AF</sub> sin θ - F<sub>FB</sub> sin θ = 0, so F<sub>FB</sub> = -F<sub>AF</sub> = 4.5/sin θ
* ΣF<sub>x</sub> = 0: -F<sub>AF</sub> cos θ + F<sub>FB</sub> cos θ + F<sub>FG</sub> = 0, so F<sub>FG</sub> = (F<sub>AF</sub> - F<sub>FB</sub>) cos θ = -9/tan θ

#### Joint B (3 kN load down):

![Free-body diagram of joint B]({{ "/assets/images/truss-fbd-B.png" | relative_url }})

* ΣF<sub>y</sub> = 0: F<sub>FB</sub> sin θ + F<sub>BG</sub> sin θ - 3 = 0, so F<sub>BG</sub> = 3/sin θ - 4.5/sin θ = -1.5/sin θ
* ΣF<sub>x</sub> = 0: -F<sub>AB</sub> + F<sub>BC</sub> - F<sub>FB</sub> cos θ + F<sub>BG</sub> cos θ = 0, so F<sub>BC</sub> = F<sub>AB</sub> + (F<sub>FB</sub> - F<sub>BG</sub>) cos θ = 4.5/tan θ + (6/sin θ) cos θ = 10.5/tan θ

#### Joint G (no external load):

![Free-body diagram of joint G]({{ "/assets/images/truss-fbd-G.png" | relative_url }})

* ΣF<sub>y</sub> = 0: -F<sub>BG</sub> sin θ - F<sub>GC</sub> sin θ = 0, so F<sub>GC</sub> = -F<sub>BG</sub> = 1.5/sin θ
* ΣF<sub>x</sub> = 0: -F<sub>FG</sub> + F<sub>GH</sub> - F<sub>BG</sub> cos θ + F<sub>GC</sub> cos θ = 0, so F<sub>GH</sub> = -9/tan θ - 3/tan θ = -12/tan θ

#### Joint C (check by symmetry, 3 kN load down):

![Free-body diagram of joint C]({{ "/assets/images/truss-fbd-C.png" | relative_url }})

* ΣF<sub>y</sub> = 0: 2F<sub>GC</sub> sin θ - 3 = 0, so F<sub>GC</sub> = 1.5/sin θ (matches joint G)
* ΣF<sub>x</sub> = 0: F<sub>CD</sub> = F<sub>BC</sub>

The remaining members follow from symmetry about the centerline: F<sub>DE</sub> = F<sub>AB</sub>, F<sub>CD</sub> = F<sub>BC</sub>, F<sub>HI</sub> = F<sub>FG</sub>, F<sub>IE</sub> = F<sub>AF</sub>, F<sub>DI</sub> = F<sub>FB</sub>, F<sub>HD</sub> = F<sub>BG</sub>, F<sub>CH</sub> = F<sub>GC</sub>.

Using tan θ = h/1.5 and sin θ = h/√(h² + 2.25), I got the equation for the internal force in every member in terms of h, and solved from there.

## Finding Truss Internal Forces

### Truss Comparison Table

| Truss | h (m) | θ (°) | Diagonal length (m) | Max tension (kN) | Max compression (kN) |
|---|---|---|---|---|---|
| 1 | 2.000 | 53.13 | 2.500 | 7.875 (BC, CD) | 9.000 (GH) |
| 2 (equilateral) | 2.598 | 60.00 | 3.000 | 6.062 (BC, CD) | 6.928 (GH) |
| 3 | 3.000 | 63.43 | 3.354 | 5.250 (BC, CD) | 6.000 (GH) |

In every case the largest tension is in BC and CD, and the largest compression is in GH. I chose to move forward with Truss 2 because its maximum internal forces are 23% lower than for the 2 m truss, and all 15 members are the same length (3 m), which makes things much simpler when manufacturing. Truss 3 has about 13% lower forces than truss 2, but its diagonals are 12% longer and it uses the full allowable height.

![Specific FBD of equilateral Warren truss]({{ "/assets/images/chosen-fbd.png" | relative_url }})

## Specific Values for the Equilateral Truss

The equilateral truss has h = 3 sin 60° = 2.598 m, θ = 60° (sin 60° = 0.8660, cos 60° = 0.5), and all members 3 m long. Plugging these values into the previously obtained formulas gives us the internal force for each member.

### Sample Calculation
F<sub>AF</sub> = -4.5/sin θ  = -4.5/0.866 = -5.196 kN (compression)

### Member Force Table (3 kN at Each Bottom Pin, No Self-Weight)

| Member | Force (kN) | Type |
|---|---|---|
| AB, DE | +2.598 | Tension |
| BC, CD | +6.062 | Tension |
| FG, HI | -5.196 | Compression |
| GH | -6.928 | Compression |
| AF, IE | -5.196 | Compression |
| FB, DI | +5.196 | Tension |
| BG, HD | -1.732 | Compression |
| GC, CH | +1.732 | Tension |

The maximum tension is 6.062 kN in BC and CD, and the maximum compression is 6.928 kN in GH.

![General FBD of Warren truss]({{ "/assets/images/internal-fbd.png" | relative_url }})

## Choosing a Material

### Steel

I chose to check structural steel (ASTM A36) first, a strong and popular material. I used σ<sub>y</sub> = 250 MPa, E = 200 GPa, and ρ = 7860 kg/m³ for material properties.

1. Minimum cross-sectional area for stress:
* The governing member is GH, with F = 6.928 kN
* σ<sub>all</sub> = σ<sub>y</sub>/FOS = 250/2 = 125 MPa
* A<sub>min</sub> = F/σ<sub>all</sub> = 6928 N / 125 MPa = 55.4 mm²
2. Minimum cross-sectional area for deflection (unit-load method):
* A unit vertical load is applied at C, where the deflection is largest by symmetry. The member forces f (in kN per kN of unit load) come from the same joint analysis, with reactions of 0.5 at A and E. The deflection is:
  * δ<sub>C</sub> = Σ(F f L)/(AE)
* The sum is computed in the table:

| Members | Count | F (kN) | f | L (m) | Total F·f·L (kN·m) |
|---|---|---|---|---|---|
| AB, DE | 2 | +2.598 | +0.2887 | 3 | 4.500 |
| BC, CD | 2 | +6.062 | +0.8660 | 3 | 31.500 |
| FG, HI | 2 | -5.196 | -0.5774 | 3 | 18.000 |
| GH | 1 | -6.928 | -1.1547 | 3 | 24.000 |
| AF, IE | 2 | -5.196 | -0.5774 | 3 | 18.000 |
| FB, DI | 2 | +5.196 | +0.5774 | 3 | 18.000 |
| BG, HD | 2 | -1.732 | -0.5774 | 3 | 6.000 |
| GC, CH | 2 | +1.732 | +0.5774 | 3 | 6.000 |
| Sum | | | | | 126.000 |

* Setting δ<sub>C</sub> to 25 mm and solving for A gives:
  * A<sub>min</sub> = Σ(F f L)/(E δ<sub>max</sub>) = (126,000 N·m)/((200 × 10⁹ Pa)(0.025 m)) = 25.2 mm²
* Stress governs for steel, since 55.4 mm² > 25.2 mm².

#### Selected Section
* A 10 mm diameter solid bar is used for all members: A = π(10 mm)²/4 = 78.54 mm²
* This exceeds both minimum areas (55.4 mm² for stress and 25.2 mm² for deflection).
* Without self-weight: σ = 6928 N / 78.54 mm² = 88.21 MPa (FS = 250/88.21 = 2.83) and δ<sub>C</sub> = 126,000/((78.54 × 10⁻⁶)(200 × 10⁹)) = 8.02 mm

Self-weight of the 10 mm steel bar:
* Mass per length = ρA = 7860 × 78.54 × 10⁻⁶ = 0.617 kg/m
* Each 3 m member has a mass of 1.852 kg and a weight of 18.17 N (g = 9.81 m/s²)
* One truss has 15 members (45 m of bar): mass = 27.78 kg and weight = 272.5 N (1.8% of the 15 kN load)
* The weight of each member is split equally between its two end pins. Each pin, top and bottom, therefore receives half the weight of every member that meets there, and the truss is solved again with the method of joints.

#### Sample Self-Weight Calculation
1. Load at joint A:
* The downward load at A is now 3 + 0.01817 = 3.01817 kN
* The total vertical load on the truss is now 15 kN + 0.27252 kN = 15.27252 kN
  * This means A<sub>y</sub> = E<sub>y</sub> = 15.27252/2 = 7.63626 kN
2. Forces from members:
* ΣF<sub>y</sub> = 0: 7.63626 - 3.01817 + F<sub>AF</sub> sin 60° = 0
  * F<sub>AF</sub> = -5.332 kN (compression)
* ΣF<sub>x</sub> = 0: F<sub>AB</sub> + F<sub>AF</sub> cos 60° = 0
  * F<sub>AB</sub> = -(-5.332)(0.5) = +2.666 kN (tension)

#### Self-Weight Results

Compared with the no-self-weight case (F<sub>AF</sub> = -5.196 kN and F<sub>AB</sub> = +2.598 kN), the forces increase by 2.6%. This percentage varies slightly among other members.

* Results with self-weight (steel):
  * Maximum compression: 7.091 kN in GH
  * Maximum tension: 6.214 kN in BC and CD.
  * σ<sub>max</sub> = 7091 N / 78.54 mm² = 90.28 MPa, so FS = 250/90.28 = 2.77 ≥ 2.0
  * Σ(F f L) = 129.0 kN·m, so δ<sub>C</sub> = 129,011/((78.54 × 10⁻⁶)(200 × 10⁹)) = 8.21 mm ≤ 25 mm

#### Member Forces with Self-Weight

| Member | Force (kN) |
|---|---|
| AB, DE | +2.666 |
| BC, CD | +6.214 |
| FG, HI | -5.317 |
| GH | -7.091 |
| AF, IE | -5.332 |
| FB, DI | +5.301 |
| BG, HD | -1.795 |
| GC, CH | +1.753 |

The 10 mm steel bar satisfies the factor of safety and deflection requirements, with stress as the governing factor.

### Aluminum

To compare to a lighter material, I chose 6061-T6 aluminum, using σ<sub>y</sub> = 240 MPa, E = 70 GPa, and ρ = 2710 kg/m³. The member forces and unit-load sum are the same as for steel.

1. Minimum cross-sectional area for stress:
* σ<sub>all</sub> = 240/2 = 120 MPa
* A<sub>min</sub> = 6928 N / 120 MPa = 57.7 mm²
2. Minimum cross-sectional area for deflection:
* A<sub>min</sub> = Σ(F f L)/(E δ<sub>max</sub>) = (126,000 N·m)/((70 × 10⁹ Pa)(0.025 m)) = 72.0 mm²
* Deflection governs for aluminum, since 72.0 mm² > 57.7 mm². This is equivalent to a bar diameter of about 9.57 mm.
3. Selected section:
* For simplicity, I chose the same 10 mm diameter solid bar (A = 78.54 mm²).
* Without self-weight: σ = 88.21 MPa (FOS = 240/88.21 = 2.72) and δ<sub>C</sub> = 126,000/((78.54 × 10⁻⁶)(70 × 10⁹)) = 22.92 mm
4. Self-weight of the 10 mm aluminum bar:
* Mass per length = ρA = 2710 × 78.54 × 10⁻⁶ = 0.213 kg/m
* Each 3 m member has a mass of 0.639 kg and a weight of 6.27 N
* One truss (45 m of bar): mass = 9.59 kg and weight = 94.0 N (0.6% of the 15 kN load)
5. Results with self-weight (aluminum):
* Maximum compression: 6.984 kN in GH. Maximum tension: 6.115 kN in BC and CD.
* σ<sub>max</sub> = 6984 N / 78.54 mm² = 88.92 MPa, so FS = 240/88.92 = 2.70 ≥ 2.0
* Σ(F f L) = 127.0 kN·m, so δ<sub>C</sub> = 127,038/((78.54 × 10⁻⁶)(70 × 10⁹)) = 23.11 mm ≤ 25 mm 

#### Member Forces with Self-Weight

| Member | Force (kN) |
|---|---|
| AB, DE | +2.622 |
| BC, CD | +6.115 |
| FG, HI | -5.238 |
| GH | -6.984 |
| AF, IE | -5.243 |
| FB, DI | +5.232 |
| BG, HD | -1.754 |
| GC, CH | +1.739 |

## Final Design

I recommend the four-panel equilateral Warren truss (h = 2.598 m, 3 m members, 12 m span) built from 10 mm diameter solid 6061-T6 aluminum bars. 2 of these trusses will weigh 19.18 kg.

Both materials satisfy every requirement with the same 10 mm bar, so the choice comes down to weight. The aluminum truss is about 65.5% lighter (9.59 kg vs. 27.78 kg per truss), and although its deflection approaches the maximum, it's still an acceptable value. The factor of safety in stress is higher in steel, but not by much (2.77 vs. 2.70). Aluminum is therefore the clear choice in having a light bridge that still meets all requirements.