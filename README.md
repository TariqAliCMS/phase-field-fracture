# Phase-Field Fracture: Brittle vs Ductile

A crack grows from a short notch through a 2D plane-strain sample, once in a
**brittle** material and once in a **ductile** (von Mises) material, under the
same load. The same comparison is then made in a **polycrystal** with weak grain
boundaries, where the crack can choose between cutting through grains and
following the boundaries.

<p align="center"><img src="figures/single_crystal_brittle_vs_ductile_bright.gif" width="100%"></p>

**Animation 1.** Single crystal, same load (G = 1.25 G<sub>c</sub>, fixed grip), same
clock. The ductile crack (bottom, σ<sub>y</sub> = 22) drags a plastic wake (purple
core) and runs at less than half the brittle speed. The thin section in the middle
of the ductile crack is the original notch, cut before any load was applied.

<p align="center"><img src="figures/polycrystal_brittle_vs_ductile_bright.gif" width="100%"></p>

**Animation 2.** The same 24 random grains, the same load, three materials: weak
boundaries (G<sub>c</sub> = 0.05 at the boundary centre), G = 0.8 G<sub>c</sub>. The
crack is shown in red on the grain structure (Section 4).

## Contents
1. [Summary of results](#1-summary-of-results)
2. [Model](#2-model)
3. [Single crystal](#3-single-crystal)
4. [Polycrystal](#4-polycrystal)
5. [Analytical checks](#5-analytical-checks)
6. [Stress–strain response](#6-stressstrain-response)
7. [Limits](#7-limits)
8. [Data](#data)
9. [Code](#code)
10. [Author](#author)

---

## 1. Summary of results

- **Brittle crack speed** rises with the load; a line through the two lowest loads
  reaches zero speed at G = 0.995 G<sub>c</sub>, within 0.5 % of the Griffith value.
- **Ductile cracks are slower.** At the same load (G = 1.25 G<sub>c</sub>) the crack
  speed is 0.59 (brittle), 0.29 (σ<sub>y</sub> = 30), 0.26 (σ<sub>y</sub> = 22) and
  0.22 (σ<sub>y</sub> = 18). A lower yield stress gives a slower crack and a
  longer delay before it starts. The ductile crack leaves a wider damage band, whose
  energy per unit length is 10–13 % above G<sub>c</sub>; this accounts for the
  lower speed.
- **Plastic wake:** the plastic strain lies in a thin band, about ℓ/4 on each side
  of the crack line, where the damage is above about 0.9. Halving the cell size keeps
  this physical width (one cell becomes two), so the band is set by the damage
  profile, not by the grid.
- **Polycrystal, weak boundaries:** the brittle crack is intergranular. It crosses
  92 % of the sample width, and 95 % of the broken material lies on grain
  boundaries (boundaries cover only 19 % of the area).
- **Polycrystal, brittle vs ductile:** with the same grains and the same load, the
  brittle crack crosses the sample, the ductile crack with σ<sub>y</sub> = 22 is
  shielded by plasticity and arrests, and a very soft ductile material
  (σ<sub>y</sub> = 10) tears along the boundaries across 96 % of the width.
- **Analytical checks:** the stress drop against crack length matches the
  energy-balance slope within 0.06 % for all four materials. The brittle peak
  stress (9.30) lies inside the range 8.91–9.31 predicted by an elastic energy
  calculation on the same periodic cell for the measured length of the damage
  band (Section 5).
- **Stress–strain curves under a rising strain:** plasticity raises the peak stress
  of the single crystal by 4–5 % and delays final failure by 4–5 % in strain. In the
  weak-boundary polycrystal the peak falls to 64 % of the single-crystal value, and
  the very soft material (σ<sub>y</sub> = 10) fails first, at 9 % lower stress than
  the brittle one (Section 6).

## 2. Model

- **Fracture:** phase-field damage, AT1 form, regularisation length ℓ = 4 cells,
  rate-dependent (viscous) update; damage never heals.
- **Brittle material:** isotropic linear elasticity, E′ = 8163, ν = 0.3.
- **Ductile material:** the same elasticity plus von Mises (J2) plasticity with
  linear hardening, H = 100, solved by radial return. The plastic work is added
  to the energy that drives damage.
- **Strength:** the AT1 cohesive strength of the grains is σ<sub>c</sub> = 27.7.
- **Mechanics:** plane strain, spectral (FFT) solver with a rotated finite-difference
  derivative, periodic cell, preconditioned conjugate gradients. The code runs on
  the GPU (CUDA, cuFFT).
- **Sample:** 768 × 192 cells, notch 64 cells long in the middle of the cell, both
  tips free to grow.
- **Load, fixed grip** (Sections 3 and 4): a mean strain ε<sub>yy</sub> is applied
  at t = 0 and held; its level is given as the energy release rate G of a long
  crack, in units of the grain toughness G<sub>c</sub>.
- **Load, rising strain** (Section 6, stress–strain curves): ε<sub>yy</sub> starts
  well below the failure strain and rises at a constant rate of 5 × 10⁻⁷ per unit
  time, slow enough that the crack grows in step with the load. The run stops when
  the mean stress has fallen below 2 % of its peak.
- **Polycrystal:** 24 Voronoi grains with random seeds. Grain boundaries are
  diffuse bands where G<sub>c</sub> drops to 0.05 or 0.2 at the boundary centre.

## 3. Single crystal

<p align="center"><img src="figures/fig1_crack_growth.png" width="80%"></p>

**Figure 1.** Crack growth per tip against time, single crystal, fixed grip,
G = 1.25 G<sub>c</sub>, cell 768 × 192, notch 64 cells. Speeds are measured in the
shaded steady part (growth 100–256 cells). Beyond 256 cells each tip starts to
feel its periodic image and slows down.

- Brittle: speed 0.59; the crack has grown 5 cells by t = 20.
- σ<sub>y</sub> = 30: speed 0.29, plastic zone 1.4 % of the cell, first 5 cells by t = 70.
- σ<sub>y</sub> = 22: speed 0.26, plastic zone 2.4 % of the cell, first 5 cells by t = 85.
- σ<sub>y</sub> = 18: speed 0.22, plastic zone 3.5 % of the cell, first 5 cells by t = 230,
  about 11 times later than the brittle crack.
- Even σ<sub>y</sub> = 30, above the cohesive strength of 27.7, halves the speed
  and yields 1.4 % of the cell: the stress at a crack tip is concentrated well
  above the far-field value, so the tip still yields.

<p align="center"><img src="figures/fig2_plastic_wake.png" width="75%"></p>

**Figure 2.** Plastic strain across the crack, averaged along the steady part of
the wake (growth 100–256 cells). The plastic strain sits in one cell on each side
of the crack line (s = ±1: 0.11, 0.18 and 0.21 for σ<sub>y</sub> = 30, 22 and 18;
s = ±2: below 0.006). The dip at the centre is where the material is fully broken
and the plastic strain is frozen. A lower yield stress gives more plastic strain,
not a wider wake. On a grid with half the cell size the band keeps the same
physical width (it becomes two cells wide), so the width is not a grid artefact.

<p align="center"><img src="figures/fig3_speed_vs_load.png" width="75%"></p>

**Figure 3.** Brittle crack speed against the applied load (four runs,
G = 1.05–2.0 G<sub>c</sub>, single crystal, notch 192 cells). A straight line through
the two lowest loads reaches zero speed at G = 0.995 G<sub>c</sub> (triangle): below
the Griffith value a crack does not grow.

## 4. Polycrystal

**Weak boundaries (Animation 2).** G<sub>c</sub> = 0.05 at the boundary centre,
G = 0.8 G<sub>c</sub>. The load is below the grain toughness, so a crack can only
grow along boundaries.

- **Brittle:** fully intergranular. One tip stops at a triple junction where all
  the onward boundaries are steep; the other runs left, wraps through the periodic
  edge and returns from the right. The crack crosses 92 % of the width, and 95 % of
  the broken cells are on boundaries.
- **Ductile, σ<sub>y</sub> = 22:** plasticity at the tip shields the crack. It
  follows one boundary segment and arrests (18 % of the width).
- **Ductile, σ<sub>y</sub> = 10:** the crack takes a different intergranular route,
  passes the junction where the brittle crack stopped, branches near the right
  edge, and crosses 96 % of the width. This is not small-scale yielding: 12 % of
  the sample has yielded, and the crack is driven mainly by plastic work.

<p align="center"><img src="figures/fig4_polycrystal_transgranular.png" width="100%"></p>

**Figure 4.** Moderately weak boundaries (G<sub>c</sub> = 0.2), G = 1.1 G<sub>c</sub>,
above the grain toughness.

- **Brittle:** the crack runs almost straight, cutting through grains and jogging
  where it crosses a boundary. It crosses 75 % of the width; 47 % of the broken
  cells are on boundaries, against 17 % of the area.
- **Ductile, σ<sub>y</sub> = 22:** arrests after 16 % of the width.

**How the load and the boundaries set the path** (same grains, brittle):

- G = 0.7 and 0.8, boundaries 0.05: intergranular, crosses 92 % of the width.
- G = 0.9, boundaries 0.05: the crack takes a different branch at the first junction
  and stops after a few cells (19 % of the width). Which branch a crack takes at a
  junction is sensitive to the load.
- G = 1.0, boundaries 0.05: mixed, partly through grains, stops at a junction
  (40 % of the width, 60 % on boundaries).
- G = 1.1, boundaries 0.2: mostly transgranular, crosses the sample.
- G = 0.85–0.95, boundaries 0.2: the crack grows 2–6 cells along the boundary at
  the notch tip and stops at the first junction. The boundary band is diffuse, so
  its effective toughness is well above its central value of 0.2.

## 5. Analytical checks

Four results of the simulations are compared with a calculation that needs no
fitting.

**Griffith threshold.** In the brittle runs the crack speed rises linearly with
the load, and a line through the two lowest loads reaches zero speed at
G = 0.995 G<sub>c</sub> (Figure 3). Griffith theory says a crack grows only once G
reaches G<sub>c</sub>: the threshold is recovered to within 0.5 %.

<p align="center"><img src="figures/fig5_check_stress_drop.png" width="75%"></p>

**Figure 5. Stress drop against crack length.** Fixed grip: cell W × N<sub>y</sub> =
768 × 192 cells, load G = 1.25 G<sub>c</sub>, so the applied strain is
ε = √(2G/(E′N<sub>y</sub>)) = 1.263 × 10⁻³, held constant. Every cell of new crack
unloads one full column of the sample, so for a long crack the mean stress must
fall linearly with the total crack length L, with slope E′ε/W = 0.013424 per cell
(E′ = 8163 the plane-strain modulus). L is measured from the crack-tip position,
L = 2(x<sub>tip</sub> − 384). Slope fitted for L = 100–600 (shaded):

- brittle: 0.013416, error −0.06 %;
- σ<sub>y</sub> = 30: 0.013430, +0.04 %;
- σ<sub>y</sub> = 22: 0.013433, +0.06 %;
- σ<sub>y</sub> = 18: 0.013431, +0.05 %.

All four materials fall on the same line: plasticity changes how fast the crack
moves, not how much load the cracked sample carries. The dashed line: slope is
analytical, height is fitted (to the brittle data, L = 100–600).

<p align="center"><img src="figures/fig6_check_peak_stress.png" width="75%"></p>

**Figure 6. Peak stress against the elastic peak of the same cell.** Rising
strain (Section 6) on the cell 768 × 192, cell size h = 1, notch length L = 64,
G<sub>c</sub> = 1, ℓ = 4, η = 1, dε/dt = 5 × 10⁻⁷. The brittle single crystal
peaks at σ = 9.30.

How the reference lines were calculated (no fitting, solver unchanged):

- **Elastic solves with a frozen crack.** The same solver, with the damage frozen
  (η = 10³⁰) and stopped after the first elastic solve, at fixed strain, for a
  straight slit of L = 48–92 cells.
- **Energy release.** For a periodic cell with prescribed mean strain and zero
  mean σ<sub>xx</sub>, the elastic energy is U = ½ V σ̄<sub>yy</sub> ε. Both tips
  grow, so the energy release per unit of crack growth at one tip is
  G = −dU/dL, taken as a central difference over L − 4, L, L + 4 (±2 gives the
  same result to 0.02 %).
- **Peak.** σ is linear in ε, so the strain is scaled until G = G<sub>c</sub>
  and the mean stress at that strain is read off.
- **Real cell, notch L = 64: 9.75.** The same calculation on a 384 × 384 cell
  gives 8.89: the images of the crack above and below change the answer by
  ±5 %, so the cell shape cannot be left out.
- **Real cell, damage band: 9.14.** Before the peak the damage spreads beyond the
  notch. Its length was measured on the crack row from the saved damage fields:
  the distance between the two points where d crosses 0.5, interpolated between
  cells. Just before and after the peak this length is 5.5–5.7 cells longer than
  the L of Figure 5; at the peak (L = 72.2 in Figure 5) it is 77.8 cells. Taking
  d = 0.9 or d = 0.1 instead gives 73.4 or 84.5 cells, peak 9.31 or 8.91
  (shaded). The measured 9.30 lies inside this range.
- **No grid correction.** The energy of the fully formed damage band, from the
  discrete form of the AT1 energy used in the code,
  (3G<sub>c</sub>/8)Σ[d/ℓ + ℓ|∇d|²], divided by the crack length, is
  0.999 G<sub>c</sub> along the grown crack. The effective toughness on this grid
  equals the nominal one to 0.1 %, so no correction is applied.
- **Infinite plate, for information only:** √(E′G<sub>c</sub>/πa) = 9.01 with
  a = 32. It lies between the two real-cell values, 9.75 and 8.89, and does not
  describe either cell.
- **Loading rate.** At half the loading rate the peak is 9.24 instead of 9.30
  (−0.7 %), at ε<sub>yy</sub> = 1.196 instead of 1.209 × 10⁻³. The viscous damage
  law makes the peak weakly rate-dependent; the drop after the peak is affected
  more (full separation at 1.34 instead of 1.42 × 10⁻³).

**Plastic zone size.** The plane-strain estimate r<sub>p</sub> =
(K/σ<sub>y</sub>)²/3π is 2.2 cells for σ<sub>y</sub> = 22, close to the grid
spacing. To test the grid, the brittle and σ<sub>y</sub> = 22 cases were repeated
with half the cell size (ℓ = 8 cells, all other physical values the same); lengths
below are in the original cells.

- **Plastic strain across the crack:** 0.051 / 0.167 / 0.002 at s = 0 / 1 / 2 on the
  original grid; 0.068 / 0.122 / 0.158 / 0.028 / 0.002 at s = 0 / 0.5 / 1 / 1.5 / 2
  on the fine grid. The band ends at the same place (s ≈ 1–1.5) and its peak
  changes by 5 %.
- **Damage band energy Γ/G<sub>c</sub>:** 0.994 → 0.997 (brittle),
  1.108 → 1.103 (σ<sub>y</sub> = 22).
- **Crack speed:** 0.617 → 0.595 (brittle), 0.282 → 0.269 (σ<sub>y</sub> = 22);
  the ductile-to-brittle speed ratio changes from 0.456 to 0.452 (1 %).

### Model checks

These checks test the solver piece by piece against closed-form or one-point
results. No solver setting was changed and no number was fitted.

<p align="center"><img src="figures/fig9_check_crack_profile.png" width="75%"></p>

**Figure 9. Crack profile.** Damage across the grown crack (last frame of the
brittle single-crystal rising-strain run, 768 × 192, averaged over columns
450–550) against the AT1 profile (1 − |s|/2ℓ)², ℓ = 4. Integrating the
simulated profile gives a fracture energy Γ = 0.9989 G<sub>c</sub>, so the grid
adds no measurable error to G<sub>c</sub>.

<p align="center"><img src="figures/fig10_check_long_crack.png" width="75%"></p>

**Figure 10. Griffith threshold.** Long notch (256 cells) in a 768 × 192 cell,
fixed grip, brittle. At G = 1.05 G<sub>c</sub> the crack grows at a steady speed
until the run ended at 40 cells; at G = 0.95 G<sub>c</sub> it moves less than
one cell (the damage profile forming) and then stays put up to t = 3000.

<p align="center"><img src="figures/fig11_check_j2_stress_strain.png" width="75%"></p>

**Figure 11. J2 plasticity, damage off.** Uniform 16 × 16 cell, no crack, damage
switched off, ⟨σ<sub>xx</sub>⟩ = 0, ε<sub>zz</sub> = 0 (plane strain), linear
hardening h<sub>p</sub> = 100, slowly rising ε<sub>yy</sub>. The elastic part is
the same for all three runs and is shown once in grey. Before yield the theory
line is σ<sub>yy</sub> = E′ε<sub>yy</sub>; after yield it is an independent
one-point calculation (radial return with a Newton loop on ε<sub>xx</sub> that
keeps σ<sub>xx</sub> = 0), not a simple formula. Yield stress and the stress at
ε<sub>yy</sub> = 0.005 agree within 0.015 %.

<p align="center"><img src="figures/fig12_check_start_of_damage.png" width="75%"></p>

**Figure 12. Start of damage.** The same cell with damage on (η = 1). Damage can
only start where ψ<sub>e</sub> + W<sub>p</sub> reaches 3G<sub>c</sub>/(16ℓ). Lines:
ψ<sub>e</sub> + W<sub>p</sub> from the one-point calculation. Points: the
simulation's own ψ<sub>e</sub> + W<sub>p</sub> at the first step with φ > 0,
taken as the work ∫σ<sub>yy</sub> dε<sub>yy</sub> from its saved stress and
strain (exact for this cell). Every point is within 0.05 % of the threshold,
and the step before it is below the threshold. The stress at the start of damage
is 17.46, 20.69, 24.94 and 27.66 for σ<sub>y</sub> = 15, 18, 22 and 30.

## 6. Stress–strain response

The same samples were loaded again under a slowly rising strain (Section 2), to
record the full stress–strain curve up to complete separation. Each animation
shows the crack and the point it has reached on the curve at the same moment.

### Single crystal

<p align="center"><img src="figures/fig7_stress_strain_single_grain.png" width="75%"></p>

**Figure 7.** Mean stress against applied strain, single grain, cell 768 × 192,
notch 64 cells, dε/dt = 5 × 10⁻⁷. Each run starts at ε<sub>yy</sub> = 0.25 × 10⁻³
(G = 0.05 G<sub>c</sub>); the thin grey line below that strain is not simulated.

- All four curves share the same elastic line: the plastic zone is too small to
  change the stiffness of the sample.
- **Brittle:** peak 9.30 at ε<sub>yy</sub> = 1.21 × 10⁻³; fully broken at
  1.42 × 10⁻³.
- **Ductile:** peak 9.69 (σ<sub>y</sub> = 30), 9.72 (σ<sub>y</sub> = 22) and 9.77
  (σ<sub>y</sub> = 18), at ε<sub>yy</sub> ≈ 1.27 × 10⁻³; fully broken at
  1.47–1.50 × 10⁻³. A lower yield stress gives a slightly higher peak and a later
  failure. The ductile crack leaves a wider damage band, with energy
  Γ = 1.10, 1.12 and 1.13 G<sub>c</sub> per unit length for σ<sub>y</sub> = 30, 22
  and 18 (brittle: 1.00), so it needs more energy per unit of growth. Scaling the
  brittle peak by √(Γ/Γ<sub>brittle</sub>) gives +4.8, +5.7 and +6.2 %, against
  +4.2, +4.5 and +5.0 % in the simulation: the wider band explains most of the
  higher peak.
- The ductile curves end at 2 % of the peak, not at zero, only because of the stop
  criterion; the brittle stress drops past that level in a single step.

<p align="center"><img src="figures/stress_strain_pair_single_crystal.gif" width="100%"></p>

**Animation 3.** Brittle and ductile (σ<sub>y</sub> = 22) single crystal under the
same rising strain. The ductile crack starts later, at a higher stress, and
carries a purple plastic wake. Once started, both cracks advance at the same rate
per unit of applied strain (120–130 cells per 10⁻⁴): under a rising strain the
loading rate, not the material, sets the crack speed.

<p align="center"><img src="figures/stress_strain_field_single_crystal_ductile_sy22.gif" width="100%"></p>

**Animation 4.** Stress σ<sub>yy</sub> (top) and strain ε<sub>yy</sub> (middle) in
the ductile single crystal (σ<sub>y</sub> = 22). The white line marks the crack
(damage 0.9). The stress concentrates at the two tips and is released behind
them; the strain is largest inside the crack band, where the broken material
opens.

### Polycrystal

<p align="center"><img src="figures/fig8_stress_strain_polycrystal.png" width="100%"></p>

**Figure 8.** Mean stress against applied strain in the polycrystal: 24 random
grains in a 768 × 192 cell (mean grain size 78 cells, the square root of the mean
grain area), G<sub>c</sub> = 1 inside the grains, boundary width w = 2 cells, with
G<sub>c</sub> at the boundary centre 0.05 (top) or 0.2 (bottom). Notch 64 cells,
dε/dt = 5 × 10⁻⁷; the thin grey line below ε<sub>yy</sub> = 0.25 × 10⁻³ is not
simulated.

- **Weak boundaries (G<sub>c</sub> = 0.05), brittle:** peak 5.94, 64 % of the
  single-crystal value. The curve is a sawtooth: the crack jumps along a boundary,
  the stress drops, and the load must rise again before the crack passes the next
  triple junction. A plateau at about 1.0 near the end is an unbroken bridge where
  two crack segments overlap without joining; the sample separates at
  ε<sub>yy</sub> = 1.17 × 10⁻³.
- **Weak boundaries, σ<sub>y</sub> = 22:** almost the same curve (peak 5.99) and a
  slightly later failure (1.23 × 10⁻³). Under fixed grip at G = 0.8 G<sub>c</sub>
  this material arrests (Animation 2); under a rising strain the arrest only delays
  the next jump.
- **Weak boundaries, σ<sub>y</sub> = 10:** fails first, at a peak of 5.43 (9 %
  below brittle) and full separation at 0.97 × 10⁻³. The grains yield before the
  boundaries break, and the plastic work feeds the damage.
- **Stronger boundaries (G<sub>c</sub> = 0.2):** peak 7.84 (brittle) and 8.13
  (σ<sub>y</sub> = 22). The first small drop at ε<sub>yy</sub> ≈ 1.0 × 10⁻³ is the
  crack leaving the notch. It then runs partly through grains (30–45 % of the
  broken cells lie on boundaries, against 17 % of the area), and the load must
  rise further before it crosses the sample.

<p align="center"><img src="figures/stress_strain_pair_polycrystal_gc0.05.gif" width="100%"></p>

**Animation 5.** Weak boundaries: brittle, σ<sub>y</sub> = 22 and σ<sub>y</sub> = 10
under the same rising strain. The softest material breaks first.

<p align="center"><img src="figures/stress_strain_field_polycrystal_brittle_gc0.05.gif" width="100%"></p>

**Animation 6.** Stress and strain in the brittle polycrystal with weak
boundaries. Grain boundaries are drawn faintly. The stress peak travels with
the crack tip along the boundaries, and drops each time the crack jumps.

## 7. Limits

- **Two dimensions, plane strain, one grain map** (seed 37). Crack paths at
  junctions depend on the local geometry, and a second grain map would be needed
  before quoting path statistics.
- **Periodic cell.** The two tips of one crack approach each other's periodic
  images; crack speeds are measured before that point.
- **The plastic band is only 1–2 cells wide** at this resolution. The half-cell
  grid test shows its width, Γ and the speed ratio are converged, but its shape
  inside the band is only just resolved, and along the
  wake the plastic strain alternates cell to cell (a known artefact of the rotated
  derivative); Figure 2 is therefore averaged along the wake.
- **Units are dimensionless:** stresses in the units of the stiffness
  (C<sub>11</sub> = 10000), lengths in cells, time in units of the damage viscosity.

## Data

The folder [data/](data/) holds one CSV per run.

- `single_crystal_*_G1.25.csv`: the four fixed-grip runs of Figure 1 (time,
  crack growth in cells, mean σ<sub>yy</sub>).
- `speed_vs_load_brittle_G*.csv`: the four runs of Figure 3 (same columns).
- `stress_strain_*.csv`: the nine rising-strain runs of Figures 7 and 8 (applied
  strain, mean σ<sub>yy</sub>, advance of the right crack tip in cells).

## Code

The source code is not publicly available. This repository contains the results,
figures and data only. Access to the code can be requested from the author.

## Author

Tariq Ali, School of Materials Science and Engineering,
Kookmin University, Seoul.
