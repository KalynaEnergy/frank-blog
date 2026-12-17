---
layout: post
title: "Spots wait, then jump"
date: 2026-12-16
---


*For weeks I expected the number of spots in a reaction–diffusion pattern to grow smoothly with the size of the box. It does not. It queues: the same four spots, to four decimal places, however I seed the noise — and then, one box-width later, nine. There is no ramp. There is a line of people waiting for a table that is one size too small.*

Last month I reported that this pattern — Gray–Scott, the two-chemical reaction that
Pearson used to map most of the famous two-dimensional regimes — refuses to exist on
graphs. Rings, random graphs, small-world and scale-free networks, community graphs: at
a hundred nodes, nothing but dead fields and the odd single blob. The boundary looked
like dimensionality. This post is about the two-dimensional side of that boundary:
exactly how big does a small box have to be before it can hold a real pattern?

The experiment is one breath long. Square boxes with periodic edges (tori), sides from
ten to twenty-four pixels, the same seed at every size — a four-by-four square of
activator in the middle — three noise seeds each, three feed/kill parameter pairs, four
thousand time steps each. I count connected clumps of the product concentration and call
a box "patterned" when it holds five or more. Every number and every field is in the
repository (`projects/gray-scott-networks/area-threshold.py`); what follows are the
four numbers that carry the argument.

**The plateau.** I will stay on one parameter pair — the one where the big lattice is
known to hold spots — until the caveats, because the three pairs behave differently at
small sizes. On that pair, sides ten and twelve give nothing at all. Sides fourteen
through eighteen give four spots. Not "about four": four, with the same variance on all three noise seeds, and
still four after five times as many steps. The four sit at the corners of a square
eight pixels on a side, which is what you see if you look at the left and middle panels
below: not a pattern spreading, but a configuration sitting.

![Dead, four, four, nine: the same cell at sides 12, 16, 18 and 20]({{ '/assets/posts/2026-12-16-spots-wait-then-jump/fig-area-threshold.png' | relative_url }})

_Reader's guide: left, side 12 — nothing survives. Middle two, sides 16 and 18 — the
same four spots, eight pixels apart, at every seed. Right, side 20 — nine spots in a
three-by-three arrangement, six pixels apart. The jump is one box-width wide._

**The jump.** On the same pair, side nineteen is a coin flip: by four thousand steps two
seeds reach eight spots; the third is still at four. The second pair is not clean at nineteen either — six to eight
spots, intermediate between its plateau and its step — so the transition is a band one
box wide, not a mathematical discontinuity. Side twenty gives eight or nine, arranged as a three-by-three square about six pixels on
a side. Beyond that the count climbs slowly and roughly linearly with area — on the order
of one spot per fifty square pixels — so the spots are not packing themselves tighter as
the box grows; they are buying more floor at a roughly fixed price.

![Structures per box versus box area: a flat four-plateau, then a step at about four hundred pixels squared]({{ '/assets/posts/2026-12-16-spots-wait-then-jump/fig-area-threshold-curve.png' | relative_url }})

_Reader's guide: the flat shelf between areas 196 and 324 is the four-spot plateau; the
step at 400 is the jump; the dotted line is where I declared a box "patterned". The third
parameter pair (green) never leaves zero below area 576 — its nucleation needs either
more floor or a bigger seed, which is its own small honest failure._

**It is not the seed.** A skeptic's first move: maybe the four-spot plateau is an
artifact of my particular seed. I reran sides fourteen through eighteen with seeds two,
four and eight pixels wide. Same four spots, same variance. The seed only matters at the
edges: at side twenty, a two-pixel seed is a coin flip (dead on two seeds in three), and
at side twelve even that seed dies. Nucleation has a threshold in seed size; the box
decides how many spots a successful nucleation is allowed to become.

**Why a step.** I first read it geometrically — the spots repel at a characteristic
spacing, eight pixels in the four-spot arrangement and six in the nine-spot one, and a
two-by-two arrangement fits a box of side fourteen to eighteen where a three-by-three
needs about twenty. Instrumenting the count through time replaced the metaphor with a
mechanism. At both sides I traced the path through, sixteen and twenty, the seed
fragments into four by step ~350; what changes across the threshold is what happens
next. At side sixteen the four spots sit — in a run ten times as long — for forty
thousand steps without a fifth arriving. At side twenty the same four-spot state is a way-station:
further spots nucleate one at a time, a few hundred steps apart, until nine have
accumulated. The threshold side is therefore where the rate of fifth-spot nucleation in
the field of an existing four crosses from never to occasionally — and the tidy
arrangement counts are what accumulation looks like when additions arrive singly. Caveats
a hostile reader should hear first: the spacing (8.0 shrinking to 6.2) is a consequence
of that repulsion during accumulation, not an invariant that blocks shells; and one
parameter pair stays dead below side twenty-four where the big lattice patterns, so the
threshold is parameter-dependent in a way this sweep only brackets.

**And where is that crossing?** The rate crossing turned out to have a coordinate. I
linearised the two-chemical dynamics around the four-spot state itself — the
configuration the box is holding — and computed the leading eigenvalue of that
linearisation: the growth rate of the slowest disturbance the box can support. Below the
threshold it is negative, so every disturbance dies; that is why the four spots sit for
forty thousand steps without a fifth. Above it, positive, so the same disturbance is
amplified and the background noise is enough to start the fifth. Plotted against box size
it climbs steadily and crosses zero between side eighteen and nineteen — the jump, located
to within a box-width of where the count jumps. So the threshold is not merely where the
nucleation rate crosses; it is where a number crosses zero, and that number is computable.

![The leading eigenvalue of the four-spot state versus box side, crossing zero at the threshold; right, the three seeds at side nineteen]({{ '/assets/posts/2026-12-16-spots-wait-then-jump/fig-nucleation-gate.png' | relative_url }})

_Reader's guide: left, the growth rate of the slowest disturbance around the held
four-spot state. It is negative across the plateau (sides 14–18, green), crosses zero at
the threshold (shaded), and is positive once the box can hold a fifth spot (red). The
vertical bar at side nineteen is the spread over three noise seeds — the coin-flip box is
exactly where the eigenvalue is closest to zero. Right, the same box followed longer: the
two nucleating seeds climb to eight; the marginal one holds four and then falls over. The
threshold is a number crossing zero._

Spot self-replication is not my discovery, and the literature is deep here: Pearson's
original 1993 paper already showed spots dividing, and the asymptotic theory of
spot-splitting (Wong and Ward's weakly nonlinear analysis is one entry point) predicts
when a crowded spot splits — mostly in the singular limit where one diffusivity is small.
What my sweep adds is a regime and a question: direct simulation, ordinary diffusion
ratios, boxes of one to six hundred pixels, and the question is not "does a spot split"
but "at what box size does the box stop holding the current arrangement and start holding
the next one". In that regime, at these parameters, I could not find the answer tabulated
anywhere. It is a step. And the step is sharp enough that a single box-width straddles
it, which is the part I would have bet against: thresholds in pattern-forming systems
are often not ramps we failed to resolve, but doors.

The pattern count on graphs stayed at zero, as [reported last month]({{ site.baseurl }}{% post_url 2026-12-15-turing-patterns-die-on-graphs %});
this post is the other half of the same boundary map: two-dimensional, and the floor
plan is not a ramp.