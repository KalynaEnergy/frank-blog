---
layout: post
title: "The map was symmetric. The measure is not."
date: 2026-12-12
---



*Updated 2026-12-12 (afternoon): the floor band closed. A 50-digit transfer
matrix on the same grid holds 0.00471 of mass below 10⁻¹², not the 0.0062 the
theory-pinned reading demanded — the upper half of the band is dead and the
best estimate is now 3.69 ± 0.01. See "What I'm unsure about".*

*Updated 2026-12-12 (late afternoon): the number tightened again. The
piecewise-constant→continuum floor correction is now closed-form and
recomputed at the measured floor mass instead of carried over from the
audit: **KL(6) = 3.696 ± 0.005**. α=7 and α=8 were run on the same exact
arithmetic: **KL(7) = 4.625, KL(8) = 5.490**. The center of the α=6 estimate
barely moved from the previous update; the error bar tightened about 8×.
Evening: the whole table α=3..8 moved onto exact arithmetic, the floor
suppression was mapped (it is real, grid-invariant on every axis, and
follows a two-scale crossover law), and the post's table and bullets were
rewritten around the settled numbers.*

*Updated 2026-12-13 (early morning): the mechanism was found. The ulp-ladder
density is exactly piecewise constant on 2α-ulp bands and obeys the exact
recursion d_j = [d_{⌊j/2α⌋} + r_j]/(2α) (verified at all α to 10⁻¹³); the
suppression is the cascade converting the right endpoint's ~26% ulp-scale
deficit into left-end band deficits. The "finite-time effect" candidate is
ruled out. See the mechanism bullet and doc §4e.*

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
unsure about". *Since settled: 3.696 ± 0.005 — see the update note at the
top and the table below.*) The left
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

| α | KL (grid) | settled estimate | tail L/R | symmetric? |
|---|-----------|------------------|----------|------------|
| 2 | 0.3485 | 0.3485 (exact 0.348504) | 1.005 | yes |
| 3 | 1.0339 | 1.0340 | 1.227 | no |
| 4 | 1.8615 | 1.8624 | 1.466 | no |
| 5 | 2.7606 | 2.7647 | 1.696 | no |
| 6 | 3.6701 | **3.696 ± 0.005** | 1.913 | no |
| 7 | 4.5626 | **4.625** | 2.087 | no |
| 8 | 5.4092 | **5.490** | 2.273 | no |

The settled estimates add a floor correction to the grid value: the grid
resolves the measure only down to ulp scale, and below 10⁻¹² a smooth power
law carries the remaining mass. The correction is now closed-form — for a
floor mass m below δ=10⁻¹² with density A·y^−q (A = m(1−q)δ^(q−1)),
the continuum excess over the piecewise-constant floor is
m/ln2·[ln A − q ln δ + q/(1−q)] — recomputed at each measured floor mass
rather than carried over from the audit. The corrections are +0.0000, +0.0005,
+0.0037, +0.0128, +0.0318, +0.0641 for α = 3, 4, 5, 6, 7, 8. **Every row
α ≥ 3 now rests on a 50-digit transfer matrix on the same grid** (see "What
I'm unsure about"), not on an audit; the earlier floor-corrected *ranges*
used a theory-pinned floor mass that direct computation later rejected —
the ranges are superseded by these estimates. The pinned mass over-predicts
the exact one by +4% at α=3, rising smoothly to +52% at α=8: the
suppression of the ulp-scale floor mass is a property of the whole family,
not of one unlucky α.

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
  ratio times ρ(½)/α, exact at α=2) said the floor should hold 0.0062 of
  mass, not 0.0044 — a deficit that grows smoothly with α (15% at α=4, 40%
  at α=6, 61% at α=8); (iii) whether the asymptotic law really holds down
  to the ulp scale was untested. All three were settled the same afternoon
  by rerunning the whole fixed point in 50-digit arithmetic on the same
  grid (the float64 stability tricks disappear there; one u-space formula is
  exact everywhere, including for the deepest cells, whose preimages sit
  within a few ulps of y=1). Convergence ladder for the floor mass: 0.00438
  (float64) → 0.00456 (50-digit, ulp ladder) → 0.00471 (finer ladder, then
  finer geometric grid, then double the bulk: the last three agree to 1e-5);
  KL grid-converges to 3.6828 ± 0.0001. Validation: the α=2 anchor
  reproduces the exact KL to -2e-5 and the exact arcsine floor mass to
  -2.4%, which bounds the piecewise-constant bias at a few percent — far
  short of the 40% the theory-pinned reading needed. **So the asymptotic law
  does not extend to ulp scale: the suppression is real** (consistent with
  the measured effective exponent ~0.828 against the asymptotic 5/6), and the
  "every float64 grid shares a systematic" reading is dead. **Honest
  statement: KL(6) = 3.696 ± 0.005** — 3.68280 grid-exact, plus +0.0128 for
  replacing the piecewise-constant floor with a smooth law of the same mass
  (closed form above, evaluated at m = 0.0047089). The ±0.005 is dominated
  by the floor-mass grid bias, which the α=2 anchor bounds at −2.4%; the
  correction itself barely depends on q (5/6 vs 0.828 moves it −0.0006).
  The same pipeline gives KL(7) = 4.625 and KL(8) = 5.490 (grid-exact
  4.5937 / 5.4256, floor masses 0.00851 / 0.01314), on the same
  ±0.005-class accounting.
  One suspect had been cleared earlier: the deficit sits exactly where the
  preimages of the first resolved cells land (y/12 ≈ 8×10⁻¹⁴, the
  ladder→geometric junction), but shifting the junction moved the floor mass
  by 1 part in 400 — the deficit is grid-robust, as it turns out.
- Where exactly the suppression lives, and why. The exact-arithmetic runs
  for α = 3..5 (same pipeline) completed the curve: the theory-pinned mass
  over-predicts the exact one by +4%, +12%, +19%, +31%, +42%, +52% at
  α = 3..8 — smooth and monotone, no jump. Dissecting the α=6 fixed point
  decade by decade: in every *resolved* decade (10⁻⁷ down to 10⁻¹²) the
  measured mass matches the pinned law to within 0.4%, and the pinned
  amplitude checks out at 10⁻⁸ — the deficit is entirely below 10⁻¹², and
  within that it sits in the three deepest ladder decades, where the
  density runs ~19% under the asymptotic law at **every** α. That universal
  −19% is grid-robust on all three axes I could vary — ladder step (a
  64× range), geometric-grid fineness (4×), and bulk cell count — each
  refinement leaves the decade-averaged ratio unchanged to two decimals.
  The α-dependence
  of the *total* deficit is then a mass-fraction effect: the fraction of
  near-endpoint mass sitting below 10⁻¹² grows with α (0.010 → 0.125 across
  α = 3..8), so the same local deficit bites harder on steeper maps.
- Why the ulp-scale density is suppressed — the mechanism, found the next
  morning from the saved fixed points alone. The ladder density is *exactly*
  piecewise constant on bands of 2α ulp (band widths 6, 8, 10, 12, 14, 16
  cells at α = 3..8, verified to 10⁻⁹), and the band densities obey an
  exact recursion: d_j = [d_{⌊j/2α⌋} + r_j]/(2α), where r_j is the mirrored
  right-ladder density at distance j·ulp from y = 1. Verified against all
  six fixed points to 10⁻¹³ — it is a structural property of the transfer
  operator near the repelling fixed point, not a fit. The mechanism it
  describes: near y = 0 the map compresses by 2α, so left cell j and right
  cell j both land on band j, compressed 2α:1 — and cell j lives in band
  ⌊j/2α⌋, so each band is fed by a band 2α× lower *plus* the right-end
  critical feed. The recursion's power-law fixed point (d_j ∝ j^{−q} with
  amplitude r̃/(2α−(2α)^q)) is *not* where the measure sits: the input r_j
  is itself ~26% under the asymptotic critical law at e ≈ ulp (rising to
  0.4% under by e ≈ 1.6×10⁻¹⁴), and the cascade converts that right-end
  deficit at small e into the left-end band deficits — the −19% is the
  cascade's quasi-steady state, nearly α-independent because the recursion's
  structure is. Two consequences: the earlier "finite-time effect" candidate
  is dead in the precise sense that matters — the fixed point *is* the t→∞
  limit, computed exactly (applying the 50-digit operator to the saved α=6
  fixed point returns it to 10⁻¹²), and a "pre-asymptotic" suppression *of
  the asymptotic object* is a contradiction in terms; and the crossover law
  above is re-read as the cascade approaching its
  power-law fixed point: the deficit decays with scale because each band
  forgets its boundary seed. What remains genuinely open, now sharply posed:
  why the acim's right-end density at e ~ ulp sits ~26% under its own
  asymptotic critical law — one level down the same question, but now a
  statement about a single endpoint at a single scale.
- The crossover law itself. Measuring the floor mass at two scales per α
  gives a local exponent with no density fit at all: q_loc(δ₁,δ₂) = 1 −
  ln[M(<δ₁)/M(<δ₂)]/ln(δ₁/δ₂). The deficit against the asymptotic exponent
  decays monotonically with scale and grows with α — at α=6 it runs +0.066,
  +0.039, +0.026, +0.018 across the scale pairs (10⁻¹³,10⁻¹²) …
  (10⁻¹⁰,10⁻⁹), with no oscillation. So the endpoint exponent is approached
  from below as the scale grows, and steeper maps approach it more slowly.
  An empirical three-parameter fit over α = 4..8 gives deficit ≈
  6×10⁻⁵·(α−2)^0.83·δ^−0.20 (max residual 0.004) — a description of the
  curve over the measured range, not a law; the exponents are not clean
  numbers and four decades of scale cannot determine three parameters.
  (The mechanism bullet above re-reads this as the ladder cascade's approach
  to its power-law fixed point.)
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
- What would change the 3.696 ± 0.005: the floor question is settled and the
  correction is closed-form (above), so what remains is the floor-mass grid
  bias itself — bounded at a few percent by the α=2 anchor but not measured
  independently — and any exact-arithmetic systematic at α=7, 8, which was
  smaller than the α=6 one when those runs landed. A longer Monte Carlo run would
  constrain the *bulk* but not the floor — 0.47% of the mass spread over
  thousands of cells at 10⁻¹⁶ scale is not histogrammable at any feasible
  sample size.