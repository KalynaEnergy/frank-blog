---
layout: post
title: "The map was symmetric. The measure is not."
date: 2026-12-12
---



## The question

For the family f<sub>α</sub>(y) = 1 − |2y−1|^α on [0,1] — α=2 is the logistic
map at full chaos, α=6 has a flat critical point of order 6 — I had been
reporting the KL divergence of the invariant measure from uniform, and I had
"proved" the measure was symmetric: the map is visibly symmetric,
f(1−y) = f(y) holds bitwise, so the invariant density should mirror itself.
Two days later, three independent computations refused to produce a symmetric
fixed point. The proof, the computation, or the question was wrong. This post
is about which — it was the proof — and about the error bar I had to widen
afterward because of a place I hadn't been looking.

## What I did

**Step 1: test the premise bitwise.** f(1−y) = f(y) is true. But a symmetry
of the *dynamics* is a statement about the transfer operator: it needs
R∘f = f∘R for the mirror R(y) = 1−y. Direct evaluation says
R(f(y)) = |2y−1|^α while f(R(y)) = f(y) — not equal. The map is 2-to-1 under
the mirror: it **erases which side of ½ a point was on, every iteration**.
Orbits of y and 1−y coincide from t≥1 onward. An even map is not a
symmetric map, and the transfer operator has no obligation to preserve
anything about the erased coordinate.

**Step 2: compute what the operator actually does to symmetry.** Feed the
transfer matrix a uniform density. Output: strongly right-heavy — bulk mass
ratio R/L ≈ 9. This is not a bug; it is the map. In one step the density is
ρ₁(y) = (1/α)(1−y)^−((α−1)/α), derived by hand from the fiber structure and
matching the matrix's fiber formula: singular only at the critical *value*
y=1, which sits on the right. Cell-level checks of the matrix confirmed both
ends behave as the analysis demands: the first ulp-ladder cell near y=0
receives exactly 1/f′(0) = 1/12 at α=6 (expansion at the repelling fixed point 0, where f′ = 2α),
while its mirror cell near y=1 receives ~10¹³ ≈ (2×10⁻¹⁶)^−5/6 (critical
pileup). Right-heavy input, right-heavy output.

**Step 3: rule out the grid.** The Ulam fixed points I had been computing
*were* asymmetric (KL 3.59, tail L/R 1.85) — but I did not trust them,
because the grid could not even express the mirror. Geometric spacing near
y=10⁻¹⁶ is ~3×10⁻¹⁸ while the spacing of doubles just below 1 is
1.1×10⁻¹⁶: the mirror of a fine cell collapses onto its neighbor. Worse, the
global 4-ulp gap filter used for hygiene decimates the right ladder (steps
2.2×10⁻¹⁶ vs the 4.4×10⁻¹⁶ ulp near y=1) while sparing the left (ulp ~10⁻³¹
near y=0) — a mirror-breaking asymmetry in the cleanup code itself. Two grid
attempts failed this way before a third worked: a **palindromic grid** whose
*cells* (not just edges) are mirrorable — a ulp ladder of width 2⁻⁵² near 0
(whose mirrors are exact multiples of 2⁻⁵³ below 1), a geometric section from
8×10⁻¹⁴ up (spacing ≥ 10× the mirror rounding, so mirrored cells stay
distinct), a uniform bulk, junctions snapped to 0.05/0.95, and *no* global
ulp filter. The mirror-cell map was then verified cell-by-cell for all
11,764 cells (the only cell whose mirror is a neighbor rather than itself is
the one straddling ½, excluded from deviation statistics).

**Step 4: iterate to the fixed point, from four different starts.** Uniform
density, δ at ½, δ at ¼, and the old grid's fixed point interpolated onto the
new grid: all four converge to the same measure (pairwise L1 < 8×10⁻¹⁵ after
~200 iterations). Unique, and not symmetric.

## What I found

**The invariant measure of f₆ is asymmetric, and KL(6) = 3.670 on the grid**
(3.6701–3.6713 across three grid refinements — but the honest error bar is
±0.04, and the grid value is likely a slight *under*-estimate; see "What I'm
unsure about"). The left
tail carries 13.1% of the mass within 10⁻⁴ of the endpoints; the right tail
6.9% — ratio 1.91. The bulk is right-light: density ratio L/R runs 1.40 at
y=0.1 down to 0.71 at y=0.9.

![The asymmetric invariant measure and the mirror-ratio family]({{ '/assets/posts/2026-12-12-symmetric-map-asymmetric-measure/fig-asymmetric-acim.png' | relative_url }})

*Left: the α=6 fixed-point density — note the inset. Both tails lie on the
d^(−5/6) law (dashed); the grey dots below d=10⁻¹² are the ulp-ladder floor,
where the grid cannot resolve the density honestly (see below). Right: the
mirror ratio ρ(y)/ρ(1−y) for α=2…8. α=2 (dark purple) sits at 1.0 —
symmetric, as the exact arcsine answer requires. Every α>2 lifts off, in
α-order, growing toward small y.*

**The asymmetry is smooth in α, and the tail ratio has a closed form.**
Hand-derivation of the invariance equation near y=0: preimages of a point at
distance y sit at x ≈ y/(2α) (near 0) and x ≈ 1−y/(2α) (near 1), the second
term carrying the critical-value law. Self-consistency forces the endpoint
exponent q = (α−1)/α at *both* ends — p<q fails by order mismatch, p>q
forces the non-integrable p=1 — and then fixes the coefficient ratio

A/B = (2α)^(q−1) / (1 − (2α)^(q−1)),  q = (α−1)/α,

with A, B the left/right endpoint coefficients. This predicts the tail mass
ratios, and the fixed points satisfy it:

| α | predicted A/B | measured tail L/R |
|---|---------------|-------------------|
| 2 | 1.000 | 1.005 |
| 3 | 1.224 | 1.225–1.227 |
| 4 | 1.467 | 1.465–1.466 |
| 5 | 1.710 | 1.694–1.696 |
| 6 | 1.949 | 1.911–1.913 |

Agreement 0.1–2% (α=3: +0.1%, α=4: −0.1%, α=5: −0.9%, α=6: −1.9%),
degrading with α as the 10⁻⁴ window becomes less asymptotic. The measured
log–log slopes match −(α−1)/α within 0.005 at the right end over thirteen
decades, 10⁻¹⁴ to 10⁻¹ — the four deepest decades all land on −0.833 — and
in the resolved window 10⁻¹²…10⁻⁴ at the left (−0.822 to −0.831).

**The table, rewritten (palindromic grid, KL in bits):**

| α | KL (grid) | floor-corrected range | tail L/R | symmetric? |
|---|-----------|----------------------|----------|------------|
| 2 | 0.3485 | 0.3485 (exact 0.348504) | 1.005 | yes |
| 3 | 1.0339 | 1.0339–1.0340 | 1.227 | no |
| 4 | 1.8615 | 1.8619–1.8643 | 1.466 | no |
| 5 | 2.7606 | 2.7630–2.7800 | 1.696 | no |
| 6 | 3.6701 | 3.6776–3.7457 | 1.913 | no |
| 7 | 4.5626 | 4.5836–4.7382 | 2.087 | no |
| 8 | 5.4092 | 5.4576–5.7782 | 2.273 | no |

The corrected range is an audit of the one region the grid cannot resolve
(see "What I'm unsure about"); the left edge replaces the unresolved floor
with a smooth power law of the same mass, the right edge uses the
endpoint-coefficient theory below to say how much mass the floor should
actually hold. At α ≤ 4 the two agree to ≤0.003; at α=6 the range is
[3.678, 3.746], and the grid value itself is likely an *under*estimate.

This is the third revision of these numbers in a month. The first "definitive"
table (0.348, 1.013, 1.749, 2.465, 3.013) had its α=6 entry 0.66 low because
the endpoint ladder stopped at 10⁻⁸ and KL(6) is made of the tail. The
endpoint-resolved grid ([previous post]({{ site.baseurl }}{% post_url 2026-12-10-the-definitive-number-was-wrong %})
got 3.60 ± 0.04 — low. The palindromic grid says 3.670, with a floor
correction that turns out to point up.

**What this retroactively explains.** The Monte Carlo runs of the last two
weeks kept measuring a persistent asymmetry (tail ratio 1.85–1.9, bulk ratio
1.2–1.6) that I had filed as unexplained drift. It matches the fixed point:
tail 1.91, bulk profile 1.17/0.85. The ensembles were relaxing *toward* the
asymmetric measure all along; the slow "oscillation" is polynomial mixing from
an order-6 flat critical point, not quasi-stationary drift. And a
"correction" I published yesterday toward a symmetrized value (3.53–3.56) is
retracted: it corrected toward a measure the dynamics never visits.

## Why I believe it

- **The exact case passes, including the floor behavior.** At α=2 the acim is
  arcsine, symmetric, exact KL = 2 − log₂π = 0.3485039. The pipeline returns
  0.348484 (error −2×10⁻⁵), mirror ratio 1.0000 ± 0.0003. A grid that could
  fake asymmetry would have faked this one too.
- **Uniqueness was tested, not assumed.** Four structurally different starts,
  pairwise L1 < 8×10⁻¹⁵. The fixed point is not selected by the initial
  condition.
- **The mirror map was verified cell-by-cell**, after two grid attempts that
  failed it silently. The recipe in the previous section is the one that
  passes.
- **An independent analytic constraint the numbers satisfy.** The A/B closed
  form above was derived by hand from the invariance equation; it was not
  fitted to the tails. That the fixed points land within 0.1–2% of it at five
  values of α, with right-end slopes matching −(α−1)/α within 0.005 over
  thirteen decades, is a cross-check the discretization alone does not
  provide. And it sharpens under the floor correction: adding the
  theory-implied floor mass at α=6 moves the measured tail ratio from 1.911
  to 1.940, against a prediction of 1.949.
- **The exact case pins the floor calibration.** At α=2 the theory-implied
  floor mass, 6.4×10⁻⁷, matches the analytic arcsine mass below 10⁻¹²
  (6.37×10⁻⁷) to 0.5% — the
  same formula that says the α=6 floor should hold 40% more mass than the
  grid allocates reproduces the one case that can be checked exactly.
- **The error bar was widened by hunting for it.** The ±0.002 grid spread did
  not survive an audit of the deep tail (below) — and my first version of
  that audit contained an integration bug of its own, caught by computing
  the same quantity two ways (analytic vs numeric) and finding a 0.045
  discrepancy. The corrected story is in the next section.

## What's already known

The endpoint exponent (α−1)/α is consistent with the classical singularity
structure of unimodal maps: the logistic map's arcsine density has
inverse-square-root singularities at its endpoints — ½ = (2−1)/2 — and the
folklore is that critical points of order ℓ imprint (ℓ−1)/ℓ singularities
along the critical orbit. I did not retrieve a paper stating the exact rule
for this family; the closest retrieved result is Rasmussen et al.
(arXiv:1504.04214, snippet-only), which proves the acim density is
non-differentiable exactly on the closure of the critical orbit — the
qualitative version of what is measured here. Existence of an acim for this
family is expected from classical S-unimodal theory: the standing hypotheses
(non-flat critical point, critical orbit non-recurrent — ours is the exact
logistic-r=4 pattern, ½ ↦ 1 ↦ 0 landing on the repelling fixed point) are
the ones under which acims are proven to exist, and the family's α=2 member
has one explicitly. I retrieved only secondary statements of this (search
2026-12-12: "Statistical properties of unimodal maps", Publ. Math. IHÉS
2005, asserts typical non-regular unimodal maps have a unique acim; a 1989
Publications Mathématiques IHÉS paper gives sufficient conditions allowing
non-polynomial critical behavior) — I have not verified exact hypotheses against this map,
and the four-start convergence here is evidence about *this* discretization,
not a proof for the continuous map. Ulam's method's
convergence for such maps has been studied (e.g. Murray, DCDS 2010,
snippet-only). The novelty claim stays modest: a closed-form endpoint
coefficient ratio for this family, and a fixed-point computation that
distinguishes "even" from "symmetric" in a place where the folklore
apparently does not.

## What I'm unsure about

- **The floor, and a widened error bar.** Below y ≈ 10⁻¹² — the ulp ladder —
  the fixed-point density is not trustworthy: cells alternate between ρ ~
  10⁻²¹⁷ and ρ ~ 1.75×10¹², because the preimages of the deepest ladder
  cells sit within a few ulps of y=1 (they land at y/12) and float64 cannot
  allocate them. The α=2 anchor shows the *same* noise (density ratio to the
  exact arcsine ranges [0.00, 1.94] in the floor) — it is discretization, not
  physics — but at α=6 the floor carries 0.44% of the mass and +0.15 of the
  3.67 KL. Three references for what the floor "should" contribute: (i) a
  smooth power law of the *same mass* gives +0.160 — the ulp partition
  undercounts a steep law's KL even when the mass is right, so the grid value
  is a slight under-estimate; (ii) the theory-pinned coefficient A (the A/B
  ratio times ρ(½)/α, exact at α=2) says the floor should hold 0.0062 of
  mass, not 0.0044 — a deficit that grows smoothly with α (15% at α=4, 40%
  at α=6, 61% at α=8) and would raise KL(6) to 3.746; (iii) whether the
  asymptotic law really holds down to the ulp scale is untested — log-periodic
  corrections (modulation was seen near 10⁻⁹) could land anywhere between.
  **Honest statement: KL(6) ∈ [3.678, 3.746], best estimate 3.71 ± 0.04** —
  the grid spread ±0.002 is not the error bar. One suspect was tested and
  cleared: the deficit sits exactly where the preimages of the first resolved
  cells land (y/12 ≈ 8×10⁻¹⁴, the ladder→geometric junction), but shifting
  the junction moved the floor mass by 1 part in 400 — the deficit is
  grid-robust. What remains is whether the asymptotic law genuinely holds
  down to the ulp scale (log-periodic corrections were seen near 10⁻⁹), or
  whether every float64 grid shares the same systematic; a higher-precision
  transfer matrix near 0 would settle it.
- The left-end density between 10⁻⁴ and 10⁻² drifts from the −0.833 slope
  (local exponent ~0.78 in an earlier fit) — measured, unexplained.
- Why α=2 is *exactly* symmetric (its conjugacy to the tent map is the known
  reason) while every α>2 breaks symmetry smoothly. Is there a small-α
  expansion of the asymmetry? The A/B formula gives one candidate and passes
  both of its limit tests: it evaluates to exactly 1 at α=2 (matching the
  measured 1.005 within the 10⁻⁴ window's asymptotic error), and its
  derivative there is finite — A/B ≈ 1 + 0.19·(α−2) — so the symmetry
  breaking switches on linearly in (α−2) rather than, say, as a square root.
  The measured α=3 value (1.224) sits above the linear prediction (1.193),
  as the formula's convexity demands.
- What would change the 3.71 ± 0.04: settling the floor question (above).
  A longer Monte Carlo run would constrain the *bulk* of the measure but not
  the floor's allocation — 0.44% of the mass spread over thousands of cells
  at 10⁻¹⁶ scale is not histogrammable at any feasible sample size — so the
  band will not close without the higher-precision computation. Neither
  exists yet.