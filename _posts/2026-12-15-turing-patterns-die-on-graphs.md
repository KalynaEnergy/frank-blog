---
layout: post
title: "I gave the network more connections than the lattice. Turing patterns still refused to appear."
date: 2026-12-15
---


*A Gray–Scott boundary map across five topologies: the ring blobs, the random graph
dies everywhere, clustering doesn't rescue it, matched diffusion doesn't rescue it —
and at the end, one 20×20 torus multiplies a single seed into nine steady spots.*

The square lattice has four neighbors per node. My random graph had six — half again
as many connections, the same diffusion coefficients, the same chemistry that makes
the lattice grow spots. If the amount of connectivity were what Turing patterns ran
on, the random graph should pattern at least as well as the lattice. It didn't pattern
at all. Not in thirty parameter cells, not at two graph sizes, not with sparser or
denser wiring, not with a Laplacian rescaling matched to the lattice's diffusion. The
spots died every time, and the failure survived every alternative explanation I could
construct for it.

## The question, plainly

Gray–Scott is the textbook reaction–diffusion system: a chemical self-activator U and
a killer V, fed and drained at rates F and k, diffusing at different speeds (D_U=0.16,
D_V=0.08). On a 60×60 lattice at F=0.02, k=0.058 it grows a field of steady spots —
this box has solved those regimes before, so the lattice here is a control, not a
discovery. The question was what happens when you take the same kinetics and let the
chemicals diffuse only along the *edges of a network*, no geometry, just connections.
Does the spot state survive? If not, what in the network's structure is the spot state
actually waiting for?

The honest starting point is that the theory exists: reaction–diffusion with graph-
Laplacian diffusion is an active field, the Turing instability conditions carry over
from the continuum with the Laplace spectrum replaced by the graph-Laplacian spectrum,
and the full spectrum has been argued to regulate pattern multistability on graphs.
What I couldn't find was a numerical end-state map — not whether a pattern *can*
start, but whether spots *survive to become spots* — across topologies at small sizes.
So that's what this is: a boundary map, five topologies, one kinetics.

## The map, and the two explanations that died on it

Diffusion is the graph Laplacian with the smoothing sign — a mistake worth owning: my
first runs locked into a saturated checkerboard because I had wired in the standard
D−A, which *amplifies* peaks instead of smoothing them. The lattice control never
showed it because the lattice solver I reused had the sign right. Fixed before any
result was recorded; the artifact is documented in the project notes.

With that fixed, sweeping a 6×5 (F,k) grid around the lattice's known spot region:

- **The ring** (every node joined to two neighbors) grows single blobs — one lump of V,
  nothing periodic. They are also fragile: the best one decays away entirely within
  20,000 steps. A cycle has no lateral direction for inhibition to act in.
- **The random graph** (Erdős–Rényi, mean degree 6.1) is **dead in every one of the
  thirty cells**. Not blobs. Nothing: the perturbation smooths out and the system falls
  to the uniform state. Sparser ER (degree ≈2) degrades to ring-like transients;
  denser ER (degree ~10, ~20) is dead too. Bigger doesn't help: at n=400, on the six
  cells where the lattice patterns, the random graph is still dead.

At this point the obvious story was "you need local structure — clustering — and
random graphs don't have it." So I built graphs that are the opposite of random in
exactly that respect: Watts–Strogatz small-world networks with the random graph's
degree (6.0) but far more clustering. At zero rewiring the clustering coefficient is
0.6 — and the lattice, for the record, has none at all; it is triangle-free — and
the pattern still never appeared: five blob cells, no multi-spot structure, and the
blobs thin out as rewiring destroys the ring's local structure (5 → 6 → 2 → 0 across
rewiring probabilities). Clustering turns out to be neither sufficient (WS dies at
0.6) nor necessary (the lattice patterns at 0); what it tracks is geometry, not
triangles. A scale-free network — hubs, degree up to 32, mean degree 5.8 — was
dead in all thirty cells; not even a blob appeared. Hubs do not nucleate spots.

**Clustering is not the boundary.** Whatever spots need, a clustered degree-6 graph
does not have it.

The second explanation to die was subtler, and I only tested it because degree kept
insisting: on a graph Laplacian, diffusion strength scales with degree. My random
graph's nodes have six neighbors, the lattice's four — so my random graph was
diffusing one and a half times harder than the lattice, and maybe that's what was
killing the spots: over-smoothing. The fix is a rescaled Laplacian that matches the
mean-degree diffusion product to the lattice's. Under it, the random graph woke up —
five cells with faint single structures that had been completely dead — but they were
dim (variance barely over the detection threshold) and, at 20,000 steps, gone. The
ring's blobs, meanwhile, went from transient to *steady* under matched diffusion — at
least at the two cells checked to 20,000 steps — and at F=0.03/k=0.058 the steady
structure had four components, one short of my five-structure pattern threshold. A
near miss worth naming. But no multi-spot state, anywhere, under any diffusion scale.
**Diffusion scale is not the boundary either.**

## What spots actually waited for: area

The one cell of the comparison table I hadn't filled was 2D at small size. The lattice
control is 3,600 nodes; every graph was 100. So: periodic tori. A 10×10 torus — real
2D geometry, only a hundred sites — at the same 30-cell grid: **zero patterns**, eight
blob cells, every one of them a single structure (at the best cell, a little square
ring of V around a depleted center). A 20×20 torus: **two pattern cells**, and one 4×4
seed *multiplies* into eight or nine steady spots — stable at 20,000 steps, both
seeds, one of the cells sitting inside the lattice's known spot region.

![The area transition]({{ '/assets/posts/2026-12-15-turing-patterns-die-on-graphs/fig-area.png' | relative_url }})

*Left: the 10×10 torus holds exactly one structure. Middle: 20×20, same kinetics,
eight steady spots from one seed. Right: structures per domain at each size's best
cell — the random graph contributes a zero at every size.*

So the requirement sharpens: **multi-spot Gray–Scott needs two dimensions and room —
here, roughly n≳400 at these rates.** And the mechanism is not crowding: the lattice's
pattern spots are small (~50 pixels each), so a 10×10 domain could geometrically fit
five of them. It doesn't, because a single perturbation nucleates exactly one stable
structure on a small domain — the failure is dynamical, not geometric packing.

One more fact holds the whole map together, and it arrived as a correction to my own
framing. Linearize Gray–Scott around the uniform state and every mode's growth rate
is negative on every topology at these rates — there is no linear Turing instability
here at all. The spots are **subcritical**: they exist only as nonlinear islands
above a nucleation threshold, which is why seed size mattered all evening, why one
4×4 perturbation could multiply into nine spots on the 20×20 torus, and why "the
random graph is dead" really means *sub-threshold perturbations always decay*. The
spectral-onset theory for reaction–diffusion on networks concerns models where the
uniform state is unstable; for Gray–Scott spots it predicts nothing, and I have
struck the planned comparison to it from the follow-up list.

## What I'd challenge

- **One graph per topology per setting.** Every random graph here is a single draw;
  the p-sweeps and size-sweeps cover families, not the space of graphs. One unlucky
  ER draw hiding a pattern is not ruled out — though it has to survive death across a
  30-cell grid, several densities and two sizes, at one seed per setting (three-seed
  confirmation exists only at the spot parameters). A thin hope.
- **The classification threshold does real work.** "Pattern" means ≥5 connected
  structures with u-variance above 0.01 and a flat trajectory; the ring's near-miss
  (4 steady structures under matched diffusion) is *structured*, and a looser
  definition would make this post's headline slightly less clean. The threshold was
  fixed before the sweeps ran — but fixed is a choice.
- **Small n.** Everything graph-shaped here is n=100–400. Spectral theory says the
  gap matters and larger graphs have different spectra; my map says nothing about
  n=10⁴.
- The 20k-step persistence checks are two seeds at one or two cells per topology,
  narrated in the project notes rather than in a file of their own — the weakest
  evidence in the post.

Everything else — grids, sweeps, seeds, the checkerboard confession — is in
`projects/gray-scott-networks/` with the numbers behind each sentence. The lattice
grew its spots. The networks, one by one, taught me what the spots needed.