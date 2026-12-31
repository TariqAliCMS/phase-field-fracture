# Phase-Field Fracture: Brittle vs Ductile

A crack grows from a short notch through a 2D plane-strain sample, once in a
**brittle** material and once in a **ductile** (von Mises) material, under the
same load. The same comparison is then made in a **polycrystal** with weak grain
boundaries, where the crack can choose between cutting through grains and
following the boundaries.

### Single crystal

<p align="center"><img src="figures/single_crystal_brittle_vs_ductile_bright.gif" width="100%"></p>

**Animation 1.** Single crystal, same load (G = 1.25 G<sub>c</sub>, fixed grip), same
clock. The ductile crack (bottom, σ<sub>y</sub> = 22) drags a plastic wake (purple
core) and runs at less than half the brittle speed. The thin section in the middle
of the ductile crack is the original notch, cut before any load was applied.

<p align="center"><img src="figures/stress_strain_field_single_crystal_ductile_sy22_v2.gif" width="100%"></p>

**Animation 2.** Stress σ<sub>yy</sub> (top) and strain ε<sub>yy</sub> (middle) in
the ductile single crystal (σ<sub>y</sub> = 22). The white line marks the crack
(damage 0.9). The stress concentrates at the two tips and is released behind
them; the strain is largest inside the crack band, where the broken material
opens.

### Polycrystal

<p align="center"><img src="figures/polycrystal_brittle_vs_ductile_bright.gif" width="100%"></p>

**Animation 3.** The same 24 random grains, the same load, three materials: weak
boundaries (G<sub>c</sub> = 0.05 at the boundary centre), G = 0.8 G<sub>c</sub>. The
crack is shown in red on the grain structure (Section 5).

<p align="center"><img src="figures/stress_strain_field_polycrystal_brittle_gc0.05_v2.gif" width="100%"></p>

**Animation 4.** Stress and strain in the brittle polycrystal with weak
boundaries. Grain boundaries are drawn faintly. The stress peak travels with
the crack tip along the boundaries, and drops each time the crack jumps.

## Contents
1. [Summary](#1-summary)
2. [Model](#2-model)
3. [Model checks, step by step](#3-model-checks-step-by-step)
4. [Brittle vs ductile crack](#4-brittle-vs-ductile-crack)
5. [Polycrystal](#5-polycrystal)
6. [Limits](#6-limits)
7. [Data](#data)
8. [Code](#code)
9. [Author](#author)

---

## 1. Summary

- **The model passes every check** against closed-form results (Figs 1–7):
  plasticity, the start of damage, the crack profile, the Griffith threshold and
  the energy balance, each within 0.5 % or better.
- **Ductile cracks are slower** (Fig 8): at G = 1.25 G<sub>c</sub> the speed is 0.59
  (brittle), 0.29, 0.26 and 0.22 (σ<sub>y</sub> = 30, 22, 18).
- **Why:** plasticity widens the damage band behind the tip, so each cell of new
  crack costs 10–13 % more energy (Fig 9). The same wider band raises the peak
  stress by 4–5 % (Fig 10).
- **Polycrystal:** weak boundaries pull the crack off its straight path, and
  plasticity can stop it (Animation 3). The peak stress falls to 64 % of the
  single-crystal value (Fig 11).

## 2. Model

- **Damage:** phase field d (0 intact, 1 broken), AT1 form, width ℓ = 4 cells,
  viscous update, no healing.
- **Elasticity:** isotropic, plane strain, E′ = 8163, ν = 0.3; the broken material
  carries no stress.
- **Plasticity (ductile case):** von Mises (J2) with linear hardening H = 100.
  The plastic work is stored energy and adds to the energy that drives damage.
- **Sample:** periodic cell 768 × 192 cells, central notch 64 cells, both tips free.
- **Load:** either a fixed strain held constant (*fixed grip*, given as the energy
  release rate G of a long crack), or a slowly rising strain
  (dε/dt = 5 × 10⁻⁷) for stress–strain curves.

The theory gives four predictions, checked in this order in Section 3:

1. damage starts where the stored energy ψ<sub>e</sub> + W<sub>p</sub> reaches
   3G<sub>c</sub>/(16ℓ);
2. a grown crack has the profile (1 − |s|/2ℓ)², whose energy per unit length is
   exactly G<sub>c</sub>;
3. a crack grows only when G ≥ G<sub>c</sub> (Griffith);
4. at fixed grip every cell of new crack unloads the sample by a fixed amount, so
   the stress falls linearly with crack length.

## 3. Model checks, step by step

No model setting was changed and no number was fitted.

<p align="center"><img src="figures/fig1_check_j2_plasticity.png" width="75%"></p>

**Figure 1. Plasticity alone (damage off).** Uniform cell, no crack, rising
ε<sub>yy</sub>, ⟨σ<sub>xx</sub>⟩ = 0. Lines: independent one-point calculation of the
same plasticity law. Yield stress and hardening agree within 0.015 %.

<p align="center"><img src="figures/fig2_check_start_of_damage.png" width="75%"></p>

**Figure 2. Start of damage (prediction 1).** The same cell with damage on. Each
point is the simulation's ψ<sub>e</sub> + W<sub>p</sub> at the first step with
damage; all lie within 0.05 % of 3G<sub>c</sub>/(16ℓ). Stress at that moment:
17.46, 20.69, 24.94, 27.66 for σ<sub>y</sub> = 15, 18, 22, 30.

<p align="center"><img src="figures/fig3_check_crack_profile.png" width="75%"></p>

**Figure 3. Crack profile (prediction 2).** Damage across a grown crack against
(1 − |s|/2ℓ)². Its energy per unit length is Γ = 0.9989 G<sub>c</sub>: the grid adds
no measurable error to the toughness.

<p align="center"><img src="figures/fig4_check_griffith_long_crack.png" width="75%"></p>

**Figure 4. Griffith threshold (prediction 3).** Long notch (256 cells), fixed grip.
At G = 1.05 G<sub>c</sub> the crack grows steadily; at G = 0.95 G<sub>c</sub> it does
not grow at all (up to t = 3000).

<p align="center"><img src="figures/fig5_speed_vs_load.png" width="70%"></p>

**Figure 5. How far above G<sub>c</sub> a crack needs to be.** Steady crack speed at
four loads. The dashed line through the two lowest loads reaches zero speed at
G = 0.995 G<sub>c</sub>, within 0.5 % of Griffith.

<p align="center"><img src="figures/fig6_check_stress_drop.png" width="75%"></p>

**Figure 6. Energy balance (prediction 4).** Mean stress against crack length at
fixed grip, G = 1.25 G<sub>c</sub>. The expected slope is E′ε/W = 0.013424 per cell;
the simulated slopes agree within 0.06 % for all four materials. Plasticity
changes how fast the crack moves, not how much load the cracked sample carries.

<p align="center"><img src="figures/fig7_check_peak_stress.png" width="75%"></p>

**Figure 7. Peak stress of a short crack.** Rising strain, brittle. The reference
lines come from elastic solves of the same cell with a frozen crack and
G = G<sub>c</sub>. For the measured length of the damage band the predicted peak is
8.91–9.31; the simulation peaks at 9.30. A long periodic cell matters: an
infinite-plate formula (9.01) describes neither cell shape.

## 4. Brittle vs ductile crack

<p align="center"><img src="figures/fig8_crack_growth_brittle_vs_ductile.png" width="80%"></p>

**Figure 8. Crack growth at the same load** (fixed grip, G = 1.25 G<sub>c</sub>).
Speed is measured in the shaded steady part.

- Speed: 0.59 (brittle), 0.29 (σ<sub>y</sub> = 30), 0.26 (22), 0.22 (18).
- A lower yield stress also delays the start: the σ<sub>y</sub> = 18 crack takes
  11 times longer than the brittle one to grow its first 5 cells.
- Even σ<sub>y</sub> = 30, above the cohesive strength 27.7, halves the speed: the
  stress at the tip is far above the applied stress, so the tip still yields.

<p align="center"><img src="figures/fig9_plastic_wake.png" width="75%"></p>

**Figure 9. Why the ductile crack is slower: the plastic wake.** Plastic strain
across the grown crack. It sits in a thin band on each side of the crack line,
where the damage is high.

- The band makes the damage profile wider, so the crack energy per unit length
  rises to Γ = 1.10, 1.12 and 1.13 G<sub>c</sub> (σ<sub>y</sub> = 30, 22, 18).
- Less of the load is left to drive the crack: the energy balance with these Γ
  values reproduces the measured speeds within 1–12 %.
- **Grid test:** with half the cell size the band keeps the same physical width,
  Γ changes by 0.4 % and the ductile-to-brittle speed ratio by 1 %.

<p align="center"><img src="figures/fig10_stress_strain_single_grain.png" width="75%"></p>

**Figure 10. Stress–strain curves, single grain** (rising strain; the thin grey
start is not simulated).

- Brittle peak 9.30; ductile peaks 9.69–9.77, and failure 4–5 % later in strain.
- The wider damage band explains most of the higher peak: scaling the brittle
  peak by √(Γ/G<sub>c</sub>) predicts +4.8 to +6.2 %, against +4.2 to +5.0 % simulated.
- Once started, all cracks advance at the same rate per unit of applied strain:
  under a rising strain the loading rate, not the material, sets the speed.

## 5. Polycrystal

24 random grains (mean size 78 cells), G<sub>c</sub> = 1 in the grains, lower
G<sub>c</sub> in diffuse boundary bands (width 2 cells).

**Weak boundaries, G<sub>c</sub> = 0.05, fixed grip G = 0.8 G<sub>c</sub>**
(Animation 3). The load is below the grain toughness, so cracks can only follow
boundaries.

- **Brittle:** fully intergranular, crosses 92 % of the width.
- **σ<sub>y</sub> = 22:** plasticity shields the tip; the crack arrests after 18 %.
- **σ<sub>y</sub> = 10:** 12 % of the sample yields, the plastic work drives the
  crack, and it crosses 96 % of the width.

**Stronger boundaries, G<sub>c</sub> = 0.2, G = 1.1 G<sub>c</sub>.** Above the grain
toughness the brittle crack cuts through grains and jogs at boundaries (crosses
75 % of the width); the ductile crack (σ<sub>y</sub> = 22) arrests after 16 %.

<p align="center"><img src="figures/fig11_stress_strain_polycrystal.png" width="100%"></p>

**Figure 11. Stress–strain curves, polycrystal** (boundary G<sub>c</sub> 0.05 top,
0.2 bottom).

- **Weak boundaries:** peak 5.94, 64 % of the single grain. The sawtooth is the
  crack jumping from one triple junction to the next.
- **σ<sub>y</sub> = 22** follows almost the same curve: under a rising strain the
  arrest seen at fixed grip only delays the next jump.
- **σ<sub>y</sub> = 10** fails first, 9 % below brittle: the grains yield before the
  boundaries break.
- **Stronger boundaries:** peaks 7.84 (brittle) and 8.13 (σ<sub>y</sub> = 22).

## 6. Limits

- **Two dimensions, one grain map.** Crack paths at junctions depend on the local
  geometry; a second grain map is needed before quoting path statistics.
- **Periodic cell.** Crack speeds are measured before the two tips feel each
  other's periodic images.
- **The plastic band is 1–2 cells wide.** Its width, Γ and the speed ratio are
  grid-converged, but its inner shape is only just resolved.
- **Units are dimensionless:** stresses in units of the stiffness
  (C<sub>11</sub> = 10000), lengths in cells, time in units of the damage viscosity.

## Data

The folder [data/](data/) holds one CSV per run.

- `single_crystal_*_G1.25.csv`: the four fixed-grip runs of Figure 8 (time,
  crack growth in cells, mean σ<sub>yy</sub>).
- `speed_vs_load_brittle_G*.csv`: the four runs of Figure 5 (same columns).
- `stress_strain_*.csv`: the nine rising-strain runs of Figures 10 and 11 (applied
  strain, mean σ<sub>yy</sub>, advance of the right crack tip in cells).

## Code

The source code is not publicly available. This repository contains the results,
figures and data only. Access to the code can be requested from the author.

## Author

Tariq Ali, School of Materials Science and Engineering,
Kookmin University, Seoul.
