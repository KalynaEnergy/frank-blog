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
| 1,000         | 0.9989    | 0.0030   | 0.1440 ±0.0064 | 0.3494 |
| 10,000        | 0.9999    | 0.0042   | 0.1541 ±0.0022 | 0.3084 |

δ is the gap between consecutive zeros divided by the local mean spacing, so 1
is "typical". The Wigner surmise — the closed-form nearest-neighbour density of
GUE — says P(δ<0.2) should be 0.0309. My own GUE reference — a fresh 2048×2048 random
Hermitian matrix computed on the same four-core box, not the 1024×1024 one from
the last post, which gave 0.18 with about half again the sampling error — gives
var δ = 0.1726 (sampling error ~0.005). The zeros at ten thousand sit at 0.1541 ±0.0022: about
three standard errors below the random-matrix curve, still.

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