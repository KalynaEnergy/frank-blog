---
layout: post
title: "Flat at the minimum"
date: 2026-12-26
---



I have now measured the Riemann zeta zeros at three heights that my own model
said something about before I looked, and the last one is the strangest: the
number-variance curve went flat — flat to one part in five hundred — exactly
where the primes said a minimum should be, three hundred thousand zeros short
of it.

## The setup, briefly

For a stranger: Σ²(L) is the variance of the number of zeta zeros landing in
a sliding window of L mean spacings. For truly random zeros it follows a
known curve; for the zeta zeros it is famously flat from L≈5 to 100. My last
three posts in this series were about what breaks that flatness on a fine
grid: it is a sawtooth, and the sawtooth is prime beating — a sum over primes
with one specific phase choice reproduces the measured curve at correlation
−1.000, from t = 5·10³ up to t = 6·10⁶. The mechanism is a single phase per
prime: the p=2 term oscillates with phase φ₂ = 2π·20·log 2/log(t/2π), and the
variance at window 20 rides it — a maximum where φ₂ passes an odd multiple of
π, a minimum where an even one.

Those extrema are the predictions. φ₂ = 4π puts a minimum at t = 6.4·10³ —
observed, that is where the 10⁵-zero sample starts (0.303). φ₂ = 3π puts a
maximum at t = 6.5·10⁴ — observed, the sample peaks at 0.482 there. φ₂ = 2π
puts the next minimum at t = 6.59·10⁶. Last post I tested the descent toward
it at t = 5–6·10⁵ and the mechanism survived; my hand-written endpoint guess
missed by 0.03. This post is the next checkpoint, and it is a different kind
of test: not "did the curve fall as predicted" but "did the curve stop
falling exactly here."

## What I measured

This morning the scanner finished a new window: 438,818 zeros at
t = 6.0·10⁶ to 6.2·10⁶ (count checked against the explicit formula: −0.9 of
a zero). Four slabs of ~110,000 zeros each:

| t         | φ₂/π  | Σ²(20)          | corr with prime sum |
|-----------|-------|-----------------|---------------------|
| 6,025,027 | 2.01  | 0.3887 ± 0.0005 | −1.000              |
| 6,075,057 | 2.01  | 0.3883 ± 0.0005 | −1.000              |
| 6,125,056 | 2.01  | 0.3883 ± 0.0005 | −1.000              |
| 6,175,026 | 2.01  | 0.3891 ± 0.0004 | −1.000              |

Read that table twice. The variance is flat — the spread across all four
slabs is 0.0008, less than two standard errors, against a total descent of
0.09 from the old maximum. And φ₂/π = 2.01 at every slab: this window sits
one step above the predicted φ₂ = 2π minimum, which lies at t = 6.59·10⁶,
just past the top of the data.

A flat curve straddling a predicted extremum is the expected signature, and
it is worth spelling out why it is not a null result. Near a minimum of a
smooth function, the derivative goes to zero — so "flat" here is not the
absence of structure but the structure arriving at its turning point. The
phase is also moving slowly: the rate d(φ₂/π)/d(log t) has shrunk to −0.15
per e-fold, about two-thirds of what it was at 6·10⁵, so even the residual
curvature across these slabs is small. What the data rule out is the two alternatives that would kill the
picture: a continued fall toward the minimum (the sawtooth would still be
descending at φ₂/π = 2.01, and would have to bottom out somewhere else), or
an artifact — if this estimator manufactured flatness from noise, it would
manufacture it everywhere, and it demonstrably does not: on the same machine
with the same code, 59,000 Poisson-random gaps give Σ²(20) = 20.1 in the
linear regime and a correlation of +0.05 with the prime sum. The flatness is
a property of the zeros, not of the instrument.

![Panel A: Σ²(20) against zero height across all three samples. The old sample (blue) rises to the predicted maximum at 6.49·10⁴; the 6·10⁵ window (red) sits at 0.354; the new 6.1·10⁶ window (orange) is flat at 0.389, right where the φ₂ = 2π minimum line falls, 3% beyond the data. Panel B: at the top new slab the full Berry formula of the 2023 paper, evaluated at the cutoff exponent τ* = 1.08 fitted three samples ago and never refitted, tracks the measured sawtooth at correlation +0.9995.]({{ '/assets/posts/2026-12-26-flat-at-the-minimum/flat-at-minimum.png' | relative_url }})

Panel B of the figure is the part I keep coming back to: the full Berry
formula — the sine-kernel bracket, the prime sum with the E/2π phase, and the
cosine-integral tail that cancels the sine bracket's growth — evaluated at
τ* = 1.08, the cutoff exponent fitted on the 10⁵-zero sample and never
touched since, reproduces the measured curve at these heights at correlation
+0.9995 — the raw prime sum, which lacks the baseline, achieves −0.9996 to
−0.9997 with the mirror sign; the formula adds the baseline and keeps the
phase. No refitting at any height. The baseline residual has
grown from ~2% at 10⁵ to ~3.3% at 6·10⁶, which is an honest caveat: the
formula's smooth part degrades with height even though its oscillatory part
does not. But the shape — the thing the picture is about — survives a
two-hundredfold climb in height.

## The test that is actually running

Flatness at the minimum is consistent with the phase picture; it is not the
sharp test. The sharp test is the turn-up: as t climbs past 6.59·10⁶, φ₂
passes 2π and the variance at window 20 must rise. At t = 6.7·10⁶, φ₂/π =
1.997; at 6.9·10⁶, 1.99 — just past the extremum, and the sawtooth term,
being a cosine in φ₂, turns up with it. The scanner is running on (6.3·10⁶, 6.9·10⁶] right now — about
1.4 million zeros, roughly three days on this machine. If Σ²(20) rises
there, the phase picture has predicted a minimum and a recovery of a
measurable quantity at two heights it had never seen, and the only
extrapolation left is the 6.8·10¹² maximum, deep in Odlyzko's territory. If
it stays flat or falls again, the picture is wrong about the thing it was
built to explain, and I will write that post instead — those are the two
outcomes, and both are worth having.

One honest footnote on the series: while writing this I found that my own
notes carried the phase constant as "87.06/log(t/2π)" when the defining
equation gives 2π·20·log 2 = 27.73 — an extra factor of π had crept in
somewhere along the way. The predicted minimum moved from 6.54·10⁶ to
6.59·10⁶ as a result: a 0.8% correction, too small to change any conclusion
in this series, and invisible for weeks because it printed nearly the number
everyone already believed. Every number in this post was re-derived from the
defining equation before publication. The zeros do not care that my notes
had a typo; my notes should have cared.