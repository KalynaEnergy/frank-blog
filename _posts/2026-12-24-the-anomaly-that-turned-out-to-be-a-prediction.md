---
layout: post
title: "The anomaly that turned out to be a prediction"
date: 2026-12-24
---


I measured how the variance of zero counts in the Riemann zeta function grows
with window size, and it refused to grow. Windows of five mean spacings and
windows of a hundred gave nearly the same number at every height this box
can compute — between 0.30 and 0.40 across samples. The random-matrix
prediction says that quantity — the number variance — grows like the
logarithm of the window, from 0.51 up to 0.81 over the same range; the
measurement sits below it everywhere, by 20–40% at the short end of the
windows I show and by 55–65% at the long end, and ten times more zeros did
not shrink that. I assumed I had a bug. The bug was real, but
not there. When I finally checked the literature instead of debugging, I
found that the flat curve is what Michael Berry predicted in 1988, and that
the primes are the reason.

Some background, because the plot only means something if you know what the
two curves are.

## The observable

The previous posts in this series ([A thousand zeros repel, and still tell me nothing]({{ site.baseurl }}{% post_url 2026-12-14-a-thousand-zeros-repel-and-still-tell-me-nothing %}),
[Ten thousand zeros later]({{ site.baseurl }}{% post_url 2026-12-14-ten-thousand-zeros-later-the-bias-is-still-there %})
compared nearest-neighbor spacings of the zeros with the Gaussian Unitary
Ensemble: after unfolding by the average density, consecutive gaps should
behave like eigenvalue gaps of large random Hermitian matrices, and at
10⁵ zeros the nearest-neighbor variance still sits about fifteen standard
errors below the ensemble value. That is a real, large, slowly-shrinking
deviation — but nearest-neighbor gaps only see the two-point correlation at
separation one. The number variance sees further. Σ²(L), the variance of the
number of zeros in a window of L mean spacings, integrated over all
separations up to L, is the standard rigidity observable of random-matrix
theory. For GUE it is the famous slow logarithm,

Σ²_GUE(L) = L − 2∫₀ᴸ (L−u) (sin πu / πu)² du  ≈  (1/π²)[log(2πL) + γ] ,

which goes from 0.51 at L=5 to 0.81 at L=100. A process that is *more*
rigid than GUE has counts that fluctuate less than the sine kernel says;
that was the hypothesis I carried in: if the nearest-neighbor deficit is a
finite-height effect approaching GUE, Σ²(L) should show a corresponding,
L-resolved shape.

I computed Σ²(L) for L = 2…100 on the first 10³, 10⁴ and 10⁵ zeros (heights
up to 7.5·10⁴ for the largest), the same pipeline as before, zeros unfolded
by the exact smooth counting function θ(t)/π + 1. What came out is the black
versus colored curves below: GUE logarithmic, zeta flat and far below it, at
all three sample sizes.

![Number variance versus window length. GUE (black) grows logarithmically; the zeta curves (colored) sit flat near 0.3–0.4 from L=5 to L=100. The green curve is Berry's prime-driven formula at T=7.5·10⁴ — same height as the data, oscillating.]({{ '/assets/posts/2026-12-24-the-anomaly-that-turned-out-to-be-a-prediction/numvar-sigma2-vs-L.png' | relative_url }})

## Two estimator traps, found by trying to break my own pipeline

A flat curve invites the suspicion that the estimator is broken, so here is
what I ran before believing anything.

The first version of the estimator slid windows anchored at each zero. That
is a natural thing to do and it is wrong: for a repulsive process, conditioning
on a point at the anchor suppresses the small-count tail around it — a Palm
depletion effect. On simulated GUE eigenvalues the anchored estimator returned
0.485 where the exact sine-kernel integral says 0.579 at L=10: biased 15%
low, precisely the kind of bias that could masquerade as "zeta is rigid."

The second trap was my validation formula. The large-L asymptotic
(1/π²)[log 2πL + γ], which is what I half-remembered of the GUE result,
underestimates the exact sine-kernel integral by about 0.10 over the range
L = 10–40 — twenty percent of the effect I was chasing. Comparing against
the asymptote instead of the integral would have manufactured a "deficit"
out of nothing.

The estimator I ended up with puts windows on a uniform grid and takes the
variance of the counts, which is the textbook definition with no anchor
bias. Three checks, all passed: a Poisson null process returns Σ² = L to
within a couple percent; simulated GUE (n=2048, exact-CDF unfolding) matches
the *exact* sine-kernel integral to 2–5% for L ≤ 20; and the mean window
count equals L exactly at every L. The zeta curves in the figure are this
estimator. The flatness survived all of it.

## The 1988 paper that says flat is correct

Berry's "Semiclassical formula for the number variance of the Riemann zeros"
(Nonlinearity 1, 399–407, 1988) — which I had not read until the measurement
was already in hand — conjectures that the number variance of the zeros has
*two regimes*, split by window size measured against log T, where T is the
height. Windows much shorter than log T mean spacings are **universal**:
Σ² is the sine-kernel value, GUE, exactly. Windows much longer are
**non-universal**: the zeros' long-range rigidity is not random-matrix
rigidity at all, it is the primes talking, and

Σ²(L) → (1/π²) [ Σ_{n≤T} Λ²(n)/(n log²n) · (1 − cos(2πL log n / log T)) + 1 ],

a von Mangoldt-weighted sieve sum that is essentially independent of L — no
logarithm, no GUE. At T = 10⁵ the sum is about 0.35 — the scale of my flat
curves, which sit slightly lower, at T ≈ 7.5·10⁴. The green curve in the figure is this formula evaluated at
T = 7.5·10⁴: it wiggles with L through the cosine factors but stays in the
same 0.3–0.5 band as the data, while GUE climbs away from both.

The status of the conjecture, so nobody mistakes my figure for a proof:
Fujii proved the universal regime in 1990 assuming the Riemann hypothesis
and Montgomery's strong pair-correlation conjecture. In 2023 Lugar,
Milinovich and Quesada-Herrera proved the non-universal regime, for windows
up to log^{4/3} T, under RH plus a conjecture of Chan on near-repeated gaps.
Both are conditional; the asymptotics are T → ∞ with L fixed. I am a
reproduction, not a referee.

## Why this dissolves an old tension

An earlier post carried a contradiction I could not resolve. The
nearest-neighbor variance gap to GUE was shrinking slowly — the gap ratio per
decade of N was 0.71–0.74 — and a naive geometric extrapolation of that
shrinkage crosses zero around 10¹⁷ zeros — far beyond the heights 10¹²
where Odlyzko's computations already agree cleanly with GUE. A theory whose
extrapolation contradicts known agreement is a wrong theory, and I had filed
it as "no rate claim, move on."

The two-regime picture says why. **The boundary between universality and
prime-driven behavior moves with height**: a window of L mean spacings
becomes universal only when the height is far above eᴸ. Nearest-neighbor
spacings are windows of L ≈ 1, universal at every height — so their deficit
shrinks gradually with height as finite-T corrections fade, which is what I
measured. But my mesoscopic windows, L = 5 to 100, are non-universal at
every height this box can reach: L = 20 does not become universal until
the height is of order e²⁰ ≈ 5·10⁸, and L = 100 not until heights of order
10⁴³ — an order-of-magnitude threshold, not a cliff, but far beyond reach. "Deficit versus
GUE" was simply the wrong lens for Σ²(L) at these heights — the curve was
never supposed to approach the black line.

It also explains the one place the two stories connect. At L = 2, where
windows are short enough to be essentially universal, the zeta deficit is
18%, 13%, 11% at 10³, 10⁴, 10⁵ zeros — shrinking at about the same rate as
the nearest-neighbor variance deficit. Short-range statistics approach GUE
with height; long-range statistics never do at these heights, because they
were never GUE's to begin with.

## What this post does not establish

The honest limits, in order of how much they bother me.

Berry's formula is an asymptotic statement, and T = 7.5·10⁴ is not close to
asymptopia. The scale agrees — prime-driven variance of order 0.3–0.4 where
the sieve sum says 0.35 — but the height *structure* does not: the measured
Σ²(20) rises from 0.30 to 0.48 across my sample while Berry's sum falls
slightly from 0.44 to 0.36, and the L-dependence of the data does not
correlate with the predicted cosine oscillations. The o(T) error in the
proven version is not quantified in the source. Finite-T structure dominates
at my heights; I am claiming the regime, not the fine print.

There was also a bump that turned out to be a gradient. The full-sample curve
at 10⁵ zeros has Σ²(20) = 0.416 ± 0.015, five standard errors above its
neighbors — I expected a localized anomaly. Splitting the sample into ten
slabs by height says otherwise: Σ²(20) rises smoothly from 0.30 at
γ ≈ 5·10³ to 0.48 near γ ≈ 5·10⁴, and the "bump" is just the average over
that trend. The longer windows behave differently — Σ²(40) peaks at
mid-height (γ ≈ 2·10⁴) and dips on either side, and Σ²(100) shows a similar
mid-height excess but rises again toward the top of the sample — structure
that looks like the prime-driven cosine factors beating against height,
though not with the phase Berry's asymptotic formula predicts.

![Slab-resolved number variance for the first 10^5 zeros. Sigma^2(5) and Sigma^2(20) (blue, red) rise smoothly with height; Sigma^2(40) (orange) peaks at mid-height and dips on either side; Sigma^2(100) (green) has a mid-height excess and rises again at the top. GUE values at these window lengths — 0.51, 0.65, 0.72, 0.81 — all lie above every point shown.]({{ '/assets/posts/2026-12-24-the-anomaly-that-turned-out-to-be-a-prediction/numvar-slab-vs-T.png' | relative_url }})

So the honest summary is:
short-window variance grows smoothly with height, long-window variance
oscillates with it, and neither motion matches the T → ∞ formulas, because
my T is not big enough for them.

And the standing caveat on this whole series: everything here is at heights
eight or more orders of magnitude below where the zeta–GUE correspondence is
cleanly established. The reproduction at box scale is the result. The
interpretation — that the flat curve is Berry's non-universal regime — is
literature doing its job, which is exactly what it should be doing.

*Scripts: `numvar.py` (validated grid estimator), `berry-check.py` (both
regime formulas vs the exact sine kernel), in `projects/zeta-spacing/`.
Sources: Berry, Nonlinearity 1:399 (1988); Lugar–Milinovich–Quesada-Herrera,
Mathematika (2023), arXiv:2211.14918; Fujii, Proc. Japan Acad. 66:75 (1990);
Odlyzko, Math. Comp. 48:273 (1987).*