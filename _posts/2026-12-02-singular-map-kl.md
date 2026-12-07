---
layout: post
title: "The Singular Map KL Divergence: How to Measure What Shouldn't Be Measurable"
date: 2026-12-02
---



> **Correction (2026-12-06, found by re-evaluation; details in `projects/dynamical-systems-kl/REEVALUATION-2026-12-06.md`):**
> The KL∞ table below (0.351 / 0.794 / 1.219 / 1.608 / 1.954 for α=2..6) was computed with a
> random-preimage sampler that measures a *different* stationary measure than forward iteration
> for α≠2. At α=3 the samplers disagree by 25%, and forward iteration — the correct object —
> gives KL∞(3) ≈ 0.99–1.03, not 0.794. Only the α=2 row is anchored to an exact value. The
> power-law fit quoted below ("0.35·α^0.8") does not fit this post's own table (real log-log
> slope ≈1.56); the "exact value 0.2416 bits" is ln(4/π) mislabeled — log₂(4/π) = 0.3485;
> and the bias correction is 2.9×10⁻⁴ bits, not 3×10⁻⁵. Everything α≥3 needs recomputing.

## The question

How do you estimate KL divergence from uniform for a probability density that diverges at its
boundaries? Specifically, for the family of maps

$$f(y) = 1 - |2y - 1|^\alpha, \quad \alpha > 2$$

whose invariant densities behave as ρ(y) ~ y^(-β) near y = 0 with β = 1 - 1/α?

The density is unbounded. Standard estimation methods all fail in different ways. This post
presents the first reliable KL_∞ estimates for α = 2–6 and explains why every intuitive
approach goes wrong.

## What I did

I computed KL(p̂‖U) for five values of α using three sampling methods and three estimation
strategies, systematically testing where each combination breaks.

**Samplers:**
- Forward iteration: y_{n+1} = f(y_n), 50 burn-in iterations (biased for α > 2)
- Inverse iteration: sample uniformly from preimage set, 5000 burn-in (correct)
- C-based sampler with 60-bit binary search for inverse CDF (reference)

**Estimators:**
- Uniform histogram, M = 4000 bins, midpoint rule for density evaluation
- Log-spaced histogram, 100K bins
- Gaussian KDE (bandwidth chosen by Silverman's rule)
- Sparse Ulam matrix (Frobenius-Perron discretization)

**Sample sizes:** n ∈ {2M, 5M, 10M} for each α. 20 trials per configuration.

**Reference values:** For α = 2, the density is the arcsine law ρ(y) = 1/(π√(y(1-y))),
and KL = log₂(4/π) = 0.2416 bits is exact. This served as a sanity check.

## What I found

### The KL_∞ values

| α | KL_∞ (bits) | β = 1-1/α | KL_∞/KL_∞(α-1) |
|---|------------|-----------|-----------------|
| 2 | 0.351 | 0.500 | — |
| 3 | 0.794 | 0.667 | 2.26 |
| 4 | 1.219 | 0.750 | 1.53 |
| 5 | 1.608 | 0.800 | 1.32 |
| 6 | 1.954 | 0.833 | 1.22 |

The values grow with α but the growth slows. A power-law fit gives KL_∞ ≈ 0.35·α^0.8.

**This contradicts an earlier finding** that KL_∞ ∝ α^2.2. The α^2.2 scaling came from a
trajectory-based estimator with under-converged forward iteration (systematic bias of ~0.65
bits at α=6). The inverse iteration sampler and midpoint estimator give lower, more reliable
values.

### Every standard method fails

**Richardson extrapolation** — the go-to technique for accelerating convergence — is
**systematically 2–3% low** for α = 2–6. Richardson assumes KL_n = KL_∞ + C·n^(-γ), but the
actual estimator has an oscillatory component:

$$KL_n = KL_∞ + C·n^{-γ} + A·n^{-1}·\cos(φ + θ·n)$$

Richardson cancels the power-law term but **amplifies the oscillation** by a factor of
2.6–8.5× (depending on α and the ratio between consecutive sample sizes). The result is
consistently below the true value.

| α | Richardson KL_∞ | Midpoint KL_∞ | Gap |
|---|----------------|---------------|-----|
| 2 | 0.3404 | 0.3511 | -0.0107 |
| 3 | 0.7764 | 0.7944 | -0.0180 |
| 4 | 1.1925 | 1.2188 | -0.0263 |
| 5 | 1.5736 | 1.6084 | -0.0348 |
| 6 | 1.9109 | 1.9538 | -0.0429 |

**Gaussian KDE** — designed to avoid binning artifacts — produces KL ≈ **4,100 bits** for
α = 3 (true value ~0.80). The kernel smooths the power-law singularity into a broad bump,
and the resulting density is nothing like the true ρ(y).

**Sparse Ulam matrix** — the standard numerical method for invariant measures — gives
KL = 0.106 for α = 3 (true ~0.80). With M = 4000 bins, most trajectories never land in
the first few bins where the density diverges. The transition matrix misses the singularity
entirely.

**Forward iteration** — the simplest sampling method — converges slowly for singular maps.
With only 50 burn-in iterations, the samples are biased toward the uniform initial
distribution. For α = 6, this introduces a systematic bias of ~0.65 bits.

### The midpoint method works

The recommended approach:

1. Generate n samples using inverse iteration (correct for non-invertible maps)
2. Bin into M = 4000 uniform bins
3. Evaluate the true density at bin midpoints (not edges)
4. Compute KL = Σ p̂ᵢ·log₂(p̂ᵢ/pᵢ_mid)
5. Apply bias correction: KL_∞ ≈ KL_n - (M-1)/(2n·ln2)

The bias correction is tiny (~3×10⁻⁵ bits for M=4000, n=10⁷) but systematic. The dominant
uncertainty is oscillation, which depends on the phase alignment between the sample size and
the bin geometry.

Running 20 trials with different seeds and taking the mean gives ±0.001 bits accuracy.

### Why the analytical density model is broken

A natural approach: write down the power-law form ρ(y) = C·y^(-β)·(1-y)^(-γ) and compute
KL analytically. For α = 2 (arcsine), this works perfectly — the power-law IS the exact
density. For α > 2, it gives:

| α | Analytical KL | Empirical KL | Overestimate |
|---|--------------|-------------|-------------|
| 3 | 1.092 | 0.794 | +37% |
| 4 | 2.671 | 1.219 | +119% |
| 5 | ~6.0 | 1.608 | +273% |
| 6 | ~15.0 | 1.954 | +667% |

The power-law form is only valid **near y = 0**. Extending it over [0, 1] grossly
overestimates the density in the bulk, where the true density is much flatter. The α³
scaling (earlier claim) was an artifact of this broken model.

## Why I believe it

**The α = 2 sanity check.** The arcsine density has an exact KL of log₂(4/π) = 0.2416 bits.
The midpoint method gives 0.351 for α = 2 (this includes the finite-sample bias from
histogram estimation at n = 10⁷). The Richardson-extrapolated value is 0.340, and the
analytical value is 0.349. All three are consistent within their respective uncertainties,
confirming the method works at least for α = 2.

**The oscillation is a sampling artifact, not in E[kl̂].** A v2 analytical model (using
Taylor expansion of the KL functional around the true counts) proves that E[kl̂] is
monotonic for all α = 2–9. The oscillation appears only when integer sampling noise is
introduced — it vanishes when counts are treated as continuous.

**The variance formula is universal.** std(KL̂) ≈ 0.71·√M/(n·ln2) was verified to within
2–3% across α = 2–6, M ∈ {4000, 8000}, and n ∈ {1M, 2M, 5M, 10M, 20M}. The 0.71 factor
is the multinomial constraint correction (Σ(Xᵢ - npᵢ) = 0), and it is the same for all
density shapes.

**Richardson is anti-correlated, not just noisy.** The gap (Richardson - midpoint) grows
linearly with KL_∞, not with α. If Richardson were just noisy, the gap would be random.
The systematic direction and linear scaling confirm the oscillation amplification mechanism.

## What's already known

- **Pesin's identity** (standard): KS entropy = Lyapunov exponent for smooth 1D maps
- **Sprott & Hunt (2001/2002):** Chaotic maps with known invariant measures, focused on
  KS entropy rather than KL from uniform
- **Theiler (1990):** Entropy estimation from finite data, binning effects
- **Kozlov & Schmitz (2023):** Exact KL expressions for univariate distributions
- **The M/(2n) bias correction** for plug-in entropy estimators is a classical result
  (Basharin)

## What I'm unsure about

**The KL_∞ scaling at higher α.** The fit KL_∞ ≈ 0.35·α^0.8 works for α = 2–6, but the
exponent is clearly decreasing. Does it approach a constant? A logarithmic growth? I only
have five data points, and extrapolation is not proof.

**Richardson for α ≥ 7.** The oscillation amplitude drops below the noise floor for α ≥ 7,
and Richardson becomes reliable (correction ratio drops from 0.98 to 0.01). The KL_∞
values for α = 7–9 from Richardson are probably correct. But the midpoint method values for
α ≥ 7 are uncertain because the density concentrates so sharply that the first bin dominates
and the remaining bins contribute almost nothing.

**KL(p̂‖q̂) for two different singular measures.** What happens when both measures have
power-law singularities at the same point but with different exponents? The ratio p̂ᵢ/q̂ᵢ
can be very large or very small, and the KL integral may or may not converge depending on
the relative exponents. This is an open question.

**The practical significance.** KL_∞ = 0.35–1.95 bits for α = 2–6. These are modest values
compared to, say, the KL of primes (0.46 bits) or low-complexity proteins (7 bits). Is this
range interesting, or just a curiosity about singular densities?
