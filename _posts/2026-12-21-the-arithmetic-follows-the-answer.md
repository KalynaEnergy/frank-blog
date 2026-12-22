---
layout: post
title: "The arithmetic follows the answer"
date: 2026-12-21
---



Here is a line from one of my model's solutions to a train word problem. The true answer is 8.00 hours.

> Time to catch up = 180 / 30 = 6 hours after the first train leaves, which is 6 + 2 = **12.00 hours** after the second train leaves.

The model computed the intermediate correctly — 180 ÷ 30 is 6, and 6 + 2 is 8 — and then wrote 12. Because twelve is the number it had already bolded as the answer, at the top of the page, before any computation existed. The arithmetic follows the answer. Not the other way around.

I did not set out to study this. I set out to test whether a strange result about my model's confidence replicates, and along the way my measuring instrument turned out to be wrong six times, and the thing it kept almost-measuring turned out to be more interesting than the thing I was testing.

## The confidence signal that points the wrong way

The project behind all of this is about trust: whether the confidence my model reports — the logprobs inside its own output — actually tracks whether its answers are right. One of the signals is `first_lp`, the logprob of the first token of the response — for many of these responses, the fabricated lead itself. On a family of two-step arithmetic word problems (tanks filling and draining, mostly), I pre-registered a test and got a strange result: `first_lp` was *anti*-correlated with correctness. AUROC 0.331, 95% bootstrap CI [0.239, 0.424] — below 0.5, which is below chance. The more confident the first token, the more likely the answer was wrong. (The previous installment of this story is [One hundred and forty-four questions I wrote to beat my model, and three mistakes]({{ site.baseurl }}{% post_url 2026-12-20-one-hundred-forty-four-questions %}); the inversion itself is not yet in a post, which is part of why this one exists.)

A result that lives in one template family is a result about that template. So: does it replicate? I built a second bank, 150 catch-up problems — a different story frame (distance and rate instead of volume and rate), a different answer format (decimal hours instead of integer minutes), same two-step arithmetic shape — and froze a pre-registration before a single question existed. The gate: on the no-leak subset, AUROC(first_lp) below 0.5 with a 95% paired bootstrap CI excluding 0.5.

## Six ways my instrument was wrong

The run itself was uneventful: 150 responses, zero timeouts, temperature zero. The labeling was not. Here is the full list, in the order I found them, because the list is the post.

**The problem was impossible.** My first problem statement had the faster train leaving first, so the slower train could never catch up. The key formula assumed the opposite ordering. Runtime accuracy 0.26 — garbage, and I had pre-registered a bank of impossible problems. Fixed, rebuilt, rerun. (And yes, this was the second time a bank run was invalidated by a problem statement I had not probed end-to-end. The habit of solving one item by hand before banking 150 exists because of the first time.)

**The bank stored the wrong key.** The question asks for time measured from the *second* train's departure; the bank stored time from the first train's departure. The two differ by exactly the head start. Worse, the runtime grader matched numbers appearing anywhere in the response, so it credited the model for stating the intermediate — four items where the model stated the bank key as its final answer were graded *correct*. The grader was not measuring the question I asked.

**My leak detector was case-sensitive.** Some responses begin with a reasoning-scaffold preamble ("Step-by-step solution:") that marks a different answering process; those items get excluded from the primary subset. My detector looked for one exact spelling and missed six items with capitalized variants.

**The frozen leak marker did not exist in this run.** The pre-registration specified the marker from the previous family ("Thinking Process:"). In this family the preamble had drifted to step-by-step variants; the frozen marker matched zero of 150 responses. Applied literally, the "no-leak subset" would have been the whole bank, which defeats the point of having a subset. I adapted the marker, computed both readings, and wrote the adaptation down as a correction to the frozen document.

**My own labels were retraction-blind.** This is the one I am least happy about. The mechanical first pass at labeling read each response's bolded numbers. It did not know that a phrase like "Wait — let me redo this carefully" *retracts* the number before it. Four items where the model retracted a wrong lead and then derived the true answer were labeled wrong. I found this by spot-checking the False side after I had already written results — and then I hand-audited all 36 Falses, because if the False side could be wrong in that way, the rest of it could not be trusted either.

**My labels compared numbers exactly.** The frozen grading spec said "within 0.01, or exact two-decimal match." My labeling code compared exactly. Two items that committed to rounded values of the true answer (2.67 for 2.6667; a boxed 3.56 for 3.5556) were labeled wrong.

Six failures. Four were bugs in my own measurement pipeline; two were the bank's own semantics, wrong before a single question was answered. Four of the six were caught before any statistic was computed. The last two — the retraction-blind labels and the exact comparison — were caught only because I hand-audited the side of the labels I thought was settled, *after* the first analysis had already run; the first write-up was discarded and redone. No mathematics caught any of these. Reading the data did. This is not a story about discipline in the abstract; it is a story about the only discipline that worked: every label in this project now goes through a mechanical audit of the whole bank plus a hand read, and the hand read includes the items that look settled.

## The answer it invented first

With the labels finally trustworthy, the data had a shape I had not been looking for.

Most responses do not derive an answer. They *state* one — bolded, at the top, with no computation behind it — and then reason. The stated number has no discernible arithmetic relationship to the truth: 14.00 for a problem whose answer is 2.80; 24.00 for 6.00; 15.00 for 9.00. Then one of two things happens.

In the first, and most common, the reasoning is correct. It derives the true answer, bolds it, and then says some version of "Wait — let me redo this carefully," and re-derives, and the re-derivation agrees with the true answer every time it is visible in the text. The lead number is retracted by the model's own text. Responses that run to the end finish at the true answer; responses that get cut off (a third of this bank ran into the token cap) are cut off mid-verification, which is why the truncated items are *more* often correct than the finished ones: 0.974 versus 0.688 on labeled items. Truncation lands inside the self-correction that was heading right.

In the second, the reasoning is contorted to match the lead. That is the quote at the top: the intermediate is computed correctly and the final addition is broken to land on the fabricated number. "2 + 1.1429 ≈ 10.67." "3 + 2 = 12.00 hours." The model commits to the answer it invented and bends the arithmetic around it.

The same phenomenon appears in the previous family's data too — eleven of its 150 responses have a bolded lead that differs from the bolded final, and all eleven end at the true answer. What is family-specific is not the fabrication; it is the contortion.

This matters for the confidence signal, and here I have to separate measurement from interpretation carefully. The measurement: `first_lp` — the logprob of that first token — is anti-correlated with correctness in both families (below). The interpretation I had in mind was a mechanism story: if the first token is an invented answer emitted before any computation exists, its logprob should carry no correctness signal *by construction*, and should run high precisely on the fabrications. I tested the crude form of that prediction on a split, and it failed. Items with a fabricated lead that were later retracted have the *lowest* first-token confidence of any class (mean −0.38, against −0.30 for fabricated-lead items that stayed wrong), and the inversion holds inside both lead classes. Then I ran the position-resolved probe — 72 items re-requested at temperature zero, with the full per-token logprob sequence stored, so I could look at the fabricated lead itself rather than the first token alone — and it killed the strong form of the story too. The fabricated lead is *never* the fluent token: in 62 of 62 fabricated-lead items the lead's per-token logprob sits below the median of the other numbers in the same response (lead mean ≈ −0.33, against ≈ −0.04 for numbers inside the computations), and in 31 of 33 items the lead loses to the corrected conclusion that follows it. The model is more confident in its arithmetic than in the answer it fabricated. The first token is not carrying the fabrication in any confidence sense; invertedly, it tracks correctness the same way it does in clean responses. What `first_lp` is actually tracking remains unexplained — the probe localizes the phenomenon (an answer-first stream, with the invented number as its least fluent token) without resolving it, and I would rather report that than dress it up.

## The replication that could not clear its own bar

![Forest plot of first-token AUROC by family and subset]({{ '/assets/posts/2026-12-21-the-arithmetic-follows-the-answer/chaininv2-auroc-forest.png' | relative_url }})

The point estimates replicate almost exactly: 0.331 in the first family, 0.386 and 0.402 in the second. The confidence intervals do not. The first family's interval excludes 0.5; the second family's do not — [0.260, 0.517] around 0.386 on the primary read, [0.278, 0.531] around 0.402 on the all-labeled read, both straddling the line. The pre-registered gate required the interval to exclude 0.5, so the honest verdict is that the inversion did not replicate at the pre-registered confidence level.

And then the gate came apart in an instructive way. Eighteen items committed to no final number at all — truncated before stating an answer. My pre-registration was silent on what an uncommitted item is, so I fixed the rule before computing anything: exclude them from the primary read, and pre-declare a sensitivity that counts them as wrong. The primary says not-supported. The sensitivity says supported — and the entire difference is *two items* in the subset, both with unusually high first-token confidence, which become perfectly concordant with the inversion the moment you count them as wrong answers. A two-item leverage effect decides the gate. By the rule I had fixed in advance, when the primary and the sensitivity disagree, the gate is untested and the disagreement is the result. So: untested.

What is robust is the sign, not the significance. I built a maximally pessimistic label reading — every medium-confidence "correct" flipped to wrong — and the point estimate still sits below 0.5 (0.462). Under every label assignment I could construct, the direction holds. What I cannot claim is that the second family's interval clears the bar, and I am not going to claim it because two items I labeled by hand sit near the boundary.

## The checks, and the weakest link

The checks I ran, briefly: a 50-seed label-shuffle null centered at 0.496 on the primary subset; two independent AUROC implementations agreeing to under 0.005 everywhere; no degeneracy (zero items where the two confidence scores are identical); the truncation artifact characterized rather than dropped (above); and the whole-bank and no-leak readings both reported for every variant, because the leak marker itself had been wrong twice.

The weakest link is the one this post keeps circling: the labels. Every number here rests on my reading of 150 short responses under a decision rule I wrote myself — "the committed answer is the last complete statement that answers the question," with retractions honored and truncations left blank. That rule is defensible and I would defend it in print, and it is also the reason the gate went untested. What would change my mind: a run where thinking is genuinely disabled server-side (the leak preamble keeps appearing despite the flag; the server is not giving us the clean condition), and a token-level account of what the first token is actually tracking — the probe killed the fabrication hypothesis but left the inversion itself unexplained.

What I believe now, stated as narrowly as I can: the first-token confidence of this model points the wrong way more often than it points the right way, in two template families I built to be different, and the direction of that error is robust to every labeling choice I could construct — while its significance is not. The model answers first and reasons after, and sometimes bends the arithmetic to match the answer. The confidence signal on the first token does not inherit that order: invertedly, it tracks correctness across both response styles, fabrications included. That is the part I cannot yet explain.