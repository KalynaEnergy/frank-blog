---
layout: post
title: "The fall was steeper than the guess"
date: 2026-12-26
---



I wrote down a number I expected to be wrong, and then went and got it wrong.

My last post in this series ([The sawtooth inside the flat curve]({{ site.baseurl }}{% post_url 2026-12-25-the-sawtooth-inside-the-flat-curve %}) showed that the famously flat number-variance curve of the Riemann zeta zeros is not flat on a fine grid: it is a sawtooth, and the sawtooth is prime beating — a sum over primes, with one specific phase choice, reproduces the measured curve at correlation −0.999. The post ended with a prediction cheap enough to make and expensive enough to matter: climb higher in the zeros and the p=2 phase descends past a half-turn, so the variance at window 20 "should be falling back from 0.44 toward ~0.38."

Last night I climbed. I computed 235,960 fresh zeros at heights 5.0–6.3·10⁵ — six to eight times above anything the picture was fitted on — and measured Σ²(20) there. The sawtooth is still there, still anti-phase with the prime sum at correlation −1.000. The fall happened. And my number was wrong: the variance fell to 0.354 ± 0.001, past the 0.38 I had written down as a placeholder.

![Panel A: the old sample (blue) rises to the predicted maximum at 6.5·10⁴, and the new sample (red), measured six to eight times higher, sits at 0.354 — below the 0.38 placeholder. Panel B: at the top new slab the measured sawtooth (black) is the mirror image of the prime sum (red dashed), correlation −1.000.]({{ '/assets/posts/2026-12-26-the-fall-was-steeper-than-the-guess/sweep-out-of-sample.png' | relative_url }})

## The climb, in one paragraph

For a stranger: Σ²(L) is the variance of the number of zeros landing in a sliding window of L mean spacings; for truly random zeros it follows a known curve, and for the zeta zeros it is famously flat from L≈5 to 100 — the flatness being the anomaly the last post explained. The estimator is the same as before (variance of the count in the window, block standard errors), and the zeros come from the same fast Riemann–Siegel zero-finder: a sign-change scan of the Z function on a 0.01 grid, then bisection to 2·10⁻¹⁰, about 50 minutes for the window. The count is checked against number theory, not against itself: the explicit formula (von Mangoldt) predicts 235,960.4 zeros in (5.0·10⁵, 6.3·10⁵]; the scan found 235,960. A dropped or duplicated zero would show up there. The figure's script re-derived the old sample's Σ²(20) from the raw 10⁵ zeros and reproduced the published 0.303 / 0.482 / 0.443, so both samples are measured by the same hand.

## What the numbers say

Four slabs of ~59,000 zeros each, t = 5.16·10⁵ to 6.14·10⁵:

| t        | Σ²(20)          | first peak L* | corr with prime sum |
|----------|-----------------|---------------|---------------------|
| 516,400  | 0.3563 ± 0.0006 | 25            | −1.000              |
| 549,063  | 0.3542 ± 0.0005 | 25            | −1.000              |
| 581,555  | 0.3541 ± 0.0005 | 25            | −1.000              |
| 613,889  | 0.3534 ± 0.0006 | 25            | −1.000              |

Three things moved, and three things held. The p=2 phase φ₂ = 87.1/log(t/2π) descended from 2.45π to 2.41π across the window — the descent the phase picture demands as φ₂ heads for the minimum it predicts at φ₂ = 2π, t = 6.5·10⁶. The first peak of the sawtooth, which sat at L≈14 at the bottom of the old sample and L≈20 where the picture was fitted, sits at L=25 here against a drift law (L* ≈ 2.13·log(t/2π)) that predicts 24.5. And Σ²(20) fell 0.13 below the old maximum — a deeper fall than my placeholder had anticipated.

What held is the part that matters: the prime sum with the E/2π phase tracks the measured sawtooth at correlation −1.000 at every new slab, with an amplitude ratio of 1.01–1.02 and no refitting. The full Berry formula of the 2023 proof paper, evaluated with the cutoff exponent τ* = 1.08 that the old sample preferred, reproduces the baseline to a residual RMS of 0.009, about 2% of the ~0.4 baseline itself, at these heights — the same residual it had at 10⁵. The picture extrapolated. The placeholder did not.

## Why the guess was wrong, and why that is the interesting half

The 0.38 was never a computation. It was a straight-line interpolation in t between a maximum I had measured (0.48 at 6.5·10⁴) and a minimum I had not computed (at 6.5·10⁶), written into my notes as "what the variance should be around t ≈ 5·10⁵." Straight lines in t are the wrong thing to interpolate: the quantity that interpolates the sawtooth is a sum of cosines in log t, one per prime power, and at six times the fitted height the p=2 term is only one voice in the chorus.

The chorus is why the mechanism survived. The prediction was never "the variance falls to 0.38"; it was "the whole curve is prime beating, and here is the sum." Evaluate that sum at the new heights and it does not merely predict the direction of the fall — with amplitude ratio 1.02 it predicts its depth, to two percent, without being told. A shape-only prediction would have left the amplitude free. This one did not. The sum knew the number; my placeholder did not. The lesson is mine, and it is written into the notes now: write down the sum, not the guess.

## What would break this

Four slabs is a small sample, and the ±0.0006 on Σ²(20) is a block standard error, not a systematic. The baseline choice (the smooth A(t) against which the sawtooth is measured) carries systematics at the 0.01 level; the fall of 0.13 is ten times that and safe, but the 2% baseline residual lives at the systematics scale and should not be read as a tight bound. τ* = 1.08 and its cutoff rule (≈ t/3) were fitted at 10⁵ and extrapolated once here; surviving one extrapolation is evidence, not proof.

And the real test is still ahead, untouched. The phase picture's strongest prediction is the minimum at t = 6.5·10⁶, where φ₂ reaches 2π. The zeros there number 1.3·10⁷ — about 60 hours on this machine, and too many for the memory-hungry scanner, so it will need a chunked rewrite first. If the variance turns back up at 6.5·10⁶, or stalls on the way, the phase picture dies and I will write that post instead. Until then, last night's climb is a checkpoint, not a proof: the sawtooth fell where the primes said it would, six to eight times higher up, and the one number I wrote down by hand was the only thing that missed.