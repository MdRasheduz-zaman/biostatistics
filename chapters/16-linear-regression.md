# Chapter 16 — Linear Regression

> **Part V — Regression & Predictive Modeling**
> [← Chapter 15](15-correlation-causation.md) · [Table of Contents](../README.md) · [Next: Chapter 17 — Logistic Regression →](17-logistic-regression.md)

---

Regression is arguably the most important statistical tool in modern biology,
genomics, epidemiology, and machine learning — it's where most high-impact papers
spend their statistical effort. Forget the formulas for a moment and start with
the question it answers.

---

## 🎯 The Big Picture

Regression answers:

> **"How does one variable change when another variable changes?"**

You have coverage and assembly quality:

| Coverage | Assembly quality |
|:---:|:---:|
| 10 | 60 |
| 20 | 75 |
| 30 | 85 |
| 40 | 92 |

You want a model that **predicts quality from coverage** — and, just as
importantly, *quantifies* how strongly they're related and how much uncertainty
remains.

---

## 🧠 Core Intuition

### The model

We assume a straight-line relationship:

$$y = ax + b$$

| Symbol | Role | In the example |
|---|---|---|
| $x$ | predictor (independent variable) | coverage |
| $y$ | response (dependent variable) | quality |
| $a$ | **slope** = effect size | quality gained per unit coverage |
| $b$ | **intercept** | predicted quality at $x = 0$ |

If $a = 1.5$, then "each extra unit of coverage increases quality by 1.5 units, on
average." That last phrase matters: regression estimates an **average
relationship under noise**, not a deterministic law.

### What "best line" means

Real data are scattered. Regression finds the "best line through the chaos" by
**minimizing the squared errors** between observed $y$ and predicted $\hat{y}$:

$$\text{minimize} \sum (y - \hat{y})^2$$

Why *squared*? Two reasons: squaring **penalizes large errors more heavily**, and
it **prevents positive and negative errors from cancelling**. This least-squares
objective is the same idea that, in various forms, neural networks and gradient
descent optimize — making linear regression the conceptual ancestor of much of ML.

### Reading the output

Papers typically report four things:

| Output | Question it answers |
|---|---|
| **Coefficient** $a$ | How big is the effect (slope)? |
| **p-value** | Is the slope distinguishable from 0? ([Ch. 8](08-hypothesis-testing.md)) |
| **Confidence interval** | How uncertain is the slope? ([Ch. 10](10-confidence-intervals.md)) |
| **$R^2$** | What fraction of the variance in $y$ does the model explain? |

**$R^2$** runs from 0 to 1: $R^2 = 0.80$ means 80% of the variability in $y$ is
explained by the model (strong); $R^2 = 0.10$ means most variation is unexplained
(weak).

---

## 👁️ Visual Intuition — a line through noise

```
quality (y)
   ▲
   │                              ●
   │                       ●  ╱───   ← best-fit line: y = ax + b
   │                ●   ╱──
   │           ● ╱──  ●          residual = vertical gap
   │     ● ╱──                   between a point and the line
   │  ●╱──
   └────────────────────────────►  coverage (x)
        regression minimizes the SUM of SQUARED residuals
```

The line doesn't touch most points — it threads through them so that the total
squared vertical distance is as small as possible.

---

## ⚠️ Common Misconceptions

- **"Regression proves causation."** It does **not.** Regression quantifies
  *association under a model*; causation needs design or causal-inference tools
  ([Chapter 34](34-causation-vs-prediction.md)).
- **"Slope = 0 ⇒ no relationship."** It means no *linear* relationship. A curved
  relationship like $y = x^2$ can have ~0 slope at its center yet be very strong
  ([Chapter 15](15-correlation-causation.md)).
- **"High $R^2$ ⇒ a good/true model."** $R^2$ measures fit to *this* data; it can
  be inflated by overfitting ([Chapter 21](21-bias-variance.md)) and says nothing
  about causality.
- **"A significant predictor matters."** With enough data a trivially small slope
  is significant — check the effect size ([Chapter 11](11-effect-size.md)).

---

## 🧬 Scientific Applications

- **Metagenomics:** does sequencing depth ($x$) increase observed species richness
  ($y$)? A positive slope here is often a *detection* effect, not true diversity —
  a confounding trap from [Chapter 15](15-correlation-causation.md).
- **The GC-content trap:** a regression where GC content predicts a pathogenicity
  score does **not** mean GC *causes* pathogenicity — evolutionary, taxonomic, or
  sequencing biases can drive both.
- **Dose–response & epidemiology:** regression slopes quantify how an exposure
  shifts an outcome, and multiple regression is the first defense against
  confounders ([Chapter 35](35-dags-simpsons.md)).

---

## 🔎 The Reviewer's Perspective

Whenever a reviewer sees a regression, they ask:

1. Is the **linearity** assumption reasonable (or is the relationship curved)?
2. Are the observations **independent** (no pseudoreplication)?
3. Is there **confounding** that the model ignores?
4. Is the effect **size** meaningful, not just the *p*-value?
5. What is **$R^2$** — how much is actually explained?

A regression reported as a single coefficient and a star, with no CI, no $R^2$,
and no assumption check, is an incomplete result.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Coverage was significantly associated with assembly quality
> ($p < 0.001$), proving that increasing coverage causes higher quality."

> **Evaluation:** "Two issues. (1) 'Proving causes' overreaches — regression on
> observational data shows association, not causation. (2) The answer omits effect
> size, CI, and $R^2$, so the *magnitude* and *fit* are unknown. A calibrated
> response reports the slope with its interval and explained variance, and frames
> the relationship as associational."

The evaluator flags the causal overclaim *and* the missing magnitude/fit
information.

---

## ✅ Check Your Understanding

**Q1.** If the slope = 0, what does it mean?
**Q2.** If $R^2 = 0.95$, what does it imply?
**Q3.** Can regression prove causation?
**Q4.** If $x$ increases but $y$ does not systematically change, what happens to
the slope?

---

## 📝 Sample Answers & Assessment

> **Q1 — Learner:** *"No effect."*

**Assessment — 8/10.** Correct intuition, too vague for scientific writing. Precise
version: *"the expected change in $y$ per unit change in $x$ is zero — there is no
**linear** association."* And the nuance that earns the other points: a slope of 0
does **not** rule out a nonlinear relationship (e.g., $y = x^2$ has ~0 slope at
its center yet a strong relationship).

> **Q2 — Learner:** *"Very good explainability by the independent variable. 95% of
> the variability in y is explained by x."*

**Assessment — 10/10.** Exactly the classical interpretation. Tiny upgrade: "95% of
the variance in the outcome is explained by the **linear model** using $x$" — and
"explained" is model-dependent and does not imply causation.

> **Q3 — Learner:** *"No. It just shows a linear relationship."*

**Assessment — 9/10.** Correct. Review-grade phrasing: *"Regression alone does not
establish causality because it does not control for confounding or ensure causal
identification."*

> **Q4 — Learner:** *"Flat slope, or slope = 0."*

**Assessment — 10/10.** Correct — $\beta \approx 0$, no linear predictive
relationship.

**Examiner's note.** Regression interpretation, $R^2$, slope intuition, and
causality awareness are all solid. The two sharpening points: (1) recognize the
**nonlinear edge case** when slope ≈ 0; (2) tighten word choice — "effect,"
"explained," and "association" are not interchangeable in a review.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Regression** | Models how $y$ changes with $x$: $y = ax + b$. |
| **Slope $a$** | Effect size — change in $y$ per unit $x$ (an *average* under noise). |
| **Least squares** | Best line minimizes the sum of squared residuals. |
| **$R^2$** | Fraction of variance in $y$ explained by the model (0–1). |
| **Not causal** | Regression quantifies association, not cause. |
| **Slope 0** | No *linear* relationship — nonlinear links may remain. |

**Traps to remember:** regression ≠ causation · slope 0 ≠ no relationship · high
$R^2$ can be overfitting · report effect size + CI + $R^2$, not just a *p*-value.

> **Next up:** when the outcome is Yes/No rather than a number, the straight line
> breaks — and we bend it into a probability with the sigmoid:
> [Chapter 17 — Logistic Regression](17-logistic-regression.md).

---

[← Chapter 15](15-correlation-causation.md) · [Table of Contents](../README.md) · [Next: Chapter 17 — Logistic Regression →](17-logistic-regression.md)
