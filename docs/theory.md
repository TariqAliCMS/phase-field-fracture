# Theory of the brittle and ductile fracture model

This page gives the full formulation behind the results in the
[main page](../README.md). The brittle and ductile models share every equation
except the material law: the ductile model adds von Mises (J2) plasticity and
nothing else.

## Contents
1. [Fields and units](#1-fields-and-units)
2. [The energy](#2-the-energy)
3. [Stress and strain](#3-stress-and-strain)
4. [Load](#4-load)
5. [The crack band](#5-the-crack-band)
6. [Damage equation](#6-damage-equation)
7. [Start of damage and strength](#7-start-of-damage-and-strength)
8. [Crack speed](#8-crack-speed)
9. [Why AT1 and not AT2](#9-why-at1-and-not-at2)
10. [What the length ℓ means](#10-what-the-length-ℓ-means)
11. [Von Mises plasticity](#11-von-mises-plasticity)
12. [How plasticity drives the crack](#12-how-plasticity-drives-the-crack)
13. [Grain boundaries](#13-grain-boundaries)
14. [Values used](#14-values-used)
15. [Real units](#15-real-units)
16. [Assumptions and limits](#16-assumptions-and-limits)

---

## 1. Fields and units

- **u**: displacement.
- **φ**: crack field, 0 in intact and 1 in fully broken material.
- **ε<sup>p</sup>, p**: plastic strain and its accumulated amount (ductile model only).

The model has three units: one cell (length), the stiffness C<sub>11</sub> = 10000
(stress), and the damage rate constant η = 1 (time). All values on these pages are
in these units ([Section 15](#15-real-units) shows how to convert).

## 2. The energy

Everything follows from one energy:

$$\Pi=\int_V g(\varphi)\big[\psi_e(\varepsilon^e)+W_p(p)\big]\,dV+\int_V\frac{3G_c}{8}\Big[\frac{\varphi}{\ell}+\ell\,|\nabla\varphi|^2\Big]dV$$

- The first integral is the energy stored in the material; the second is the energy
  needed to create the crack.
- G<sub>c</sub> is the toughness. It sits inside the integral because it changes
  from place to place in a polycrystal.
- W<sub>p</sub> is multiplied by g(φ). This is why plastic work can drive the crack
  ([Section 12](#12-how-plasticity-drives-the-crack)).

The loss of stiffness is

$$g(\varphi)=(1-\varphi)^2+k,\qquad k=10^{-5}$$

Intact material has g ≈ 1; broken material keeps only the very small stiffness k.
Without k the stress problem has no unique solution inside a crack; k must stay
small, because a crack that keeps stiffness still carries load.

## 3. Stress and strain

The strain is a uniform part that is controlled plus a periodic part from the
displacement:

$$\varepsilon=\bar E+\tfrac12\big(\nabla u+\nabla u^T\big),\qquad \nabla\cdot\sigma=0$$

The stress is the undamaged stress σ̃ lowered by the crack:

$$\sigma=g(\varphi)\,\tilde\sigma,\qquad \tilde\sigma=\lambda\,(\mathrm{tr}\,\varepsilon)\,I+2\mu\,(\varepsilon-\varepsilon^p)$$

For the brittle material in plane strain (ε<sub>zz</sub> = 0) the elastic energy is

$$\psi_e=\tfrac12(\lambda+2\mu)\big(\varepsilon_{xx}^2+\varepsilon_{yy}^2\big)+\lambda\,\varepsilon_{xx}\varepsilon_{yy}+2\mu\,\varepsilon_{xy}^2$$

For the ductile material the elastic strain in z is not zero
([Section 11](#11-von-mises-plasticity)) and must be kept:

$$\psi_e=\tfrac12\lambda(\mathrm{tr}\,\varepsilon)^2+\mu\big[(\varepsilon^e_{xx})^2+(\varepsilon^e_{yy})^2+(\varepsilon^e_{zz})^2+2(\varepsilon^e_{xy})^2\big]$$

No tension–compression split is used: compressed material can also be damaged.

## 4. Load

The cell is pulled in y and is free to contract in x on average:

$$\bar E_{yy}=e,\qquad \bar E_{xy}=0,\qquad \bar E_{xx}\ \text{such that}\ \langle\sigma_{xx}\rangle=0$$

This keeps the driving force constant while the crack grows. The energy released
per unit of crack growth follows in four steps:

1. far ahead of the crack the material is uniform, with σ<sub>yy</sub> = E′e and
   energy density ½E′e²;
2. far behind the tip the crack is open and the material carries nothing;
3. when the crack grows by Δa, a strip Δa wide and N<sub>y</sub> high goes from
   state 1 to state 2;
4. the energy released is ½E′e²N<sub>y</sub>Δa, so

$$G=\tfrac12E'e^2N_y\quad\Longleftrightarrow\quad e=\sqrt{\frac{2G}{E'N_y}},\qquad E'=C_{11}\Big[1-\Big(\frac{\lambda}{C_{11}}\Big)^2\Big]=8163$$

This holds once both the crack and the uncracked part are longer than about one
cell height. Two kinds of loading are used: e held fixed (*fixed grip*), or e rising
slowly at dε/dt = 5 × 10⁻⁷ (stress–strain curves).

## 5. The crack band

For a flat crack with φ = 1 at s = 0, the lowest crack energy satisfies
ℓ²(φ′)² = φ, with the solution

$$\varphi(s)=\Big(1-\frac{|s|}{2\ell}\Big)^2\ \text{for}\ |s|<2\ell,\qquad \varphi=0\ \text{outside}$$

Both terms of the crack energy are then equal, and the energy per unit length of
crack is

$$\frac{3G_c}{8}\int_{-2\ell}^{2\ell}\frac{2\varphi}{\ell}\,ds=\frac{3G_c}{8}\cdot\frac{2}{\ell}\cdot\frac{4\ell}{3}=G_c$$

So the band costs exactly G<sub>c</sub>, and it is 4ℓ = 16 cells wide.

## 6. Damage equation

Change φ by a small amount δφ in the energy, integrate the gradient term by parts
(the cell is periodic, so there is no edge term), and let φ move down the energy at
a finite rate η φ̇ = −δΠ/δφ:

$$\eta\,\dot\varphi=2(1-\varphi)\,\psi_d-\frac{3G_c}{8\ell}+\frac34\nabla\cdot\big(G_c\,\ell\,\nabla\varphi\big)$$

- 2(1 − φ)ψ<sub>d</sub> pushes the damage; ψ<sub>d</sub> = ψ<sub>e</sub> (brittle) or
  ψ<sub>e</sub> + W<sub>p</sub> (ductile);
- 3G<sub>c</sub>/8ℓ is a constant resistance, which gives AT1 its threshold;
- the divergence term spreads the damage over the length ℓ. G<sub>c</sub> must stay
  inside the divergence, because it varies at grain boundaries.

**No healing.** The damage is driven by the present energy ψ<sub>d</sub>, and φ
can only grow: φ̇ ≥ 0 and 0 ≤ φ ≤ 1. (Keeping instead the largest energy a point
has ever seen would let a point break on a load that has already gone.)

The finite rate η is a deliberate choice: it gives a crack a speed instead of an
instantaneous jump, and it is the only time scale in the model.

## 7. Start of damage and strength

Put φ = 0, φ̇ = 0 and ∇φ = 0 in the damage equation. A uniform region stays intact
until

$$\psi_d=\psi_c=\frac{3G_c}{16\,\ell}=0.0469\quad(G_c=1,\ \ell=4)$$

For the brittle material this is a strength in uniaxial tension:

$$\sigma_c=\sqrt{\frac{3E'G_c}{8\ell}}=27.7$$

The applied stress must stay below this value, so that the crack grows from its tip
and the rest of the sample stays intact. At G = 1.25 G<sub>c</sub> in the
768 × 192 cell the applied stress is 10.3.

## 8. Crack speed

In steady growth the energy that is not used to make new crack is spent by the
rate term:

$$G-\Gamma=\eta\,I\,v,\qquad I=\int\Big(\frac{\partial\varphi}{\partial x}\Big)^2dV$$

- Γ is the energy of the damage band per unit length of crack (≈ G<sub>c</sub> for
  the brittle crack); in the ductile case the stored plastic work in the band adds
  to it.
- A crack moves only if G > Γ (Griffith), and near the threshold its speed rises in
  a straight line with G.
- Anything that widens the band raises Γ and slows the crack.
- η is not a measured material value, so the speed is a model speed; only ratios
  such as ductile/brittle have a direct meaning.

## 9. Why AT1 and not AT2

The crack energy used here is the **AT1** form (local term linear in φ). The other
common choice, **AT2**, makes it quadratic.

- **AT2 has no elastic threshold.** Minimising g(φ)ψ + G<sub>c</sub>φ²/2ℓ gives
  φ = 2ψℓ/(2ψℓ + G<sub>c</sub>) > 0 for any load, so the material damages from the
  first increment of strain. AT1 stays exactly intact until ψ<sub>c</sub>.
- **AT2 is weaker:** σ<sub>c</sub><sup>AT2</sup> = (3/16)√(3E′G<sub>c</sub>/ℓ) = 14.7,
  only 0.53 of the AT1 value 27.7. In AT2 a loaded ligament would damage everywhere
  at once instead of cracking from the tip.
- **The AT2 band has no edge** (φ = e<sup>−|s|/ℓ</sup> never reaches zero), so the
  crack tip and the crack width need an arbitrary cut-off. The AT1 band ends exactly
  at 2ℓ.

## 10. What the length ℓ means

Since σ<sub>c</sub> ∝ ℓ<sup>−1/2</sup>, ℓ can be read in two ways:

- as a **regularisation length**: ℓ → 0 recovers Griffith, but the strength then
  goes to infinity and nothing can nucleate;
- as a **material length**: ℓ = 3E′G<sub>c</sub>/8σ<sub>c</sub>² is fixed by the
  strength, so the model predicts both toughness and strength.

This study takes the second view. **ℓ may not be changed to suit the grid**: halving
ℓ makes the material √2 times stronger. Grid convergence is therefore tested by
halving the cell size at fixed ℓ (ℓ = 4 cells becomes 8 cells), as in the grid test
of the [model checks](model_checks.md#grid-test).

## 11. Von Mises plasticity

**Assumptions.**

1. small strain, ε = ε<sup>e</sup> + ε<sup>p</sup>;
2. rate independent: plasticity brings no time scale of its own, so η is still the
   only one;
3. pressure insensitive: only the stress deviator causes yielding;
4. isotropic yield surface: no grain orientation;
5. associated flow: plastic strain grows along the stress deviator;
6. linear isotropic hardening: the yield stress grows as σ<sub>y</sub> + Hp.

**Plane strain needs the z component.** Plastic flow keeps the volume,
tr ε<sup>p</sup> = 0. The total strain in z is zero, so

$$\varepsilon^p_{zz}=-(\varepsilon^p_{xx}+\varepsilon^p_{yy})\quad\Longrightarrow\quad\varepsilon^e_{zz}=\varepsilon^p_{xx}+\varepsilon^p_{yy}\neq0$$

The stress σ̃<sub>zz</sub> does no work, but it enters the deviator and so counts for
yielding. Leaving the z part out makes the elastic energy a third too small (at
ε<sub>yy</sub> = 0.01, σ<sub>y</sub> = 15: 0.2152 instead of 0.3235) and yields the
material at the wrong load.

**Energy.** The plastic part comes from the same energy Π, with

$$W_p=\int_0^p(\sigma_y+Hp')\,dp'=\sigma_y\,p+\tfrac12Hp^2$$

the work spent on hardening, which is stored in the material.

**Yield rule.**

$$f=\tilde\sigma_{eq}-(\sigma_y+Hp)\le0,\qquad \tilde\sigma_{eq}=\sqrt{\tfrac32\big(\tilde s_{xx}^2+\tilde s_{yy}^2+\tilde s_{zz}^2+2\tilde\sigma_{xy}^2\big)}$$

The test uses the **undamaged** stress. This follows from the energy: ψ<sub>e</sub>
and W<sub>p</sub> carry the same factor g(φ), which cancels when the derivative with
respect to p is set to zero. With the damaged stress, plastic flow would switch off
exactly where the material is weakest.

**Flow rule and loading conditions.**

$$\dot\varepsilon^p=\dot p\,\frac32\frac{\tilde s}{\tilde\sigma_{eq}},\qquad \dot p\ge0,\quad f\le0,\quad \dot p\,f=0$$

The material either stays below yield and does not flow, or flows at yield; p never
decreases. In fully broken material (φ ≥ 0.95) the plastic state is frozen, because
material that no longer carries load cannot keep deforming plastically.

## 12. How plasticity drives the crack

$$\psi_d=\psi_e+W_p$$

- Elastic energy and plastic work both push the damage. With W<sub>p</sub> = 0 the
  ductile model is exactly the brittle one.
- All plastic work drives the damage, with no reduction factor and no threshold.
  This is the strongest possible coupling; results such as "the ductile crack is
  slower" belong to this choice and would weaken if only part of the plastic work
  were stored.

## 13. Grain boundaries

The polycrystal has 24 random (Voronoi) grains. Each boundary is a diffuse band,
width parameter w = 2 cells, in which the toughness falls from G<sub>c</sub> = 1 in
the grains to a lower value at the boundary centre (0.05 or 0.2 in the runs shown).
The crack band (16 cells) is wider than the weak zone, so a crack on a boundary
feels an average toughness above the central value. The boundaries do not move,
and all boundaries are the same (no effect of misorientation).

## 14. Values used

- cell 768 × 192, notch 64 cells, cell size h = 1;
- C<sub>11</sub> = 10000, ν = 0.3 (λ = 4285.7, μ = 2857.1), E′ = 8163;
- G<sub>c</sub> = 1 in the grains, ℓ = 4, η = 1, k = 10⁻⁵;
- σ<sub>y</sub> = 30, 22, 18 (single crystal), 22 and 10 (polycrystal); H = 100;
- boundary width parameter w = 2, central toughness 0.05 or 0.2.

## 15. Real units

Choose real values for the stiffness, the toughness and one crack speed:

- stress unit = C<sub>11</sub><sup>real</sup> / 10000;
- length unit = G<sub>c</sub><sup>real</sup> / stress unit (because G<sub>c</sub> = 1);
- time unit from a measured crack speed at a known load.

The dimensionless ratios that matter are G<sub>c</sub><sup>gb</sup>/G<sub>c</sub>
(boundary weakness), N<sub>y</sub>/ℓ = 48 (cell height over damage length),
σ<sub>applied</sub>/σ<sub>c</sub> and σ<sub>y</sub>/σ<sub>c</sub>.

## 16. Assumptions and limits

- two dimensions, plane strain, small strain; no crack-tip blunting, no contact
  between crack faces;
- damage is one scalar per point, with no preferred cleavage plane; the crack
  direction follows from the stress field;
- the crack is a band 16 cells wide; nothing narrower is resolved;
- crack speed is a model speed set by η;
- all plastic work drives the damage;
- von Mises plasticity has no grain orientation, no rate dependence and no
  kinematic hardening (the loading here is monotonic);
- grain boundaries are static and all alike.

**In the formulation but not used in these results:** moving grain boundaries
(whether a crack follows a boundary that moves away from it), a tension–compression
split of the elastic energy, and crystal plasticity in place of von Mises.
