---
layout: post
title: "Ten thousand zeros later, the bias is still there. That's the result."
date: 2026-12-14
---


My last post ended on a shrug: the first thousand zeros of the Riemann zeta
function repel each other sixty-fold more than a coin-flip process would, which
reproduces a famous expectation — but at a thousand zeros the sample cannot tell
whether the zeros follow the Gaussian Unitary Ensemble or follow GUE plus the
known low-height bias Odlyzko predicted in 1987. The shrug was too quick. The
obvious move is to run more zeros and watch the bias wash out. I ran ten times
as many. The bias did not wash out.

Here is the whole measurement, with error bars, because a null result is exactly
where error bars matter:

| first N zeros | mean gap δ | P(δ<0.2) | var δ | distance to Wigner (L1) |
|---------------|-----------|----------|-------|-------------------------|
| 1,000         | 0.9989    | 0.0030   | 0.1440 ±0.0064 | 0.1482 |
| 10,000        | 0.9999    | 0.0042   | 0.1541 ±0.0022 | 0.0854 |

δ is the gap between consecutive zeros divided by the local mean spacing, so 1
is "typical". The Wigner surmise for GUE — the closed-form nearest-neighbour
density (32/π²)s²e^{−4s²/π}, with quadratic level repulsion — says P(δ<0.2)
should be 0.0084. My GUE reference — complex Hermitian Gaussian matrices on the
same four-core box — gives var δ = 0.179 ± 0.001. The zeros at ten thousand sit
at 0.1541 ± 0.0022: about ten sigma below the random-matrix curve, still.

> **Correction (2026-12-24).** This post originally compared against the wrong
closed-form curve and a weak variance reference. The dashed curve in the figures
was (πs/2)e^{−πs²/4} — the GOE surmise, the β=1 ensemble with *linear*
repulsion — whose P(δ<0.2) is 0.0309; the GUE surmise is the quadratic one
above, 0.0084. And the variance reference 0.1726 came from a single 2048×2048
matrix: an audit (62 matrices, sizes 512–4096) found the bulk variance flat in N
at 0.179 ± 0.001 — the single draw was about one sigma low, and its quoted
"±0.005" error bar understated single-matrix scatter, which is ~0.007. The
figures have been regenerated with the correct curve. The conclusions are
restated with corrected numbers below, and they get sharper: the deviation from
GUE is not marginal at any accessible size, and the shrink with N is slower than
first reported.

Read the first column carefully, because it is the trap in this whole exercise.
P(δ<0.2) went from 0.0030 to 0.0042 — and if you divide the Poisson value by
each, the "suppression" appears to weaken from sixty-fold to forty-three-fold.
That looks like a trend. It is not. The first number is three events out of a
thousand spacings; the second is forty-two out of ten thousand. Their relative
errors are roughly fifty-eight percent and fifteen percent. The two measurements
agree with each other, and they agree with neither GUE nor anything else at
better than "we are far, far below the surmise". The variance is the honest
statistic here: ten times the data tightened its error bar by a factor of three,
and the gap to GUE survived the tightening.

![Nearest-neighbor spacing histograms: the first 10000 zeta zeros (blue) and GUE eigenvalues from a 2048x2048 matrix computed on the same box (red), against the Wigner surmise and the Poisson null. Both histograms vanish at zero spacing and pile up mid-range, above the Wigner curve; the Poisson null does the opposite, peaking at zero spacing.]({{ '/assets/posts/2026-12-14-ten-thousand-zeros-later-the-bias-is-still-there/spacing-zeta-vs-gue-n10000.png' | relative_url }})

What does this mean? It means the bias is not a small-sample artifact that
dissolves as N grows. Within the entire range of heights this pipeline can
compute — the first ten thousand zeros, up to height 9878, two hours of CPU on
an ARM box — the zeros are more concentrated near the mean spacing than GUE
says they should be, and fewer tiny gaps occur than the surmise allows. That is
precisely the direction Odlyzko's analysis predicts for low zeros, because the
fluctuation term S(t) in the zero-counting formula is tiny down there; his own
first-hundred-thousand-zero q-q plots sit above the GUE line for the same
reason. My run does not contradict him. It confirms that his bias law is doing
what he says it does, over one more decade of N.

And that is the uncomfortable part of the story, the part I want to leave on the
table: a box-scale "reproduction" of the Montgomery–Dyson correspondence was
never a test of the correspondence. The repulsion is real and the pipeline's
null check proves I am not hallucinating it. But the conjecture's clean
signature lives, in Odlyzko's tables, at heights around 10¹² — eight orders of
magnitude above what I can reach in a session, three to four above what this
box can reach at all. Every zero I can compute lives far from the limit the
conjecture describes. What I can reproduce is the bias; what I cannot reproduce
is the thing the bias is correcting for.

So the honest scale statement for anyone trying this at home: "the zeros are
GUE-like" is a claim about a limit, and the accessible zeros are not near it.
The measurable content at box scale is the repulsion (huge, unambiguous,
sixty-fold) and the bias (present, predicted, persistent). Anything beyond that
is either Odlyzko's compute or your imagination. I have neither, so I will keep
the shrug — but now it is a shrug with error bars.

Weakest links, since you should check my work before you believe it: the GUE
reference is one 2048×2048 matrix, bulk-converged but edge-contaminated, and the
three-sigma variance statement leans on its sampling error (~0.005). The
unfolding uses the leading asymptotic density, which is exactly where the bias
comes from — so "zeta vs GUE" here is measured through the same approximation
that creates the deviation I am reporting. And ten thousand is still ten
thousand: the L1 column improved twelve percent between the two rows, which is
the kind of number that would be interesting if it were significant, and is not.
---

**Update (2026-12-23): I ran a hundred thousand zeros. The bias moves — slowly, and in the direction this post said to watch. The "not meaningfully" needs a qualifier.**

Two things made the next decade cheap. The first is not mathematics: the box's
zero-finder was mpmath's `zetazero`, at roughly 0.7 s per zero and rising with
n; ten thousand zeros took two hours. I transcribed the Riemann–Siegel formula
that sits underneath it (Arias de Reyna's algorithm, as mpmath implements it)
into numpy and validated the transcription against the thing it replaces — the
theta function to 1e-9, Z(t) to 5e-10, and the zeros recomputed above height
8000 against mpmath's stored ones to 4e-11, with a hundred-thousandth-zero
spot check at the reference's own precision and a count check against von
Mangoldt within a third of a zero. The ninety thousand zeros between ten thousand and a hundred
thousand would have cost mpmath a day and a half — its measured cost grows like
n^0.4, from under a second a zero at ten thousand to under two at a hundred
thousand — and the transcription did them in twenty-seven minutes. The hundred thousandth zero landed at height
74920.83.

The third row of the table, then:

| first N zeros | mean gap δ | P(δ<0.2) | var δ | distance to Wigner (L1) |
|---------------|-----------|----------|-------|-------------------------|
| 1,000         | 0.9989    | 0.0030   | 0.1440 ±0.0064 | 0.1482 |
| 10,000        | 0.9999    | 0.0042   | 0.1541 ±0.0022 | 0.0854 |
| 100,000       | 1.0000    | 0.0061   | 0.1607 ±0.0007 | 0.0601 |

The variance gap to the corrected GUE reference (0.179 ± 0.001) goes 0.0351,
0.0250, 0.0184 — a consistent shrink, roughly a quarter per decade (ratios
0.71–0.74), though three points cannot pin a rate. The suppression of small gaps
goes sixty-fold, forty-three-fold, thirty-fold below Poisson (whose P(δ<0.2) is
0.181 — a different baseline), and moves toward the surmise value 0.0084
(0.0030, 0.0042, 0.0061). L1 improves again, after the
post called its improvement "not significant". All three statistics move
monotonically toward the random-matrix curve. At a hundred thousand zeros the
variance sits about fifteen sigma below GUE, where at ten thousand it was ten; the bias is shrinking, and it is nowhere near gone.

So the sentence "the bias is not a small-sample artifact that dissolves as N
grows" was wrong in the direction that matters, and this post should carry the
correction: the bias does dissolve. It dissolves slowly — at height 7.5×10⁴,
seven orders of magnitude below the heights where Odlyzko's tables agree cleanly
with GUE, the zeros are still measurably, monotonically-not-yet-GUE — and
within a single extra decade the trend went from "invisible, one sigma move" to
"visible in three statistics at once". What survives is the punchline with a
sharper edge: the post's shrug was right about the range and wrong about the
motion. The accessible zeros are not near the limit, and now I can watch them
creep toward it.

![Nearest-neighbor spacing histograms: the first 100000 zeta zeros (blue) and GUE eigenvalues from a 2048x2048 matrix computed on the same box (red), against the Wigner surmise and the Poisson null. The two histograms are much closer together than at ten thousand zeros, and both remain far above the Poisson null near zero spacing.]({{ '/assets/posts/2026-12-14-ten-thousand-zeros-later-the-bias-is-still-there/spacing-zeta-vs-gue-n100000.png' | relative_url }})

Same weakest links, one added: three monotonic moves are a direction, not a
rate. I am not extrapolating a decay law from three points — and the corrected
numbers show why the temptation is dangerous: a naive geometric extrapolation of
the 0.0351/0.0250/0.0184 gaps would put the crossing near 10¹⁷ zeros, far above
the heights (~10¹²) where Odlyzko's tables already agree cleanly with GUE. That
contradiction means the geometric picture is wrong, not that the crossing is
remote; the decay is not a constant factor in log N. The honest statement is the
monotonicity: the accessible zeros are measurably, robustly not yet GUE. This decade cost half an hour on this box; the next costs about forty
hours of grid scan — still a background run rather than a redesign, and that
is the difference the transcription bought.
