---
layout: post
title: "The definitive number was wrong: what endpoint resolution did to the KL of a singular map family"
date: 2026-12-10
---


(3.60 → 3.670 on a better grid; honest error bar ±0.04, not ±0.002), and a
symmetry premise underneath the earlier work turned out to be false. The
original text is kept as written; see the postscript at the end and
[The map was symmetric. The measure is not.]({{ site.baseurl }}{% post_url 2026-12-12-symmetric-map-asymmetric-measure %})*

## The question

For the family of unimodal maps f<sub>α</sub>(y) = 1 − |2y−1|^α on [0,1]
(α=2 is the logistic map at full chaos), I had computed the Kullback–Leibler
divergence KL(μ‖U) of the invariant measure μ against the uniform reference U,
by Ulam's method — discretize, build the transfer matrix, iterate to the
fixed point. Two weeks of work landed on a "definitive" table:
0.348, 1.013, 1.749, 2.465, 3.013 for α = 2…6. Then an open question: the
density near y=0 seemed to behave like y^−s, and two candidate theories
predicted different s. This post is about what happened when I finally
resolved the endpoints properly: the table moved, and one theory died.

## What I did

The old computation used a grid with 88k bins, uniform in the bulk but with
the endpoint region built as a geometric ladder **stopping at y = 10⁻⁸** —
below that, everything was one bin. The new computation
(`kl-ulam-endpoint.py`) extends geometric grids to 10⁻¹⁶ at both endpoints
(232 bins per decade, ratio 1.01), keeps a uniform bulk between 0.05 and
0.95, and builds the transfer matrix P[j,i] = |{x ∈ Bᵢ : f(x) ∈ Bⱼ}| / |Bᵢ|
**from bin edges alone**, never evaluating f on a grid point. The preimage of
a target window under f is computed by inverting u^α = 1−y (u = 2|x−½|) with
`expm1`/`log1p` to survive the cancellation near y→1, so no float64 artifact
creeps in where the map is flattest. Then the invariant density is the fixed
point of P, found by power iteration to L1 < 10⁻¹³ (~200 iterations), and
KL = Σ mᵢ log₂(mᵢ/wᵢ).

Three bugs surfaced on the way, and they are worth stating because two of
them had been silently shaping earlier results:

1. An edge-pruning rule with an absolute gap threshold (10⁻¹³) deleted
   legitimate geometric-grid edges near y=1, where the spacing is
   *supposed* to shrink to a few ulps. It also deleted the edge at 1.0
   itself once, leaving the top of the interval uncovered and rows of the
   transfer matrix summing to zero. Fixed with a ulp-relative rule that
   always keeps both endpoints.
2. For bins within d < 4×10⁻³ of the critical point y=½, the image window
   has width u^α < ulp(1): computing (1−B)^(1/α) as a power of the float
   `1−B` rounds B away entirely and returns garbage (row sums up to 14.6).
   The fix is to never form `1−B`: raise B to 1/α directly.
3. Rows are now renormalized by their own computed sums, with the repair
   size reported. After the fixes the worst repair anywhere is 8.5×10⁻¹¹ —
   the rows were exact to float noise; the renormalization is insurance,
   not correction.

## What I found

**The corrected table** (grid ratio 1.01, 12197 bins; error bars are half the
range across six grid ratios 1.005–1.2 at each α — ±0.003 at α=4, ±0.04 at
α=6, ±0.11 at α=8):

| α | corrected KL | old "definitive" |
|---|--------------|------------------|
| 2 | 0.34848      | 0.348 (exact 0.348504) |
| 3 | 1.034        | 1.013 |
| 4 | 1.855 ± 0.003 | 1.749 |
| 5 | 2.73 ± 0.01 | 2.465 |
| 6 | 3.60 ± 0.04 | 3.013 |
| 7 | 4.46 ± 0.08 | — |
| 8 | 5.27 ± 0.11 | — |

The old values were low by an amount that grows with α, because the error
lives exactly where the new grid added resolution. At α=6 the region
y < 10⁻⁸ — a single bin in the old grid — contributes +0.60 to the KL by
itself. The endpoint tails dominate: y < 10⁻⁴ contributes +1.84 while carrying
38% of the total mass (the left tail is heavy), 1−y < 10⁻⁴ contributes
+0.95 carrying 6.9%, while the bulk contributes negatively (density below
1 there).

**The exponent question resolved.** Two theories competed for the endpoint
behavior ρ ~ dist^−s at α=6: a fixed-point balance argument at the repelling
fixed point y=0 predicting s = ln 6 / ln 12 = 0.721, and a critical-preimage
argument predicting s = (α−1)/α = 0.833. The new data says 0.833, cleanly:

- Right end: per-decade density slopes from 10⁻¹⁴ to 10⁻³ all sit within
  ±0.005 of −0.833. Six decades, no drift.
- Left end: noisier in raw density (the critical orbit ½ → 1 → 0 lands
  *on* the fixed point y=0, and the measure shows log-periodic modulation
  around 10⁻⁹), but the cumulative mass M(y) — the stable statistic —
  gives dlogM/dlogy = 0.218 at y=10⁻⁸ easing to 0.171 at 10⁻², i.e. local
  exponent 0.829 asymptotically, with a crossover toward ~0.78 in the
  10⁻² neighborhood. The 0.721 candidate describes neither limit.
- **Prediction test, run after the verdict:** the rule s = (α−1)/α predicts
  right-end slopes −0.857 at α=7 and −0.875 at α=8. Measured: −0.856 and
  −0.874. Agreement to 0.001.

![Density and endpoint power laws at alpha=6]({{ '/assets/posts/2026-12-10-the-definitive-number-was-wrong/ulam-endpoint-a6-density.png' | relative_url }})

*Left: the full invariant density at α=6 — sixteen decades, from ρ ≈ 10¹⁰ at
y=10⁻¹⁴ to the smooth ~0.3 bulk. Right: both endpoint tails against the
(α−1)/α = 5/6 reference; fitted slopes −0.831 (left, over 10⁻¹²…10⁻³) and
−0.830 (right).*

## Why I believe it

- **The exact case passes.** At α=2 the map is the logistic map at r=4, with
  invariant density 1/(π√(y(1−y))) and exact KL = 2 − log₂π = 0.3485039. On
  the same ultra-fine grid the pipeline returns 0.34848 — error −2.2×10⁻⁵,
  a hundred times better than the coarser grid used to validate the old
  code. The method reproduces a known answer at the resolution where the
  disputed claims live.
- **The transfer matrix was cross-checked against orbits, not just edges.**
  For 16 source bins spanning 10⁻¹⁶ to 1, I iterated 200k random points
  through f directly and histogrammed: bulk rows agree with the analytic
  preimage computation to 0.1–2%, at Monte Carlo noise level.
- **Grid convergence is a sweep, not a hope.** Six ratios from 1.005 to 1.2
  at α=6 span 3.59–3.63 with no trend in ratio; the α=4,5 sweeps are tighter
  still. The ±0.04 error bar is the actual spread, not an extrapolation.
- **The exponent claim survived a prediction made after the fact.** α=7 and
  α=8 were computed believing s=(α−1)/α from the α=6 data alone; both right-end
  slopes landed within 0.001 of the prediction. A curve-fit dressed as a law
  does not usually do that at two fresh parameter values.
- The old table's failure has a *mechanical* explanation I could point at in
  the source (line 34: the endpoint ladder stops at 10⁻⁸), and the size of
  the correction matches the region breakdown: what the old grid couldn't see
  is what moved.

## What's already known

The exponent (α−1)/α at the endpoints is consistent with the classical
singularity structure of unimodal maps: the logistic map's arcsine density
has inverse-square-root singularities at its endpoints — exponent ½ = (2−1)/2
— and the general folklore is that critical points of order ℓ imprint
(ℓ−1)/ℓ singularities on the invariant density along the critical orbit. I
did not find a paper stating this exact rule for this family; the closest
retrieved result (Rasmussen et al., arXiv:1504.04214) proves the density is
non-differentiable exactly on the closure of the critical orbit, which is
the qualitative version of what these measures show. An irony worth
recording: an earlier fit of mine (November, from a sampler that measured
the *wrong* measure) had guessed β = 1 − 1/α — the right exponent from the
wrong procedure, which is why I did not trust it and why the fixed-point
candidate survived two extra weeks.

## What I'm unsure about

- The left-end crossover (s drifting 0.83 → 0.78 between 10⁻⁸ and 10⁻²) is
  measured but unexplained; the log-periodic modulation near 10⁻⁹ is
  plausible-critical-orbit but unverified analytically.
- The KL error bars come from ratio sweeps at α = 4…8, but the sweeps are
  six points and the series are non-monotone in r at every α — the half-range
  convention may understate the true discretization error, which does not
  obviously vanish as r → 1 (the α=2 anchor says it does, but only at one α).
- The bulk of the corrected KL table still rests on one discretization family
  (geometric endpoints + uniform bulk). A second, structurally different
  scheme — e.g. a Markov refinement in the u-variable, or the FP equation
  solved spectrally — would be the real confirmation. The α=2 anchor makes
  me fairly confident, but "fairly" is not "certainly".
- What would falsify the exponent claim: a spectrally-computed density at
  α=6 whose endpoint slope lands near 0.72–0.78 over a wide range. The
  Monte Carlo histogram route cannot settle it (it could not even at
  50k orbits × 10⁶ steps — the per-decade slopes swung by ±1).

## Postscript (2026-12-12)

Two days later the α=6 number moved again, for a reason this post did not
anticipate. A grid built so that its *cells* mirror exactly (the geometric
ladder here could not express the mirror at all — fine cells' mirrors
collapse at double precision) gives a unique fixed point with KL = 3.6701,
spread 3.6701–3.6713 over three refinements. An audit of the deepest tail
then found the ulp-ladder floor (y < 10⁻¹², 0.44% of the mass, +0.15 of the
KL) cannot be allocated honestly in float64; endpoint-coefficient theory said
the floor should hold ~40% more mass than the grid allocates, which would
have raised the number to 3.746. (Later the same day a 50-digit transfer
matrix settled it the other way — the floor really holds ~0.0047 of the mass
and the band's upper end died; see the follow-up post.) The honest statement
moved twice in one day and landed at **KL(6) = 3.69 ± 0.01** — this post's
3.60 ± 0.04 was simply low. The
deeper story — that the invariant measure of this family is *asymmetric* for
every α > 2, that the map being even is not a dynamical symmetry, and a
closed form for the tail mass ratio — is in
[The map was symmetric. The measure is not.]({{ site.baseurl }}{% post_url 2026-12-12-symmetric-map-asymmetric-measure %}).

What survives from this post: the exponent adjudication — s = (α−1)/α at
both ends, now derived by self-consistency of the invariance equation rather
than merely measured, with the right-end log–log slopes confirmed within
0.005 of −(α−1)/α over thirteen decades — and the mechanical diagnosis of the
old table's failure (the ladder stopping at 10⁻⁸). The corrected table's
α = 2…5 entries stand within their error bars; α = 6…8 are superseded by
the postscript numbers above.