# Chapter 25 — Calibration & Uncertainty Quantification

> **Part VI — Machine Learning Statistics**
> [← Chapter 24](24-classifier-evaluation.md) · [Table of Contents](../README.md) · [Next: Chapter 26 — Multiple Testing →](26-multiple-testing.md)

---

A model with 95% accuracy can still be untrustworthy. Science is not only about
**estimating values** — it is equally about **estimating uncertainty**, and about
whether the confidence numbers a model reports can be believed. This chapter joins
two ideas that close out Part VI: **uncertainty quantification** (how sure are we
about an estimate?) and **calibration** (can we trust a reported probability?).
Both are among the most common weaknesses of ML models *and* large language
models.

---

## 🎯 The Big Picture

Two questions hide behind every model output:

1. **"How uncertain is this estimate?"** → uncertainty quantification (standard
   error, confidence intervals).
2. **"When the model says 90%, does it happen 90% of the time?"** → calibration.

A point estimate without uncertainty is half a result; a probability without
calibration is a number you can't trust.

---

## 🧠 Core Intuition — uncertainty

### Standard deviation vs. standard error (the distinction everyone blurs)

Both measure "spread," but of *different things*:

| | **Standard deviation (SD)** | **Standard error (SE)** |
|---|---|---|
| Measures | how variable the **individual observations** are | how variable the **estimate itself** is |
| Picture | spread of the data points | spread of the *sample means* across repeated samples |
| Shrinks with $n$? | no — it's a property of the data | **yes** — more data → more precise estimate |

> **Burn this into memory:** *SD describes the **data**; SE describes the
> **estimate**.* A confidence interval ([Chapter 10](10-confidence-intervals.md))
> is built from the SE, which is why bigger samples give narrower intervals — the
> "larger samples help" intuition from [Chapter 1](01-what-is-statistics.md), made
> quantitative.

A *p*-value alone can't carry this information — it's a yes/no compatibility check,
with no effect size and no uncertainty. That's why estimate + CI beats a bare
*p*-value every time.

---

## 🧠 Core Intuition — calibration

### The central question

A model says "probability of disease = 90%." Most people ask *"is the model
accurate?"* — the wrong first question. Ask instead:

> **"Is the model calibrated?"**

### Definition (via the weather forecast)

A forecaster predicts "70% chance of rain" on 100 days. If it actually rains on
**about 70** of them, the forecast is **calibrated**. Formally:

> A model is **calibrated** when events it predicts with probability $p$ occur
> approximately $p$ fraction of the time.

### Mis-calibration: over- and under-confidence

| Model says | Reality | Verdict |
|---|---|---|
| 90% disease (for 100 patients) | 50 are sick | **overconfident** (exaggerates certainty) |
| 20% disease (for 100 patients) | 80 are sick | **underconfident** (understates certainty) |

### Accuracy and calibration are *different axes*

```
            CALIBRATION  →  "Can I trust the 90%?"
                ▲
   accurate &   │   accurate &
   trustworthy  │   over/under-confident
   ─────────────┼─────────────►  ACCURACY → "Am I right?"
   inaccurate & │   inaccurate &
   trustworthy  │   misleading
```

Two models can share the **same accuracy** while one reports trustworthy
probabilities and the other doesn't. **Accuracy asks "am I right?"; calibration
asks "can I trust how confident I am?"** A **reliability diagram** (predicted
probability on the x-axis vs. observed frequency on the y-axis) visualizes this —
a perfectly calibrated model lies on the diagonal.

---

## ⚠️ Common Misconceptions

- **"SD and SE are interchangeable."** SD is about data spread; SE is about
  estimate precision and shrinks with $n$.
- **"High accuracy ⇒ trustworthy probabilities."** No — accuracy and calibration
  are independent. A 95%-accurate model can be wildly overconfident.
- **"A point estimate is the answer."** Without an SE/CI, you can't tell a precise
  result from a noisy one.
- **"Calibration is a niche concern."** It's central to medicine, risk prediction,
  and LLM evaluation — anywhere a *probability* drives a decision.

---

## 🧬 Scientific Applications

- **Clinical risk models:** a "30% 10-year risk" must be calibrated, or treatment
  decisions built on it are systematically wrong — even if the model ranks
  patients accurately.
- **Metagenomic classifiers & LLMs:** confidence scores are only useful if
  calibrated; an overconfident "99% this read is virus X" misleads downstream
  filtering ([Chapter 24](24-classifier-evaluation.md)).
- **Any reported estimate:** abundance, effect size, or accuracy should travel with
  a standard error or confidence interval, never as a lone number.

---

## 🔎 The Reviewer's Perspective

A reviewer separates four often-confused ideas:

| Concept | Question it answers |
|---|---|
| Accuracy | Is the prediction correct? |
| Standard deviation | How variable are the observations? |
| Confidence interval (via SE) | How uncertain is the estimate? |
| Calibration | Can I trust the reported probability? |

When a paper reports a probability or risk, the reviewer asks: *was calibration
assessed (a reliability diagram, a calibration metric), or only accuracy/AUC?*

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The model is 95% accurate, so its confidence scores are
> reliable."

> **Evaluation:** "Accuracy and calibration are different axes. A 95%-accurate
> model can be badly overconfident — assigning 0.9 to events that occur half the
> time. Reliability of the *probabilities* requires a calibration assessment
> (reliability diagram, expected calibration error), which the claim omits."

This is exactly the distinction that matters for evaluating LLMs: a confidently
wrong answer is a *calibration* failure, not just an accuracy failure.

---

## ✅ Check Your Understanding

**Q1.** What does it mean for a model to be calibrated?

**Q2.** Can a model have high accuracy but poor calibration? Explain.

**Q3.** A classifier predicts 90% for 100 samples, but only 50 are actually
positive. Is it calibrated, overconfident, or underconfident?

**Q4.** Which question does calibration answer — (A) is the prediction correct, or
(B) can I trust the reported probability?

**Q5.** Why might calibration matter in medicine or biology?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"Events predicted with probability P occur approximately P
> fraction of the time."*

**Assessment — ✔ Perfect.** That is precisely the definition of calibration.

> **Q2 — Sample answer:** *"Yes. Two models can have the same accuracy, but one might have
> trustworthy probabilities."*

**Assessment — ✔ Perfect.** Many people spend years in ML before internalizing
this. *Accuracy = "am I right?"; calibration = "can I trust how confident I am?"* —
two different axes.

> **Q3 — Sample answer:** *"Overconfident."*

**Assessment — ✔ Correct.** Predicted 90%, observed 50% — the model systematically
exaggerates its certainty.

> **Q4 — Sample answer:** *"B: can I trust the reported probability?"* — **✔ Correct.**

> **Q5 — Sample answer:** *"Biology is never perfectly accurate — it's not like
> mathematics or physics. Biological systems are complex, so we never really have
> 100% accuracy, and whatever the prediction accuracy, we need to question whether
> we can trust the probability it shows."*

**Assessment — ✔ Right instinct, one refinement.** The issue isn't that biology is
"inaccurate" — it's that **biological systems contain substantial uncertainty,
variability, and incomplete knowledge.** Even a perfect biological model would face
irreducible uncertainty from measurement error, natural variation, and stochastic
processes. So a trustworthy *probability* (calibration) is as important as a
correct *prediction* (accuracy).

**Takeaway.** You're now cleanly distinguishing **prediction correctness**
from **uncertainty estimation** — exactly the mindset AI evaluation rewards, where
a *confidently wrong* answer is the most dangerous failure mode. Pair this with the
SD-vs-SE distinction (*data* vs. *estimate*) and you have the full uncertainty
toolkit.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Standard deviation** | Spread of the **data**; doesn't shrink with $n$. |
| **Standard error** | Spread of the **estimate**; shrinks with $n$, builds the CI. |
| **Calibration** | Events predicted at $p$ occur ~$p$ of the time. |
| **Overconfident / underconfident** | Predicted probability exceeds / trails observed frequency. |
| **Accuracy ≠ calibration** | "Am I right?" vs. "Can I trust my confidence?" — different axes. |
| **Reliability diagram** | Predicted vs. observed frequency; diagonal = perfectly calibrated. |

**Traps to remember:** SD describes data, SE describes the estimate · accuracy
doesn't imply trustworthy probabilities · always report estimate + uncertainty · a
confidently wrong model is a calibration failure.

> **End of Part VI.** You can now build, validate, and honestly evaluate models —
> including how sure they should be. Next we enter the statistics of *thousands of
> tests at once*, where classical methods break: [Chapter 26 — Multiple Testing &
> the Family-Wise Error Rate](26-multiple-testing.md).

---

[← Chapter 24](24-classifier-evaluation.md) · [Table of Contents](../README.md) · [Next: Chapter 26 — Multiple Testing →](26-multiple-testing.md)
