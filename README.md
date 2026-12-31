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

**Animation 2.** Stress σ<sub>yy</sub> (top), strain ε<sub>yy</sub> (middle) and the
stress–strain curve (bottom) in the ductile single crystal (σ<sub>y</sub> = 22),
under a rising strain. The white line marks the crack (φ = 0.9). The stress concentrates at the two tips and is released behind
them; the strain is largest inside the crack band, where the broken material
opens.

### Polycrystal

<p align="center"><img src="figures/polycrystal_brittle_vs_ductile_bright.gif" width="100%"></p>

**Animation 3.** The same 24 random grains and the same load for three materials:
brittle (top), σ<sub>y</sub> = 22 (middle) and σ<sub>y</sub> = 10 (bottom). Weak
boundaries (G<sub>c</sub> = 0.05), fixed grip G = 0.8 G<sub>c</sub>; the crack is red
(Section 5).

<p align="center"><img src="figures/stress_strain_field_polycrystal_brittle_gc0.05_v2.gif" width="100%"></p>

**Animation 4.** Stress (top), strain (middle) and the stress–strain curve (bottom)
in the brittle polycrystal with weak boundaries, under a rising strain. Grain
boundaries are drawn faintly. The stress peak travels with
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

**Detailed pages:** [full theory](docs/theory.md) · [model checks in detail](docs/model_checks.md)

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

> The full formulation, with derivations and assumptions, is in
> [docs/theory.md](docs/theory.md).

- **Crack:** a phase field φ (0 intact, 1 broken) of AT1 type, 16 cells wide
  (ℓ = 4). It grows at a finite rate and never heals. Broken material carries no
  stress.
- **Material:** isotropic elasticity in plane strain (E′ = 8163, ν = 0.3). The
  ductile material adds von Mises plasticity (yield stress σ<sub>y</sub>,
  hardening H = 100).
- **What drives the crack:** the stored elastic energy ψ<sub>e</sub>, plus, in the
  ductile material, the plastic work W<sub>p</sub>.
- **Load:** the sample is pulled in y and free to contract in x. The load is given
  as the energy release rate G = ½E′e²N<sub>y</sub> of a long crack, in units of the
  toughness G<sub>c</sub>. It is either held fixed (*fixed grip*) or raised slowly
  for stress–strain curves.
- **Sample:** periodic cell 768 × 192 cells with a central notch of 64 cells; the
  polycrystal has 24 random grains whose boundaries are bands of low G<sub>c</sub>.

The theory gives the results that Section 3 checks, in this order:

1. damage starts only where ψ<sub>e</sub> + W<sub>p</sub> reaches 3G<sub>c</sub>/(16ℓ)
   (Figs 1–2);
2. a grown crack has the profile (1 − |s|/2ℓ)², whose energy per unit length is
   exactly G<sub>c</sub> (Fig 3);
3. a crack grows only when G > G<sub>c</sub> (Griffith), and its speed follows
   G − Γ = ηIv: it rises linearly with G, and a wider damage band (larger Γ) makes
   it slower (Figs 4–5);
4. at fixed grip every cell of new crack unloads the sample by the same amount
   (Fig 6).

## 3. Model checks, step by step

Each figure tests one piece of the model, from the material law up to a growing
crack. No model setting was changed and no number was fitted. Set-up, method and
all numbers for each check are in [docs/model_checks.md](docs/model_checks.md).

<p align="center"><img src="figures/fig1_check_j2_plasticity.png" width="75%"></p>

**Figure 1. Plasticity alone (damage switched off).** A uniform cell without a crack
is stretched in y; points are the simulation, lines the exact one-point solution of
the same plasticity law. Grey points are the elastic part, the same for all three
yield stresses.
**Result:** the yield point and the hardening slope agree within 0.015 %.

<p align="center"><img src="figures/fig2_check_start_of_damage.png" width="75%"></p>

**Figure 2. When damage starts.** The same cell with damage on. Each
line is the stored energy ψ<sub>e</sub> + W<sub>p</sub> as the strain rises, from the
exact solution; the dashed line is the threshold 3G<sub>c</sub>/(16ℓ). Points mark
where the simulation first shows damage. A lower yield stress needs more strain,
because after yield the stress, and so the energy, rises slowly.
**Result:** every point lies on the threshold within 0.05 %.

<p align="center"><img src="figures/fig3_check_crack_profile.png" width="75%"></p>

**Figure 3. Shape of a grown crack.** The crack field across a crack
that has grown through the sample, against the theoretical profile
(1 − |s|/2ℓ)², which reaches zero at |s| = 2ℓ = 8 cells.
**Result:** the profile matches, and its energy per unit length is
Γ = 0.9989 G<sub>c</sub>, so the grid adds no error to the toughness.

<p align="center"><img src="figures/fig4_check_griffith_long_crack.png" width="75%"></p>

**Figure 4. Griffith threshold.** A long notch (256 cells) held at a
load just above and just below G<sub>c</sub>.
**Result:** at G = 1.05 G<sub>c</sub> the crack grows steadily; at G = 0.95 G<sub>c</sub>
it only forms its damage profile (under one cell) and then never moves.

<p align="center"><img src="figures/fig5_speed_vs_load.png" width="70%"></p>

**Figure 5. Crack speed against load (speed law).** Steady speed of the brittle
crack at four loads; the speed law predicts a straight line that reaches zero at
G = Γ ≈ G<sub>c</sub>. The dashed line through the two lowest loads gives the load at which the
speed would fall to zero.
**Result:** zero speed at G = 0.995 G<sub>c</sub>, within 0.5 % of Griffith; above it,
the further the load is above G<sub>c</sub>, the faster the crack.

<p align="center"><img src="figures/fig6_check_stress_drop.png" width="75%"></p>

**Figure 6. Energy balance of a growing crack.** Mean stress against total crack length
(both tips) at fixed grip, G = 1.25 G<sub>c</sub>, for all four materials. The
dashed line has the theoretical slope E′ε/W = 0.013424 per cell (its height is
matched to the brittle data); slopes are measured in the shaded range.
**Result:** the four lines lie on top of each other and on the dashed line; every
slope is within 0.06 % of theory. Plasticity changes how fast the crack moves, not
how much load the cracked sample carries.

<p align="center"><img src="figures/fig7_check_peak_stress.png" width="75%"></p>

**Figure 7. Peak stress of a short crack.** Brittle sample under a rising strain
(the thin grey start is not simulated). The horizontal lines are the stress at
which G reaches G<sub>c</sub>, from elastic solves of the same cell with a frozen
crack:

- solid: for the original notch, L = 64 (9.75);
- dashed: for the damage band at the peak, L = 77.8 (9.14); the shaded band covers
  the band length measured at φ = 0.9 to 0.1 (8.91–9.31);
- dotted grey: the infinite-plate formula (9.01), shown for information only;
- red dotted: the same simulation at half the loading rate.

**Result:** the simulated peak, 9.30, lies inside the predicted range. Before the
peak the damage spreads ahead of the notch, so the band length, not the notch
length, sets the peak. Halving the loading rate changes the peak by 0.7 %.

## 4. Brittle vs ductile crack

<p align="center"><img src="figures/fig8_crack_growth_brittle_vs_ductile.png" width="80%"></p>

**Figure 8. Crack growth at the same load** (fixed grip, G = 1.25 G<sub>c</sub>).
Speeds are measured in the shaded steady part; above 256 cells each tip begins to
feel its periodic image and slows.
**Result:**

- speed 0.59 (brittle), 0.29 (σ<sub>y</sub> = 30), 0.26 (22), 0.22 (18);
- a lower yield stress also delays the start: the σ<sub>y</sub> = 18 crack needs 11
  times longer than the brittle one to grow its first 5 cells;
- even σ<sub>y</sub> = 30, above the cohesive strength 27.7, halves the speed: the
  stress at the tip is far above the applied stress, so the tip still yields.

<p align="center"><img src="figures/fig9_plastic_wake.png" width="75%"></p>

**Figure 9. Why the ductile crack is slower: the plastic wake.** Plastic strain
across the grown crack, averaged along its length. It peaks one cell from the crack
line (0.11, 0.18, 0.21 for σ<sub>y</sub> = 30, 22, 18) and is lower at the centre,
where the material broke before it could yield further.
**Result:**

- the plastic band widens the crack profile, so each cell of new crack costs
  Γ = 1.10, 1.12 and 1.13 G<sub>c</sub> instead of 1.00;
- less energy is left to move the crack: the speed law G − Γ = ηIv (with the
  plastic work added to Γ) reproduces the speeds of Figure 8 within 1–12 %;
- grid test: with half the cell size the band keeps the same physical width,
  Γ changes by 0.4 % and the ductile-to-brittle speed ratio by 1 %
  ([details](docs/model_checks.md#grid-test)).

<p align="center"><img src="figures/fig10_stress_strain_single_grain.png" width="75%"></p>

**Figure 10. Stress–strain curves, single grain** (rising strain; the thin grey
start is not simulated).
**Result:**

- all curves share the same elastic line; the brittle sample peaks at 9.30, the
  ductile ones at 9.69–9.77 and fail 4–5 % later in strain;
- the wider damage band of Figure 9 explains most of the higher peak: scaling the
  brittle peak by √(Γ/G<sub>c</sub>) predicts +4.8 to +6.2 %, against +4.2 to +5.0 %
  simulated;
- once started, all cracks advance at the same rate per unit of applied strain:
  under a rising strain the loading rate, not the material, sets the speed.

## 5. Polycrystal

24 random grains (mean size 78 cells) with G<sub>c</sub> = 1 inside the grains and a
lower G<sub>c</sub> in diffuse boundary bands 2 cells wide.

**Fixed grip, weak boundaries** (G<sub>c</sub> = 0.05, G = 0.8 G<sub>c</sub>,
Animation 3). The load is below the grain toughness, so a crack can only follow
the boundaries.

- **Brittle:** fully along the boundaries, crosses 92 % of the width.
- **σ<sub>y</sub> = 22:** plasticity shields the tip and the crack stops after 18 %.
- **σ<sub>y</sub> = 10:** 12 % of the sample yields, the plastic work drives the
  crack, and it crosses 96 % of the width.

**Fixed grip, stronger boundaries** (G<sub>c</sub> = 0.2, G = 1.1 G<sub>c</sub>). Above
the grain toughness the brittle crack cuts through grains and jogs at the
boundaries (crosses 75 % of the width); the σ<sub>y</sub> = 22 crack stops after 16 %.

<p align="center"><img src="figures/fig11_stress_strain_polycrystal.png" width="100%"></p>

**Figure 11. Stress–strain curves, polycrystal** (rising strain; top: weak
boundaries, bottom: stronger boundaries; thin grey start not simulated).
**Result:**

- weak boundaries cut the peak to 5.94, 64 % of the single grain; each small drop is
  the crack jumping along a boundary to the next triple junction, and the plateau
  near 1.0 is a last bridge between two crack segments;
- σ<sub>y</sub> = 22 follows almost the same curve: the arrest seen at fixed grip
  only delays the next jump when the strain keeps rising;
- σ<sub>y</sub> = 10 fails first, 9 % below brittle, because the grains yield before
  the boundaries break;
- stronger boundaries: peaks 7.84 (brittle) and 8.13 (σ<sub>y</sub> = 22).

## 6. Limits

- **Two dimensions, one grain map.** Crack paths at junctions depend on the local
  geometry; a second grain map is needed before quoting path statistics.
- **Periodic cell.** Crack speeds are measured before the two tips feel each
  other's periodic images.
- **The plastic band is 1–2 cells wide.** Its width, Γ and the speed ratio are
  grid-converged, but its inner shape is only just resolved.
- **Not in these results:** moving grain boundaries, a tension–compression split
  and crystal plasticity are part of the formulation but not used here
  ([theory, Section 16](docs/theory.md#16-assumptions-and-limits)).
- **The crack speed is a model speed:** the rate constant η is not a measured
  material value, so only speed ratios (ductile/brittle) have a direct meaning.
- **Units are dimensionless:** stresses in units of the stiffness
  (C<sub>11</sub> = 10000), lengths in cells, time in units of η
  ([conversion to real units](docs/theory.md#15-real-units)).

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
