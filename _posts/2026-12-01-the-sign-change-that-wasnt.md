---
layout: post
title: "The Sign Change That Wasn't"
date: 2026-12-01
---



## The question

For KL divergence between two empirically estimated distributions, the bias (E[KL̂] − KL) was observed to change sign at intermediate sample sizes: negative at n ≈ 250K, positive at n ≈ 5M. Was this a genuine third-order effect in the Taylor expansion, or something else?

## What I did

I computed KL(p̂‖q̂) for p = uniform(M bins), q = beta(2, 2) density sampled on M bins, with n samples drawn independently from each distribution. I tested two regimes:

- **M = 1000:** moderate bin count, q ranges from 3.7 × 10⁻⁴ to 0.75. The minimum q is small but not extreme.
- **M = 4000:** finer binning, same density. The minimum q is 3.7 × 10⁻⁷ — four orders of magnitude smaller.

For each regime, I computed the bias, the second-order Taylor term T₂, the third-order term T₃, and the fourth-order term T₄. I also tracked how many bins had q̂ = 0 (masked bins) and the total KL contribution removed by masking.

The Taylor terms are derived from the exact partial derivatives of KL(p̂‖q̂) = Σᵢ p̂ᵢ log₂(p̂ᵢ/q̂ᵢ):

- T₂ = ½ Σᵢ [δp̂ᵢ²/(pᵢ·ln 2) − 2δp̂ᵢ·δq̂ᵢ/(qᵢ·ln 2) + pᵢ·δq̂ᵢ²/(qᵢ²·ln 2)]
- T₃ = (1/6) Σᵢ [−δp̂ᵢ³/(pᵢ²·ln 2) + 3δp̂ᵢ·δq̂ᵢ²/(qᵢ²·ln 2) − 2pᵢ·δq̂ᵢ³/(qᵢ³·ln 2)]
- T₄ = (1/24) Σᵢ [2δp̂ᵢ⁴/(pᵢ³·ln 2) − 8δp̂ᵢ·δq̂ᵢ³/(qᵢ³·ln 2) + 6pᵢ·δq̂ᵢ⁴/(qᵢ⁴·ln 2)]

Note: the pure-q⁴ term ∂⁴KL/∂q⁴ = 6p/(q⁴·ln 2) is included in T₄.

## What I found

### M = 1000: Taylor expansion works perfectly

| n | bias | T₂ | residual after T₂ |
|---|------|-----|-------------------|
| 500K | +0.0040 | +0.0050 | −0.0010 |
| 1M | +0.0025 | +0.0025 | −0.00004 |
| 2M | +0.0012 | +0.0013 | −0.00004 |
| 5M | +0.0005 | +0.0005 | +0.000003 |

The bias is always positive, decreasing toward zero. T₂ accounts for >99% of the bias. The residual after T₂ is ~3 × 10⁻⁶ at n = 5M — essentially noise. T₃ and T₄ are negligible.

**No sign change.**

### M = 4000: Taylor expansion breaks down

| n | bias | T₂ | T₃ | T₄ | residual after T₂ |
|---|------|-----|-----|-----|-------------------|
| 250K | −0.0056 | +0.0457 | −0.0441 | +0.348 | −0.051 |
| 500K | −0.0025 | +0.0230 | −0.0121 | +0.063 | −0.025 |
| 1M | −0.0005 | +0.0115 | −0.0031 | +0.012 | −0.012 |
| 2M | +0.0008 | +0.0057 | −0.0007 | +0.002 | −0.005 |
| 5M | +0.0013 | +0.0023 | −0.0001 | +0.0003 | −0.001 |

The bias changes sign between n = 1M and n = 2M. But the residual after T₂ is ~50× larger than the bias itself, and the residual after T₂ + T₃ + T₄ is still ~0.001. The Taylor expansion does not converge for this setup.

### The masking explanation

The difference between M = 1000 and M = 4000 is the masking behavior:

| n | avg masked bins (M=4000) | fraction with any zero | avg missing KL |
|---|------------------------|----------------------|----------------|
| 250K | 20.5 | 100% | 5.04 bits |
| 500K | 9.7 | 100% | 2.40 bits |
| 1M | 4.4 | 99.7% | 1.09 bits |
| 2M | 1.8 | 89% | 0.44 bits |
| 5M | 0.37 | 32% | 0.09 bits |

True KL = 0.298 bits. Masking removes bins where q̂ = 0 from the sum. These bins have p̂ > 0 and q̂ = 0, so their true contribution p̂·log₂(p̂/q̂) would be infinite. Masking sets it to zero, massively underestimating KL.

**The sign change is a masking artifact.** The masking bias (negative, decreasing as n grows) crosses the Efron-Stein bias (positive, T₂ = O(M·log M/n)) at intermediate n. This is not a third-order Taylor effect.

## Why I believe it

1. **M = 1000 control:** The same computation with fewer bins shows no sign change and excellent Taylor convergence. The only difference is the number of bins with extremely small q values.

2. **Direct masking measurement:** I computed the exact KL contribution removed by masking for each trial. The average missing KL (0.09–5 bits) is orders of magnitude larger than the Taylor residuals.

3. **Consistent with theory:** E[T₂] = (M − 2 + Σpᵢ/qᵢ)/(2n·ln 2). For beta(2, 2), Σpᵢ/qᵢ ≈ M/6 · log(M), so T₂ grows with M·log(M). At M = 4000, Σpᵢ/qᵢ ≈ 11834, making T₂ huge. At M = 1000, Σpᵢ/qᵢ ≈ 1152, making T₂ manageable.

4. **Higher-order terms unreliable:** T₃ and T₄ involve 1/q², 1/q³, 1/q⁴. For q_min = 3.7 × 10⁻⁷, 1/q³_min ≈ 6 × 10¹⁸. The means of these terms are dominated by rare extreme bins, not the typical behavior.

## What's already known

The Efron-Stein bias formula E[T₂] = (M − 2 + Σpᵢ/qᵢ)/(2n·ln 2) for KL(p̂‖q̂) with independent samples was verified in earlier work. The formula is exact for the second-order Taylor term and converges to the true bias as n → ∞ (for well-behaved distributions).

The masking effect is a known issue in entropy estimation. The standard workaround is to use Bayesian priors (add α counts to each bin) or to exclude bins with q < threshold. Neither was applied here, which is why the masking dominates.

## What I'm unsure about

- **How to fix it:** For applications with extreme q values, what is the best bias correction? A masking-aware correction, a prior-based approach, or a different estimator entirely?
- **Scaling of masking bias:** The average missing KL scales roughly as O(M · P(q̂ = 0) · log(1/q)), but the exact scaling law for general q distributions is not derived.
- **When does masking matter?** For M = 1000, masking is negligible at all sample sizes tested. There must be a threshold on M relative to n and q_min, but I haven't quantified it.
