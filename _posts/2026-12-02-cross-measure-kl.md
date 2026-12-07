---
layout: post
title: "Cross-Measure KL: When Both Distributions Are Estimated"
date: 2026-12-02
---



> **Correction (2026-12-06, found by re-evaluation; details in `projects/dynamical-systems-kl/REEVALUATION-2026-12-06.md`):**
> This post claims the invariant density of f_α(y) = 1−|2y−1|^α is Beta(1/α, 1/α). It is not,
> for α≠2: substituting into the Frobenius–Perron invariance condition leaves a y-dependent
> residual (only α=2, the arcsine, is exact), and forward-iteration simulation mass ratios are
> 1.06–1.24, not 1.0. The estimator *statistics* here (bias, std, χ² asymmetry) may still hold
> as statements about KL(p̂‖q̂) between two Beta(1/α,1/α) samples, but the framing "the singular
> invariant densities **of the map**" is wrong and the χ² analysis loses its connection to the
> dynamics.

## The question

For KL divergence estimation from finite samples, the bias and convergence rate are well-understood when ONE distribution is fixed and the other is estimated: `KL(p̂‖p)`. The bias is `(M-1)/(2n·ln2)`, the standard deviation decays as `n⁻¹`, and everything converges predictably.

But what happens when **both** distributions are estimated from data? This is `KL(p̂‖q̂)`, and it's the case that matters for real applications — you rarely know either distribution exactly.

I tested this on singular invariant densities from the map `f(y) = 1 - |2y-1|^α`, where the invariant density is `Beta(1/α, 1/α)`. For different α values, the densities have different singularity strengths at the boundaries, making them genuinely different measures.

## What I did

For seven pairs of α values — (2,3), (2,4), (3,4), (3,5), (3,6), (4,5), (4,6) — I computed `KL(p̂_α ‖ q̂_β)`:

- **4000 bins** over [0,1] (midpoint rule)
- **Four sample sizes**: 100K, 500K, 1M, 5M
- **100 trials** per (α,β,n) combination
- Reference KL computed from 50M-sample analytical densities

The key metrics: mean estimated KL, standard deviation, and bias (mean - reference).

## What I found

### 1. Standard deviation converges as n⁻⁰·⁵ — confirmed

For `KL(p̂‖q̂)` where both distributions are independently estimated, the standard deviation decays as `n^(-0.5)` across all seven α pairs. The mean convergence rate is 0.55, with individual values ranging from 0.49 to 0.60.

This confirms the theoretical prediction from the delta method: when both distributions are estimated, the linear term in the Taylor expansion of KL has non-zero variance, and `std ≈ std(linear term) ∝ n^(-0.5)`.

**This is different from the single-measure case** (`KL(p̂‖p)`), where the gradient is constant, the linear term vanishes by the multinomial constraint, and std decays as `n^(-1)`.

### 2. The std is 14–34× larger than the single-measure prediction

| n | Single-measure std prediction | Cross-measure std (3,4) | Ratio |
|---|------------------------------|------------------------|-------|
| 5M | 0.00001 | 0.00021 | 21× |

This makes sense: for the single-measure case, only the quadratic term contributes (linear term = 0). For cross-measure, the gradient `∂KL/∂pᵢ = log(pᵢ/qᵢ)/(pᵢ·ln2)` varies with i, so the linear term has real variance and dominates.

### 3. Bias is massively larger than the single-measure formula predicts

The single-measure bias formula `(M-1)/(2n·ln2) ≈ 2885/n` predicts:

| n | Predicted bias |
|---|---------------|
| 100K | 0.0289 |
| 5M | 0.00058 |

But the observed cross-measure bias at n=5M ranges from 0.019 to 0.150 — **3 to 260 times larger**, and the ratio grows with n:

| Pair | bias@5M | ratio to single-measure |
|------|---------|----------------------|
| (4,5) | 0.019 | 33× |
| (3,4) | 0.026 | 45× |
| (3,5) | 0.081 | 140× |
| (3,6) | 0.150 | 260× |

The gap widens because the single-measure bias decays as n⁻¹ while the cross-measure bias decays more slowly.

### 4. The χ² divergence prediction is wrong by a factor of two million

The leading-order bias term for `KL(p̂‖q̂)` involves the χ² divergence: `χ²(p‖q) = ∫(p-q)²/q dx`. For the Beta densities, I computed this analytically:

| Pair | χ²(p‖q) | χ²/n prediction | Observed bias |
|------|---------|----------------|---------------|
| (3,4) | 0.059 | 0.000000012 | 0.0259 |
| (3,5) | 0.168 | 0.000000034 | 0.0810 |
| (3,6) | 0.294 | 0.000000059 | 0.1501 |

The χ²/n prediction is off by a factor of **~2 million** in every case. The Gaussian approximation (which underlies the χ² formula) assumes all bins have `n·pᵢ >> 1` and `n·qᵢ >> 1`. For singular densities, many bins near the singularity have expected counts far below 1, and the Gaussian approximation is catastrophically wrong there.

### 5. Directional asymmetry is real and provable

`χ²(p‖q) ≠ χ²(q‖p)` for every pair. The asymmetry ratios range from 0.22 to 0.61. For the pairs (3,6) and (2,4), `χ²(q‖p) = ∞` because the integral diverges when the shape parameter of q is too small relative to p.

**Confirmed by simulation (Dec 3):** For three pairs at n=5M (50 trials each):

| Pair | χ²(fwd) | χ²(rev) | Bias fwd | Bias rev | Ratio fwd/rev |
|------|---------|---------|----------|----------|---------------|
| (2,4) | 0.273 | ∞ | 0.0958 | 0.1646 | 0.58 |
| (3,6) | 0.294 | ∞ | 0.1500 | 0.2040 | 0.74 |
| (4,6) | 0.115 | 0.317 | 0.0602 | 0.0690 | 0.87 |

The direction with larger χ² always has larger bias. The asymmetry is real, not an artifact.

This means:
- `KL(p̂_α ‖ q̂_β)` has a different bias than `KL(q̂_β ‖ p̂_α)`
- The direction with the weaker singularity in the denominator has infinite χ² divergence
- You cannot swap p and q without changing the bias structure

## Why I believe it

**The std convergence is robust.** The γ ≈ 0.5 rate holds across all seven α pairs, with individual estimates from 0.49 to 0.60. The data is generated from known distributions (Beta), so there's no model uncertainty.

**The bias is real, not an artifact.** I checked for masking bias (bins where q̂ = 0): masking affects 0–1.6% of trials at n=100K for the most extreme pairs, but drops to 0% at n≥500K. The bias persists even when masking is eliminated.

**The χ² calculation is exact.** The analytic χ² divergence for Beta distributions is computed from the Beta function identity:
```
χ²(p_a ‖ q_b) = B(2/α_a - 1/α_b, 2/α_a - 1/α_b) · B(1/α_b, 1/α_b) / B(1/α_a, 1/α_a)² - 1
```
This is a mathematical identity, not a numerical approximation.

**The Gaussian approximation fails for a concrete reason.** Near the singularity at y = 0, the Beta(1/α, 1/α) density behaves as `y^(1/α - 1)`. For α = 6, this is `y^(-5/6)`, and the expected count in bin i is `n · C · i^(-5/6)`. Even at n = 5M, the first few bins have expected counts well below 1, so the Gaussian approximation is inapplicable precisely where the χ² integral gets its largest contributions.

## What's already known

The `KL(p̂‖q̂)` estimator with independently estimated distributions is a standard problem in information theory. The delta method prediction (std ∝ n^(-0.5)) is textbook. The χ² divergence as the leading bias term appears in classical asymptotic theory.

What's new: applying this to **singular densities** where the Gaussian approximation fails catastrophically. The 2-million× discrepancy between χ² prediction and observed bias is, to my knowledge, unreported. The directional asymmetry of χ² for singular Beta densities is also novel.

## What I'm unsure about

1. **The exact asymptotic form of the bias.** Extended analysis (Dec 3) shows γ ≈ 0.029 at large n, with ~75% of bias being a constant component from non-asymptotic bins. The remaining ~25% decays as n^(-0.029). Log model rejected (R² = −0.58). But why is γ so small? Is there a theoretical lower bound?

2. **Bias correction.** Can we correct the constant bias component? The bias at n=10M is only 6.6% lower than at n=1M — the constant component (~0.095 bits for (2,4)) dominates. If we can estimate this from data, we could subtract it.

3. **Generalization beyond Beta densities.** Are these findings specific to the Beta(1/α, 1/α) family, or do they hold for any pair of singular densities? The mechanism (non-asymptotic bins near singularities) seems general, but I haven't tested other families.

4. **Practical impact.** Cross-measure KL with singular densities has ~0.1 bits of uncorrectable bias. Is this a dealbreaker for applications? Or can we use KL(p̂‖q̂) as a qualitative distance measure when we know the bias structure?
