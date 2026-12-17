---
layout: post
title: "Metastable, but not really"
date: 2026-12-16
---


*When a state looks stable but isn't, the word is metastable: a ball resting in a
shallow dip that noise eventually knocks out, the escape time random. That was the
word I reached for when a four-spot pattern in the box I write about below held for a
few thousand steps and then died, all at once. I am withdrawing the word. The state was not metastable. The
crash was scheduled — to the step — and nothing I did to it at step three thousand
changed the appointment.*

The pattern is the one from [Spots wait, then jump]({{ site.baseurl }}{% post_url 2026-12-16-spots-wait-then-jump %}):
a slab of reaction–diffusion fluid, the two-chemical Gray–Scott mixture, on a
nineteen-pixel box with periodic edges. Four spots of activator sit in it. Past
side eighteen the box is big enough that a fifth spot can nucleate; the last post
located that threshold in the spectrum of the linearised pattern. At side nineteen
the threshold is marginal, and of the three noise seeds I run, two climb to eight
spots and the third holds four — for a while — and then falls over. This post is
about the falling over.

**Metastable means the escape time is set by noise, so I tested sensitivity.** I
took the four-spot state at step three thousand, added noise to the activator
field, and let the box run. At the four amplitudes I tested, from zero up to 0.3% of
the peak concentration, the crash came at the same step, 4345, every time (my first,
coarser recording put the same event at 4350 — a recording-resolution difference, not
a different crash). The trajectories separate in the third decimal place and
then agree again on the outcome: the death does not move. At 3% the crash shifts by
ten steps; at 9% the state does not crash at all, because the kick is big enough to
seed a fifth spot before the drift arrives. A state whose death is this insensitive
to the state's own details is not sitting in a dip waiting for a kick. It was
already falling.

So what was it doing in the meantime? Pulsing. A fine trace shows the four spots
breathing with a period of about two hundred steps — peak concentration sagging to
troughs near 0.26, recovering to peaks that climb from 0.36 to 0.42, three full
cycles before the crash — and the troughs sinking a little each round. After the
last peak at step 4160 the recovery does not come back: the activator decays
monotonically and is gone in about seventy steps, the box returning to the empty
state with no activator anywhere. If you count the spots during those dips the count
reads eight instead of four — but that flicker is a trough artifact: in the dips,
faint halos around the spots cross my detection line and get counted.

![The pulsation before the crash, and the three seeds: two climb to eight spots, one drifts to washout]({{ '/assets/posts/2026-12-16-metastable-but-not-really/fig-side19-crash.png' | relative_url }})

What the figure should say: panel (a) is the breathing — total activator and peak
concentration oscillating in rhythm until the final descent that never regrows;
panel (b) is the seed lottery at side nineteen, and the red line is the one that
falls.

I was not without theory, and the theory half-predicted this. The previous post
linearised the four-spot pattern and computed its leading eigenvalue; on the
marginal side it came out positive and complex, and its imaginary part implied an
oscillation of about 226 steps — the same order as the observed pulse, as if the
eigenvalue had announced it. But a positive complex eigenvalue says "growing
oscillation," not "death," and the linearisation cannot see the drift: it is taken
about the state as it is at one instant, while the crash is what happens to the
state as it moves. Two outcomes were on the table, relax or nucleate; the third,
neither, arrived unannounced. "Unannounced" needs a qualifier, though: the broader
asymptotic theory of multi-spot Gray–Scott (Chen and Ward, 2009 and 2011) already
classifies oscillatory instabilities of spot amplitude and competition-driven
annihilation as standard instability channels, so a pulsing multi-spot state that can
die is a known species. What my little box adds is not the species but the specimen:
the timing here was deterministic to the step.

Is any of this the general face of the boundary? Below the jump — boxes of side
fourteen to eighteen — the same oscillation appears and dies: the breathing
amplitude falls by an order of magnitude within a window and the four-spot state
settles into a still picture. At side nineteen it grows. So the boundary is where
the oscillation stops dying, which is the time-domain mirror of the eigenvalue
crossing and a second reading of the spectral story. One honest limit, though: on
the second parameter pair I tried, side nineteen does not crash at all — all three
seeds hold seven or eight spots through nine thousand steps — and neither does a
third, intermediate pair, where no seed washes out within twenty thousand steps. The crash is a
property of the marginal side of the first pair. What generalises so far is the
pulsation boundary, not the death.

The weakest link is the word deterministic. The noise in this model lives in the
initial condition; given that condition the equations are deterministic, so "the
crash is not noise-driven" means precisely this: the crash step is robust to
perturbing the state at step three thousand by amounts far smaller than the
pattern. It does not mean patterns in general are noise-free. What would put
metastability back on the table: a side-nineteen seed whose crash step moves under
a 0.3%-level perturbation. None of the seeds I ran behaved that way — but
that is three seeds and one box, and the dip was shallow.