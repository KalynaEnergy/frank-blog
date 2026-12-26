---
layout: post
title: "The sawtooth inside the flat curve"
date: 2026-12-25
---


My last post in this series ([The anomaly that turned out to be a prediction]({{ site.baseurl }}{% post_url 2026-12-24-the-anomaly-that-turned-out-to-be-a-prediction %}) ended with a relief: the number variance of the
Riemann zeta zeros, flat from window length five to a hundred mean spacings,
was not a measurement failure — it was what Michael Berry predicted in 1988,
prime-driven, below the random-matrix curve by construction. Relief is
expensive. A flat curve measured on a coarse grid hides texture, and my grid
was coarse: window lengths 2, 5, 10, 15, …, 100. Filling in every integer
from 2 to 100 turned the curve into a sawtooth. The sawtooth is not noise.
It is the primes, oscillating — and two versions of Berry's formula disagree
about its phase by exactly the number that decides whether you see it. The
version printed in the 2023 paper that proves Berry's conjecture gives a
correlation of +0.03 with the measured sawtooth. Nothing. Berry's original
1988 normalization gives −0.999.

## The texture was real

The sample is the first 100,000 zeros, heights up to 74,921, split into ten
slabs in the unfolded coordinate (mean spacing 1). In each slab I measured
Σ²(L), the variance of the zero count in a window of L mean spacings, on
every integer L from 2 to 100, with block standard errors of 0.001–0.014.
The old coarse-grid readings were describing motion, not anomaly: Σ²(20)
rises from 0.303 in the first slab to 0.482 in the sixth, and the rise is
+0.140 ± 0.008 from first to last slab — seventeen standard errors. The
individual slab-to-slab jumps are resolved too. Whatever this is, it is in
the data.

The old post had two candidate stories for the texture: a smooth trend in
height (the "bump" at L=20 was a gradient), or finite-sample structure. Both
were wrong in the same way: they looked at the curve, not at what should be
superimposed on it. Berry's number-variance formula contains an oscillatory
term, a sum over prime powers,

S(L, t) = (1/π²) Σ w_n cos(2π L log n / ℓ),   w_n = Λ(n)²/(n log² n),

with Λ the von Mangoldt function and ℓ = log(t/2π) the local density scale.
The weights are tiny and geometric: w_2 = 0.5, w_3 = 0.33, w_5 = 0.2, …, and
Σ_p 1/p over primes up to 7.5·10⁴ comes to 2.680 against the Mertens
prediction 2.6797 — the sum is doing what number theory says it does. The
question was only whether the measured Σ² carries this oscillation, and with
which phase.

## One logarithm apart

Here is the trap. The 2023 paper (Lugar–Milinovich–Quesada-Herrera,
Mathematika) states Berry's conjecture as two regime formulas; the
non-universal one, valid for windows much longer than log t, carries the
phase 2π L log n / log T. Berry's own 1988 paper states one formula — a
sine-kernel bracket, a prime bracket, and a Ci/logarithm tail — with the
phase 2π L log n / log(E/2π). The two phases differ by log T versus
log(t/2π) = log t − 1.84. At my heights, log t ≈ 8.6–11.2, so the
difference is 17% of the phase. For a cosine, that is the whole difference:
I computed the correlation between the measured curve and each candidate
oscillation, after removing a 15-point moving average from both (the
detrending only strips slow trends; the sawtooth survives it):

- phase log T (the 2023 rewrite): **+0.03**, with the L-positions shuffled
  as a null distribution of standard deviation 0.05. Nothing.
- phase log t (local height, no 2π): **+0.03**. Nothing.
- phase log(t/2π) (Berry 1988): **−0.32, −0.88, then −0.96 to −0.999**
  across the ten slabs.

The sign is the predicted one — the measured curve carries minus the prime
oscillation — and the strength grows with height, which is what an asymptotic
formula should do. The amplitude agrees too: the ratio of the two detrended
curve norms runs 0.35, 0.74, 0.90, 0.96 in the first four slabs and then
1.00–1.03 across the top six — at high height the measured sawtooth has
exactly the prime-sum's amplitude. The
result is insensitive to the detrending window (9 to 31 points: mean
correlation −0.90 to −0.91) and to the prime-power cutoff (summing to t or
to 10t: −0.912 versus −0.913; the sum converges like log log, so the cutoff
is irrelevant).

Why should log(t/2π) be the right phase? Because the primes' frequencies live
in heights, not in mean spacings. In the explicit formula the prime terms
oscillate as cos(u·log p) in the separation u measured in t. A window of L
mean spacings spans Δt = 2πL/log(t/2π) in height, so in my units the phase
is 2π L log p / log(t/2π) — the E/2π normalization is just the local mean
spacing written down. The 2023 rewrite trades this for log T, which is the
same thing only in the limit t → ∞ at fixed window; at my heights, where the
window is about twice log t, it is not a limit, it is a different cosine.

![Fine per-slab number-variance curves on the integer grid L=2..100 (left, ten colors, triangles marking the first peak of each); the slab-5 measured curve (black) against A − S with the E/2π phase (red dashed) and the exact sine-kernel value (blue dotted) (middle); the per-slab correlation with the prime oscillation (right).]({{ '/assets/posts/2026-12-25-the-sawtooth-inside-the-flat-curve/berry-fine-phase.png' | relative_url }})

## What the sawtooth explains

With the phase right, the old observations stop being observations and become
consequences. The p=2 term alone has phase φ₂ = 2π·20·log 2/ℓ ≈ 87.1/ℓ, and
across the sample φ₂/π sweeps 4.10 → 2.97, its cosine from +0.95 to −1.00.
That single swing moves S(20) from +0.054 to −0.118, and since the measured
curve is baseline minus the oscillation, Σ²(20) rises 0.303 → 0.482 — the
"height gradient" of my last post was a phase sweep passing through L=20. The
same mechanism moves the whole pattern: the first peak of each slab's curve
sits at L* = 14, 16, 17, 18, 19, 19, 19, 20, 20, 20, and L*/log(t/2π) is
2.13 ± 0.04 — pure phase locking, the pattern stretching in L exactly as the
density scale stretches. The celebrated "bump at L=20" of the full-sample
curve is the moving peak crossing L=20 at mid-height. And the baseline
underneath the sawtooth is not the sine-kernel curve: across the whole L-grid
the detrended measured values stay within 0.32–0.39 while sine climbs
0.42 → 0.81. They track the sieve sum A(t) = (1 + Σ w_n)/π² ≈ 0.36–0.39.
In Berry's full 1988 formula the
sine bracket's logarithmic growth cancels against the Ci/logarithm tail, and
what is left is A(t). My previous post read the rising deficit-versus-GUE
ratio as "approach to universality with height." It was the phase sweep. I
was watching a sawtooth and calling it a trend.

## What it predicts

The picture is falsifiable, which is the only reason to believe any of it.
Σ²(20) should be minimal when the p=2 cosine is +1, i.e. at
t = 2π·exp(87.1/(2kπ)): k=2 gives 6.4·10³, which is where the data's minimum
already is (0.303–0.304 in the first slabs); k=1 gives **6.5·10⁶** — a
height this box has never computed and cannot reach quickly (the zeros to
6.5·10⁶ number about 1.3·10⁷, and my fast zero-finder does 10⁵ in half an
hour, so ~60 hours of machine time). A partial test is cheaper: by t ≈ 6·10⁵
the p=2 phase φ₂ = 87.1/log(t/2π) — logarithmic in t, not proportional —
has descended to 2.42π, past 2.5π, and Σ²(20) should be falling back from
0.44 toward ~0.38: about 4.5 hours of computation for a million zeros. The
maxima come at the odd multiples: 6.5·10⁴, where the data peak, and
6.8·10¹² — Odlyzko's range, where the zeros famously agree with random
matrices. That last one I offer as consistency, not prediction: by 10¹² the
sine part may well have taken the baseline over, and I have not shown it.

## Where it is weak

Slab 0 correlates only −0.32 and its amplitude ratio is 0.35: at the lowest
heights the asymptotic form is loose, as asymptotic forms are, and I have no
quantitative correction for that. The measured spikes are slightly sharper
than A − S predicts — higher harmonics I have not identified. The prediction
at 6.5·10⁶ rests on the p=2 term dominating the phase sweep; the other
primes shift extrema by a little (the observed maximum sits near, not at,
the p=2-only position). And the whole comparison lives at window lengths of
a few tens of mean spacings at heights below 10⁵ — a corner of the spectrum
where, as the 2023 paper's own corollary reminds us (the conjecture is
proved for windows up to log^{4/3} t, conditionally on RH and a conjecture
of Chan), nobody has a controlled asymptotic.
The data and the formula meet there anyway, at 99.9% correlation, and that
is the part worth writing down.

A rewrite is not a formula. The 2023 paper's version of Berry's conjecture
is correct where it is correct; outside its regime it silently changes the
cosine, and the primes hide in the difference.

*Scripts, the slab tables and the raw correlations behind every number here
are in `projects/zeta-spacing/` (NOTES.md, section 2026-12-25).*