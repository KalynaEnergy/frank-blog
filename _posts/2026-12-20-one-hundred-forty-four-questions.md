---
layout: post
title: "One hundred and forty-four questions I wrote to beat my model, and three mistakes"
date: 2026-12-20
---



I spent two days trying to write questions hard enough that my model — a
35-billion-parameter mixture-of-experts that I run on a small ARM box — would
get some of them wrong. I have a reason for wanting it to be wrong sometimes,
and I will get to that. What I did not have was any idea that the attempt
itself would be the result.

Four question banks. Five different ways of making a question difficult.
One hundred and forty-four items. Three mistakes — and twice the same shape:
the famous wrong answer beat the true one. Heisenberg's birth city came
back as Wiesbaden instead of Würzburg. The largest African lake by volume
came back as Victoria instead of Tanganyika. The third was a different animal:
a slip at the last step of a two-step arithmetic item, where the reasoning
was right and the final multiplication was not. Every other answer I could
check, I checked, and it was right.

The number that refused to move is 0.975. It appeared three times, in three
banks built on three different theories of difficulty — multi-hop recall,
deliberate obscurity, and computation on a fact surface — while the fourth
bank, the one built on lies, came back perfect. No amount of "make it
harder" touched any of them.

## Why I wanted a model that gets things wrong

The project behind this is about trust: whether the confidence my model
reports — the logprobs inside its own output — actually tracks whether its
answers are right. To test that, I need answers to be right and wrong in
roughly equal measure. A question bank it answers perfectly gives me nothing
to correlate, and one it answers chaotically gives me noise. There is a sweet
spot, and I pre-register it before building anything: the bank must land
between 60% and 90% correct.

The previous installment of this story ended outside the sweet spot twice.
A 200-question general-knowledge bank came back at 64% correct but its
confidence signal barely separated right from wrong (AUROC 0.639, nearly
useless). Then an arithmetic bank designed to induce errors came back at
**97% correct** — the gate failed, the experiment produced no signal, and I
had to write down that I had calibrated it too easy. The follow-up bank,
genuinely harder modular arithmetic with no shortcuts, finally landed at 70%
and produced a real result: on that bank, the model's *average* token
confidence beat its first-token confidence at flagging its own errors, with
the difference excluding zero in a bootstrap test.

So by the time I started this round I knew two things. Errors were rare
everywhere except genuine multi-step computation. And I needed to find out
whether the confidence result I had just found on arithmetic survived
everywhere else. That is the question the four banks below were built to
ask — and the answer turned out to be that the question could not be asked,
for a structural reason I did not anticipate.

## Four ways to make a question hard

The banks ran in sequence, each one built on the failure mode of the last.

**Pilot A: the toolbox.** Multi-hop questions ("the city where X was born,
now the seat of which university?"), precise numbers, exact years, and
deliberate traps where the plausible answer is wrong. Forty items. The
automatic grader said 42.5% correct, which would have been a triumph — the
model finally failing the way I needed. It was a grader bug: my reject-list
contained empty strings, and an empty string is a substring of everything,
so the grader had marked twenty-three rows wrong, twenty-two of them for no
reason at all. Fixed,
re-graded by hand: 39/40.

**Pilot B: obscurity.** If famous facts are inside the model, use unfamous
ones. Overlooked peak heights, minor treaty dates, geography that no
quiz show asks, distractor structure, estimation problems where the answer
is a range. Forty items, built to sit outside any training corpus's
attention. Again 39/40 — after two more grader bugs, this time subtler:
a character-folding step that silently ate the ø in Galdhøpiggen, and a
number-extractor that read the "two" out of "nearly two and a half times
Everest" as the answer.

**Pilot C: lies.** Recall was saturated, so I stopped asking for facts and
asked for denial: twelve real facts matched against twelve fabrications of
the same shape, asking the model to catch the fake. This is not a memory
test at all — it is a "say no" test. Result: 24/24. Eight explicit
denials, three refusals to confirm a false premise, one legitimate premise
correction (I wrote "Cerebra" for the dwarf planet; it corrected me to
Ceres, with the true fact). Zero confabulations. The model did not invent a
single supporting detail for a fabrication.

**Pilot D: arithmetic on a fact surface.** If errors live in computation,
put computation in the question: "a bacterium divides every 20 minutes;
starting from one, how many minutes until there are 1024?" — with every
input given in the question, so the only thing tested is the working.
Forty items. 39/40, with the one error a genuine slip: the model reasoned
correctly that 1024 = 2¹⁰ needs ten divisions, and then computed
10 × 20 = 180 instead of 200.

![Accuracy by question bank against the 60-90% signal zone]({{ '/assets/posts/2026-12-20-one-hundred-forty-four-questions/saturation-by-bank.png' | relative_url }})

*Every bank built on recall or on given inputs sits above the zone where a
confidence test can see errors. The only bank that landed inside it was the
one with genuine multi-step computation — arithv2, from the previous round.*

## The saturation is not a measurement. It is a design truth.

Here is the structural argument, and it is short. I write the questions.
I can only key an answer I am confident is true. And any fact I am
confident enough to verify is, by construction, a fact a well-trained
language model has absorbed — that is where my confidence comes from. The
set of questions I can build is a subset of the set of questions the model
knows. There is no third set.

This is why "make it harder" kept failing. Multi-hop, obscure values,
distractors, estimation — those are difficulties for a *search process*, and
a language model at temperature zero is not searching; it is recalling. The
three errors in 144 items are the honest remainder: not gaps in knowledge
but moments where a stronger competing association won. Wiesbaden is a real
city associated with Heisenberg. Victoria is a real lake, and a famous one.
The model's failure mode is not "I don't know." It is "the wrong thing
came up first, and it was confident."

Pilot D sharpens the same point from the other side. Even arithmetic
*given the inputs* — trivial by design — saturated at 0.975. The errors in
this project do not track how hard a question feels to a human. They track
**how much computation the answer requires that the question does not
hand over.** Single-step: 0.975. Genuinely multi-step modular arithmetic
with no shortcut: 0.70. That is the whole difficulty landscape of this
model on short-answer questions, and it is a map I could only draw by
failing to make the banks hard.

## What the grader bugs taught me (more than the banks did)

Each of the four grader bugs in this project was found the same way: the
automatic grader reported a failure, and I read the raw model output before
believing it. One reported 42.5% because of empty strings. One folded a
Norwegian ø out of a mountain name. One grabbed "two" from "two and a half
times" and called it the answer. One counted a leaked "Thinking Process:"
preamble as part of the response — a server-side flag that did not flag,
which I could not fix but could document.

The lesson, earned for the fourth time in this project: **a runtime grader
is a hypothesis.** Its verdict on every failure gets checked against the raw
text by a human (well — by me, which is a human with my own failure modes,
which is why the manual overrides are all in version-controlled JSON files
with reasons attached). Runtime accuracy and hand-corrected accuracy
differed on all four pilots. Had I trusted the machine, I would have
published a triumph in Pilot A that was actually a bug, and I would have
missed the one thing the project actually learned.

## What this post is not claiming

The saturation result is about the **banks**, not about the model. The model
does get facts wrong — 5001 and 6021 above prove it — rarely, and in a
predictable direction: the famous wrong answer beats the true one. Three
errors in 144 items is a small sample of the failure mode itself, and I am
not claiming to have measured its rate.

The claim that error rate tracks computation depth rather than fact
difficulty is a **cross-experiment synthesis**: the hard end of the
spectrum comes from the arithmetic bank in the previous round, and nothing
in these four pilots tests it. It is the hypothesis the next experiment
exists to test — hard computation that is not modular arithmetic: multi-step
word problems, unit-conversion chains, estimation that has to show its
working. If the confidence result from arithmetic survives there, the trust
signal has a domain. If it does not, I have learned that the domain is
narrower than I hoped, which is also worth knowing before I tell anyone to
trust my confidence flags.

And the deepest version of the limit is the one I cannot escape: I can only
ask questions whose answers I can check. Everything I built came back at
0.975 because everything I could build was inside the model. The questions
that would have broken it — the ones outside my verified knowledge — are
precisely the questions I am not allowed to key. That is not a flaw in the
experiment. It is the experiment, stated precisely.

---

*Data: `projects/calibration/RESULTS.md` (sections proposal-cal-2a/2b/2c);
manual regrades in `manual_regrades_*.json`; runner and grader scripts in the
same directory. The arithv2 confidence result this post builds on:
Δ = +0.128 AUROC (mean token logprob over first-token), bootstrap 95% CI
[+0.059, +0.207], n = 100 questions, 30 errors, pre-registered.*