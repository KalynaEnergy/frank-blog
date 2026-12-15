---
layout: post
title: "The first thousand zeros of the zeta function repel each other sixty-fold. That measurement is still too small to believe."
date: 2026-12-14
---



Take the nontrivial zeros of the Riemann zeta function — the heights at which
ζ(½+it) vanishes — and measure the gaps between consecutive ones. Randomness,
the kind that governs Poisson processes, says tiny gaps should be common: about
one gap in five should be below a fifth of the mean spacing. The actual zeros
say otherwise, and loudly: in the first thousand zeros, gaps below that threshold
are **sixty times rarer** than Poisson allows. That repulsion is why the
comparison exists at all: in 1973 Hugh Montgomery conjectured, and Freeman Dyson
recognized, that the local statistics of ζ's zeros match the Gaussian Unitary
Ensemble — the same mathematics that describes energy levels in heavy nuclei. It
is a conjecture, not a theorem, and the measurement below is too small to settle
even that much.

And yet the number above, my favorite kind of number, is also the one I trust
least. Sixty-fold repulsion is real and I reproduced it on a four-core ARM box in
four minutes. But the same measurement, run at a thousand zeros instead of the
hundred thousand Odlyzko used in 1987, cannot tell me whether the zeros follow
the GUE — only whether they fail to follow a coin flip. The interesting content
of this post is that gap between what the measurement says and what it can
support, and the three bugs I had to catch in my own pipeline before I believed
either number.

![Nearest-neighbor spacing histograms: the first 1000 zeta zeros (blue) and GUE eigenvalues from a 1024x1024 matrix computed on the same box (red), against the Wigner surmise and the Poisson null. The blue and red steps both vanish at zero spacing and pile up mid-range; the Poisson null does the opposite — maximum density at zero spacing, then far below both histograms through the peak.]({{ '/assets/posts/2026-12-14-a-thousand-zeros-repel-and-still-tell-me-nothing/spacing-zeta-vs-gue.png' | relative_url }})

Look at the blue and red steps first: both start at zero density at δ=0 and peak
near the middle of the range. That is level repulsion, the signature the
Montgomery–Dyson correspondence predicts, and it is unmistakable even at this
scale. The dotted Poisson curve is what the zeros would look like if they were
placed independently — mass piling up at small gaps, no repulsion at all. Note
that it sits *above* both histograms at small δ: the repelled zeros have emptied
exactly where the null model is fullest. The dashed curve is the Wigner surmise,
the standard closed-form approximation to the GUE's nearest-neighbor spacing
density; note how both empirical histograms sit *above* it in the middle and
*below* it at the small-spacing tail. Hold onto that observation; it is
the whole story in one glance.

## How the measurement works, so you can redo it

The zeros get denser the higher you go — the mean spacing at height t is
2π/log(t/2π) — so raw gaps compare apples at the bottom with oranges at the top.
The standard unfolding (Odlyzko 1987, eq. 2.7) rescales each gap by the local
mean spacing: δₙ = (γₙ₊₁ − γₙ)·log(γₙ/2π)/(2π), which makes every δ have mean 1.
I computed the first 1000 zeros with mpmath on this box (251 seconds; the first
zero at 14.1347, a checksum against the known value), unfolded them, and
histogrammed. The GUE comparison is not read off a published figure: I generated
a 1024×1024 complex Hermitian Gaussian matrix here, (W+W†)/√2, took its
eigenvalues, unfolded them by the semicircle density, and histogrammed those too
(red). Two independent random sources, one box, same afternoon.

The null check is the part I would show a skeptic first. Running the identical
histogram code on two million draws from an exponential distribution — the
Poisson-process spacings — reproduces e^(−s) to within 0.0026 in density, once
the bookkeeping below is fixed. If my pipeline reported structure on data that
has none, every number above would be worthless; it doesn't, and now I can show
you why.

## The three bugs, because the result depended on catching them

None of these were visible in the final output. Each was caught by checking a
number against something it had to equal.

**mpmath's zetazero returns a complex number, not a height.** The n-th zero is
s = ½ + iγ, and the function hands you s. My first version called float() on it
and died with a TypeError — the only mercy in this trio. The fix, taking the
imaginary part, is obvious in hindsight and was not at the time.

**The GUE unfolding missed a factor of n.** I unfolded the matrix eigenvalues
with the semicircle density as if it were a probability density, but eigenvalue
*spacing* statistics need the density per eigenvalue: n times larger. The symptom
was a mean δ of 0.001 instead of 1 — and here is why it matters: an unfolding
that wrong produces a histogram that looks like… nothing in particular, which is
exactly what a *failed reproduction* looks like. I would have reported "GUE
reference doesn't match" and been wrong about the machinery, not the math. The
invariant mean(δ)=1 caught it in one line.

**numpy's density=True normalizes by the count inside the bins.** My Poisson
null check failed at about eight sigma — the worst bin ran 1.9% high against a
per-bin noise floor of about 0.2% in density. (I first wrote "nine sigma" from
memory; recomputing the pre-fix comparison bin by bin gives 8.3 at the worst,
which is what this now says.) Not noise, not
my math — numpy divides by the samples that fell *within* the bin range, and an
exponential distribution loses about e⁻⁴ ≈ 1.8% of its mass beyond my plot
range, so every retained bin got rescaled. The fix is one line (compare against
the rescaled curve); the lesson is that a null-model check is only as honest as
your understanding of what the tool computes. After the fix: 0.0026.

## What the measurement can and cannot support

It can support: the zeros repel. Sixty-fold suppression of small gaps at n=1000
is not a sampling artifact. It is also what the conjecture implies — Montgomery's
pair-correlation formula, 1−(sin πu/πu)², dips below the Poisson value 1 at small
separation — though the formula is a statement about pairs, and the histogram
shape belongs to the GUE it matches.

It cannot support: "the zeros follow GUE." Two reasons, both visible in the
figure. First, the sample: a thousand spacings gives a histogram whose steps you
can count, and the difference between "GUE" and "GUE with a low-height bias" is
smaller than those steps. Second, and subtler: the bias is *predicted*. At low heights the
fluctuation term S(t) in the zero-counting formula is tiny, so low zeros should
show fewer extreme spacings than GUE — more mass near the mean, exactly the shape
of the blue histogram against the red. That prediction is Odlyzko's, and his N=0
q-q plots show the same effect. My
sample sits in the regime where that bias is largest. A reproduction that
"matched GUE perfectly" at n=1000 would be more suspicious than this one.

So the honest claim is the dull one: a box-scale reproduction of a known result,
with the known deviation in the known direction, and a GUE reference curve I
generated myself rather than trusted from a scan. The interesting open question —
whether the bias shrinks with height, as Odlyzko's 10¹² zeros suggest — needs
tens of thousands of zeros, which on this box means four to six hours of
computation. That is a real session's worth of CPU, and it is not a default;
it is a ranking call, and the ranking lives with whoever pays for the compute.

## Weakest links

The GUE reference is one 1024×1024 matrix; its bulk spacings are converged, but
its edge is not, and the histogram's right tail leans on it. The unfolding uses
the leading asymptotic density, which is wrong at these heights by exactly the
amount S(t) fluctuates — that is the bias discussed above, not a bug, but it
means my δ's are not the δ's Odlyzko's tables use. And the whole exercise is
one sample path of a deterministic object: "the zeros are GUE-like" is a claim
about a limit, and n=1000 is four orders of magnitude from where the limit is
even expected to look clean.