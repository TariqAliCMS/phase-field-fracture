# Model checks in detail

This page gives the set-up, the method and all numbers behind Figures 1–7 and the
grid test of the [main page](../README.md). The theory they test is on the
[theory page](theory.md). No model setting was changed and no number was fitted,
except where a fitted quantity is named below.

## Contents
- [Figure 1: plasticity alone](#figure-1-plasticity-alone)
- [Figure 2: start of damage](#figure-2-start-of-damage)
- [Figure 3: crack profile](#figure-3-crack-profile)
- [Figure 4: Griffith threshold](#figure-4-griffith-threshold)
- [Figure 5: crack speed against load](#figure-5-crack-speed-against-load)
- [Figure 6: energy balance](#figure-6-energy-balance)
- [Figure 7: peak stress of a short crack](#figure-7-peak-stress-of-a-short-crack)
- [Grid test](#grid-test)
- [Plastic zone size](#plastic-zone-size)

---

## Figure 1: plasticity alone

- **Set-up:** uniform 16 × 16 cell, no crack, damage switched off,
  ⟨σ<sub>xx</sub>⟩ = 0, ε<sub>zz</sub> = 0 (plane strain), H = 100, slowly rising
  ε<sub>yy</sub>; σ<sub>y</sub> = 15, 18 and 22.
- **Reference:** before yield σ<sub>yy</sub> = E′ε<sub>yy</sub>. After yield there
  is no simple formula, because σ<sub>xx</sub> = 0 and ε<sub>zz</sub> = 0 must both
  hold while the plastic strain grows; the reference is an independent one-point
  calculation of the same plasticity law that enforces both conditions.
- **Yield stress:** errors −0.014, +0.010 and +0.012 %.
- **Stress at ε<sub>yy</sub> = 0.005:** errors −0.002, −0.006 and +0.006 %.
- **A single strain step** of the full model against the one-point calculation, in
  tension and in shear: plastic strain, von Mises stress, elastic energy and plastic
  work all agree within 0.001 %.

## Figure 2: start of damage

- **Set-up:** the same cell with damage on (η = 1), σ<sub>y</sub> = 15, 18, 22 and 30
  (σ<sub>y</sub> = 30 also serves as the brittle case, since it starts to damage
  before it yields).
- **Prediction:** damage can start only where ψ<sub>e</sub> + W<sub>p</sub> reaches
  3G<sub>c</sub>/(16ℓ) = 0.046875.
- **Measured:** the simulation's own ψ<sub>e</sub> + W<sub>p</sub> at the first step
  with φ > 0, taken as the work ∫σ<sub>yy</sub> dε<sub>yy</sub> from its saved stress
  and strain (exact for a uniform cell): 0.046882, 0.046898, 0.046899 and 0.046888,
  that is +0.014 to +0.052 % above the threshold. At the step before, every value is
  below the threshold.
- **Strain at the start of damage:** within 0.04 % of the prediction.
- **Stress at the start of damage:** 17.455, 20.692, 24.939 and 27.664 against the
  predicted 17.46, 20.70, 24.94 and 27.67 (errors −0.006 to −0.037 %).

## Figure 3: crack profile

- **Set-up:** last frame of the brittle single-crystal rising-strain run
  (768 × 192), damage averaged over columns 450–550 of the grown crack.
- **Prediction:** φ = (1 − |s|/2ℓ)², ℓ = 4.
- **Measured:** the profile follows the prediction point by point, and its energy
  per unit length, (3G<sub>c</sub>/8)Σ[φ/ℓ + ℓ|∇φ|²], is Γ = 0.9989 G<sub>c</sub>.
  The grid therefore changes the toughness by 0.1 %, and no grid correction of
  G<sub>c</sub> is applied anywhere.

## Figure 4: Griffith threshold

- **Set-up:** long notch (256 cells) in a 768 × 192 cell, fixed grip, brittle, at
  G = 1.05 and 0.95 G<sub>c</sub>.
- **G = 1.05 G<sub>c</sub>:** steady growth until the run ended at 40 cells per tip.
- **G = 0.95 G<sub>c</sub>:** the crack moves less than one cell while its damage
  profile forms, then stays put up to t = 3000.

## Figure 5: crack speed against load

- **Set-up:** brittle single crystal, notch 192 cells, fixed grip, four loads.
- **Steady speeds:** 0.127, 0.591, 1.128 and 2.155 cells per unit time at
  G = 1.05, 1.25, 1.5 and 2.0 G<sub>c</sub> (slope of crack growth against time after
  20 cells of growth).
- **Zero-speed load:** a straight line through the two lowest loads reaches zero at
  G = 0.9953 G<sub>c</sub>. Only the two lowest loads are used, because the speed law
  is linear only near the threshold.

## Figure 6: energy balance

- **Set-up:** cell W × N<sub>y</sub> = 768 × 192, G = 1.25 G<sub>c</sub>, so the
  applied strain is ε = √(2G/(E′N<sub>y</sub>)) = 1.263 × 10⁻³, held constant.
- **Prediction:** every cell of new crack unloads one full column of the sample, so
  for a long crack the mean stress falls linearly with the total crack length L, with
  slope E′ε/W = 0.013424 per cell.
- **Measured:** L = 2(x<sub>tip</sub> − 384) from the crack-tip position; slope fitted
  for L = 100–600:
  - brittle 0.013416 (−0.06 %);
  - σ<sub>y</sub> = 30: 0.013430 (+0.04 %);
  - σ<sub>y</sub> = 22: 0.013433 (+0.06 %);
  - σ<sub>y</sub> = 18: 0.013431 (+0.05 %).
- **Fitted quantity:** only the height of the dashed line in the figure (matched to
  the brittle data); its slope is the prediction.

## Figure 7: peak stress of a short crack

- **Set-up:** brittle single crystal, 768 × 192, notch 64 cells, G<sub>c</sub> = 1,
  ℓ = 4, η = 1, rising strain at dε/dt = 5 × 10⁻⁷. Each run starts at
  ε<sub>yy</sub> = 0.25 × 10⁻³; the thin grey line below that strain is not simulated.
- **Simulated peak:** 9.30 at ε<sub>yy</sub> = 1.209 × 10⁻³.

How the reference lines were calculated:

1. **Elastic solves with a frozen crack:** the same model with the damage held fixed
   (elastic solve only), at fixed strain, for a straight slit of L = 48–92 cells.
2. **Energy release:** for a periodic cell with prescribed mean strain and zero mean
   σ<sub>xx</sub>, the elastic energy is U = ½Vσ̄<sub>yy</sub>ε. Both tips grow, so the
   energy release per unit growth of one tip is G = −dU/dL, taken as a central
   difference over L − 4, L, L + 4 (±2 gives the same result to 0.02 %).
3. **Peak:** σ is linear in ε, so the strain is scaled until G = G<sub>c</sub> and the
   mean stress at that strain is read off.

Results:

- **Original notch, L = 64:** 9.75. The same calculation on a 384 × 384 cell gives
  8.89: the images of the crack above and below change the answer by ±5 %, so the
  cell shape cannot be left out.
- **Damage band at the peak:** before the peak the damage spreads beyond the notch.
  Its length, measured on the crack row as the distance between the two points where
  φ = 0.5, is 77.8 cells at the peak, which gives 9.14. Measuring at φ = 0.9 or 0.1
  instead gives 73.4 or 84.5 cells and peaks of 9.31 or 8.91 (the shaded band). The
  simulated 9.30 lies inside this range.
- **Infinite plate, for information only:** √(E′G<sub>c</sub>/πa) = 9.01 with a = 32.
  It lies between the two real-cell values and describes neither cell.
- **Loading rate:** at half the rate the peak is 9.24 instead of 9.30 (−0.7 %), at
  ε<sub>yy</sub> = 1.196 instead of 1.209 × 10⁻³. The drop after the peak is affected
  more (full separation at 1.34 instead of 1.42 × 10⁻³), because the damage law is
  viscous.

## Grid test

The brittle and σ<sub>y</sub> = 22 cases were run on a small cell (384 × 96, notch
32, ℓ = 4) and repeated as the same physical problem with half the cell size
(768 × 192, notch 64, ℓ = 8, G<sub>c</sub> = 2 in fine-cell units). Both use the same
E′, σ<sub>y</sub>, H, η and strain. Lengths below are in coarse cells (fine values
divided by 2).

- **Brittle crack profile φ:** 0.995, 0.762, 0.560, 0.390, 0.250 at s = 0–4
  (coarse) against 0.997, 0.765, 0.563, 0.392, 0.252 (fine).
- **Plastic strain across the crack, σ<sub>y</sub> = 22:** 0.051 / 0.167 / 0.002 at
  s = 0 / 1 / 2 (coarse); 0.068 / 0.122 / 0.158 / 0.028 / 0.002 at
  s = 0 / 0.5 / 1 / 1.5 / 2 (fine). The band ends at the same place (s ≈ 1–1.5), so its
  width is set by the damage profile, not by the grid; its peak changes by 5 %.
- **Γ/G<sub>c</sub>:** 0.994 → 0.997 (brittle), 1.108 → 1.103 (σ<sub>y</sub> = 22).
- **Crack speed:** 0.617 → 0.595 (brittle, −3.5 %), 0.282 → 0.269
  (σ<sub>y</sub> = 22, −4.5 %); the ductile-to-brittle ratio changes from 0.456 to
  0.452 (−1 %).

## Plastic zone size

The plane-strain estimate r<sub>p</sub> = (K/σ<sub>y</sub>)²/3π is 2.2 cells for
σ<sub>y</sub> = 22, close to the cell size. In the simulations the plastic band is
1–2 cells wide on each side of the crack line; the grid test above shows that its
width, Γ and the speed ratio are converged, while its inner shape is only just
resolved. Along the wake the plastic strain alternates from cell to cell (a numerical
artefact), so Figure 9 is averaged along the wake.
