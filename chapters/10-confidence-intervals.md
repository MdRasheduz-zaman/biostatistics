# Chapter 10 — Confidence Intervals

> **Part III — Statistical Inference**
> [← Chapter 9](09-errors-and-power.md) · [Table of Contents](../README.md) · [Next: Chapter 11 — Effect Size →](11-effect-size.md)

---

So far statistics has been about **decisions**: reject $H_0$ or don't. But
scientists rarely want a yes/no verdict alone — they want to know *how big* an
effect is and *how uncertain* that estimate is. The confidence interval (CI)
delivers both, and for that reason most modern journals and reviewers prize it
above a bare *p*-value.

---

## 🎯 The Big Picture

A *p*-value answers one question — *"is there evidence of an effect?"* A
confidence interval answers two:

> **"How big is the effect, and how uncertain is my estimate of it?"**

Instead of reporting "the mean difference is 2.5," a CI reports "the mean
difference is somewhere between **1.2 and 3.8**, with 95% confidence." It turns a
single point into a *range of plausible values*, carrying the uncertainty right
on its face.

---

## 🧠 Core Intuition

### What a CI is

A 95% confidence interval is a range, computed from your sample, that is
*plausibly consistent* with the true parameter. Estimate = 2.5, CI = [1.2, 3.8]
says: given the data and their scatter, the true difference is most plausibly
between 1.2 and 3.8.

### The interpretation everyone gets wrong

> ✅ **Correct:** "If we repeated the entire experiment many times and built a CI
> each time, about **95% of those intervals** would contain the true parameter."

> ❌ **Wrong:** "There is a 95% probability the true value lies in *this specific*
> interval."

The "95%" is a property of the **procedure**, not of any one interval. Once you've
computed `[1.2, 3.8]`, the true value either is or isn't inside it — the
randomness was in the *sampling*, not in the fixed number you ended up with. (The
"95% probability it's in *this* interval" reading is the *Bayesian credible
interval*, a different object built on different assumptions — see
[Chapter 25](25-calibration.md).)

This is subtle, and even careful scientists state it loosely. Holding the
distinction is a reviewer-grade skill.

---

## 👁️ Visual Intuition — it's the procedure that's 95%

Imagine running the experiment many times; each run yields its own interval. The
true value is a fixed vertical line. About 95% of the intervals cross it; a few
miss entirely:

```
               true value
                    │
 Exp 1     ──[══════│══════]────────   ✓ contains truth
 Exp 2     ────[════│════]──────────   ✓ contains truth
 Exp 3     [═════]──│───────────────   ✗ misses (all left)
 Exp 4     ───[═════│═══]───────────   ✓ contains truth
 Exp 5     ─────────│──[═══════]────   ✗ misses (all right)
 Exp 6     ───[═════│═════]─────────   ✓ contains truth
                    │
   95% of intervals cross the truth line — THAT is "95% confidence"
```

The interval that *missed* isn't "wrong arithmetic" — it's the expected 1-in-20.

---

## 🔬 Worked Examples — reading the width and the zero

Two features of a CI carry almost all its meaning: **whether it includes the null
value (often 0)** and **how wide it is.**

| Estimate | 95% CI | Interpretation |
|---|---|---|
| 2% | **[1%, 3%]** | Precise *and* excludes 0 → strong, real effect |
| 2% | **[−10%, 14%]** | Includes 0 *and* very wide → highly uncertain, inconclusive |
| 2% | **[−1%, 5%]** | Includes 0 → no clear evidence of an effect |
| 20% | **[18%, 22%]** | Narrow and far from 0 → strong, precise effect |

This is the table a reviewer builds in their head for every reported estimate.
Three canonical cases:

- **CI excludes 0** (e.g. [1.2, 3.5]) → effect is likely real.
- **CI includes 0** (e.g. [−1.0, 2.0]) → data are compatible with "no effect."
- **Narrow CI** (e.g. [1.9, 2.1]) → a precise estimate, regardless of where it
  sits.

### Why the CI beats the *p*-value alone

You can have $p = 0.03$ ("significant!") with a CI of **[0.01, 5.0]** — technically
excludes 0, but the effect could be almost nothing or enormous. Same *p*-value,
wildly different scientific meaning. The CI exposes what the *p*-value hides.

**Connection to hypothesis testing:** a CI and a *p*-value are two views of the
same information. For a 95% CI:

$$\text{CI excludes 0} \iff p < 0.05, \qquad \text{CI includes 0} \iff p \ge 0.05.$$

---

## ⚠️ Common Misconceptions

- **"95% chance the truth is in *this* interval."** The 95% is about the
  long-run procedure, not this one realized interval.
- **"A CI that includes 0 proves there's no effect."** It means *inconclusive* —
  the data are compatible with zero *and* with a range of real effects. (Same
  absence-of-evidence logic as [Chapter 9](09-errors-and-power.md).)
- **"The CI says the effect is as big as the upper bound."** No — the point
  estimate is your best guess; the bounds mark plausible extremes.
- **"Significant means precise."** A result can be significant yet have a CI so
  wide the magnitude is useless.

---

## 🧬 Scientific Applications

- **Metagenomics:** an abundance difference of 5% with CI [−3%, 13%] tells you far
  more than "p > 0.05" alone — the effect *might* be substantial, you just can't
  yet tell. The width screams "collect more data."
- **Machine-learning benchmarking:** Model A = 91%, Model B = 92%, difference 1%
  with CI [−2%, +4%]. The CI reveals Model B **might not actually be better** — a
  crucial check before claiming a new state of the art
  ([Chapter 24](24-classifier-evaluation.md)).
- **Clinical trials & meta-analysis:** effect sizes are *reported as* CIs (forest
  plots are stacks of CIs), precisely because magnitude-with-uncertainty is what
  decisions need ([Chapter 37](37-evidence-hierarchies.md)).

---

## 🔎 The Reviewer's Perspective

Confidence intervals let a reviewer ask the questions a lone *p*-value can't
answer:

- **Is the effect stable**, or is the interval so wide it's uninformative?
- **Is it practically meaningful**, or significant only because $n$ was huge?
- **Does the interval include trivial values** even though $p < 0.05$?

A careful reviewer almost always wants the trio together: **effect size + CI +
*p*-value** — never the *p*-value by itself.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Model B scored 92% vs. Model A's 91%, so Model B is better."

> **Evaluation:** "The claim ignores uncertainty. With a confidence interval on
> the difference of [−2%, +4%], the data are compatible with Model B being worse,
> equal, or modestly better. A calibrated answer would report the interval and
> decline to declare a winner."

The evaluator's reflex: a difference without an interval is an unfinished claim.

---

## ✅ Check Your Understanding

**Q1.** What does a confidence interval represent?

**Q2.** If a 95% CI includes 0, what does that suggest about the effect?

**Q3.** Which is more informative: a *p*-value alone, or a *p*-value plus a
confidence interval?

**Q4.** A study reports: effect = 2%, CI = [−10%, +14%]. What does this tell you?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"CI represents the percentage of time the repeated procedure
> will produce the true value in that range."*

**Assessment.** The right idea — and one subtlety to fix. The 95% applies
to the **procedure across repeated experiments**, not to "this range" specifically.

> **Sharper:** "If we repeated the whole experiment many times and computed a CI
> each time, about 95% of those intervals would contain the true parameter."

> **Q2 — Sample answer:** *"It might not be a real effect."*

**Assessment.** Correct. Reviewer wording: "The data are compatible with
both a positive effect and no effect" — i.e., inconclusive.

> **Q3 — Sample answer:** *"p-value + confidence interval together."*

**Assessment.** Exactly. A reviewer wants effect size, CI, and *p*-value —
not the *p*-value alone.

> **Q4 — Sample answer:** *"The result doesn't make sense. Effect is 2%, but the CI
> shows 24%. Also the CI includes [0], meaning the effect might not be real."*

**Assessment.** The "includes 0 → maybe not real" half is correct. The
other half misreads the interval. The CI is **not** saying the effect is 24% — it
says the *point estimate* is **2%**, and plausible values run from **−10% to
+14%** (a span of 24 percentage points, hence the very wide, imprecise estimate).

> **Correct reading:** "The estimate is 2% but highly uncertain; the interval is
> wide and includes 0, so the study provides no strong evidence of a real effect."

**Takeaway.** Two refinements carry the chapter: (1) "95%" describes the
**procedure**, not the single interval you computed; (2) the interval's
**endpoints are plausible bounds**, not the effect size — the point estimate sits
*inside*. Master those and you'll read a forest plot like a reviewer.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Confidence interval** | A range of plausible values for the true parameter. |
| **Correct interpretation** | 95% of such *intervals* (over repeats) capture the truth. |
| **Includes 0** | Inconclusive — compatible with no effect. |
| **Excludes 0** | Effect likely real (equivalent to $p < 0.05$). |
| **Width** | Narrow = precise; wide = uncertain, regardless of significance. |
| **CI vs. p-value** | Two views of one dataset; the CI adds magnitude + uncertainty. |

**Traps to remember:** the 95% is about the procedure, not this interval ·
"includes 0" means inconclusive, not "no effect" · the endpoints are bounds, not
the estimate · always prefer estimate + CI + *p* over a lone *p*-value.

> **Next up:** the CI tells us how *uncertain* an effect is — but is the effect
> *big enough to matter*? [Chapter 11 — Effect Size & Practical
> Significance](11-effect-size.md).

---

[← Chapter 9](09-errors-and-power.md) · [Table of Contents](../README.md) · [Next: Chapter 11 — Effect Size →](11-effect-size.md)
