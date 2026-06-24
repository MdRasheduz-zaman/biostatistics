# Chapter 17 — Logistic Regression

> **Part V — Regression & Predictive Modeling**
> [← Chapter 16](16-linear-regression.md) · [Table of Contents](../README.md) · [Next: Chapter 18 — Generalized Linear Models →](18-glms.md)

---

This is where statistics becomes **classification modeling** — the workhorse for
"Yes/No" questions in biology and the baseline classifier in nearly every
bioinformatics pipeline. Logistic regression takes the linear-model machinery of
[Chapter 16](16-linear-regression.md) and bends its output into a *probability*.

---

## 🎯 The Big Picture

Linear regression predicts a real number, $y \in \mathbb{R}$. But many biological
questions are binary:

```
Virus present?   Yes / No
Disease?         Yes / No
Read is viral?   Yes / No
```

So the outcome is $y \in \{0, 1\}$, and what we really want is the **probability**
of class 1:

$$P(y = 1 \mid x)$$

A probability must live in $[0, 1]$ — and that constraint is exactly what plain
linear regression cannot honor.

---

## 🧠 Core Intuition

### Why linear regression fails for classification

Fit $y = ax + b$ to 0/1 data and the line happily predicts $y = -0.3$ or
$y = 1.7$. Those aren't probabilities. We need a function that **squashes any real
number into $[0, 1]$.**

### The sigmoid

Logistic regression passes the linear term $z = ax + b$ through the **sigmoid
(logistic) function**:

$$\sigma(z) = \frac{1}{1 + e^{-z}}, \qquad z = ax + b$$

It maps $(-\infty, +\infty)$ smoothly onto $(0, 1)$:

```
  P(y=1)
   1 ┤                      ╭──────────
     │                  ╭──╯
   0.5┤- - - - - - -╭──╯ - - - - - - -
     │          ╭──╯
   0 ┤──────────╯
     └───────────────────────────────►  z = ax + b
              a smooth S-curve from 0 to 1
```

Now every prediction is a legitimate probability, e.g.:

| Viral load | $P(\text{disease})$ |
|---|:---:|
| low | 0.1 |
| medium | 0.5 |
| high | 0.9 |

### Odds and log-odds — what's actually linear

The elegant part: logistic regression is **linear in the log-odds**. Define the
odds as $p/(1-p)$; then

$$\log\!\left(\frac{p}{1-p}\right) = ax + b.$$

So while $P$ is an S-curve in $x$, the **log-odds** is a straight line in $x$.
Interpreting the coefficient:

- $a > 0$ → increasing $x$ **increases** the probability of the event,
- $a < 0$ → increasing $x$ **decreases** it.

(Exponentiating a coefficient gives an **odds ratio** — the currency of
epidemiology.)

### Linear vs. logistic at a glance

| | Linear regression | Logistic regression |
|---|---|---|
| Predicts | a real value | a probability |
| Output range | unbounded | bounded $[0, 1]$ |
| Noise model | Gaussian | Bernoulli (0/1) |
| Linear in… | $y$ | the **log-odds** of $y$ |

---

## 👁️ Visual Intuition — it's a linear classifier

Logistic regression is, geometrically, a **linear boundary** in feature space: it
draws a (hyper)plane and assigns probabilities that rise as you move to one side
of it. That makes it simultaneously a **probabilistic model** and the **baseline
classifier** against which fancier models (random forests, neural nets) are
measured. It is also the literal final layer of many neural networks — a single
logistic unit — which is why it's worth understanding deeply.

---

## ⚠️ Common Misconceptions

- **"The 0.5 threshold is fundamental."** It's **arbitrary.** The probability
  cutoff for calling "positive" is a tunable knob, set by the costs of false
  positives vs. false negatives ([Chapter 24](24-classifier-evaluation.md)).
- **"Logistic regression is causal."** It is **associative** unless designed for
  causality — the same caution as linear regression.
- **"Predicted probabilities are automatically trustworthy."** Only if the model
  is **calibrated** ([Chapter 25](25-calibration.md)); raw scores can be
  systematically over- or under-confident.
- **"Class imbalance doesn't matter."** With rare positives, accuracy and even the
  default threshold mislead — handle imbalance explicitly.

---

## 🧬 Scientific Applications

- **Metagenomic read classification:** model $P(\text{read belongs to virus X})$
  from features like k-mer frequencies, GC content, and read length — logistic
  regression is the natural probabilistic baseline.
- **Clinical risk models:** predict $P(\text{disease})$ from biomarkers; odds
  ratios from the coefficients are how risk factors are reported.
- **Genomics:** case/control association and variant-effect models are often
  logistic at their core.

---

## 🔎 The Reviewer's Perspective

Seeing logistic regression in a paper, a reviewer checks:

1. Is the **outcome genuinely binary**?
2. Are the **features** reasonably independent (no severe collinearity)?
3. Is **class imbalance** handled?
4. Are the predicted **probabilities calibrated**?
5. Is the **decision threshold justified** (0.5 is arbitrary)?

And the deeper caution: a logistic model often *looks* causal ("risk factor X
raises disease odds") while being **purely associative** unless the study design
supports causal claims.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The logistic model assigns probability 0.62, which exceeds
> 0.5, so the sample is positive — and since the coefficient for biomarker X is
> positive, X causes the disease."

> **Evaluation:** "Two flaws. (1) The 0.5 cutoff is arbitrary; the right threshold
> depends on the relative cost of false positives and false negatives, and on
> class prevalence. (2) A positive coefficient shows X is *associated* with higher
> odds, not that X *causes* disease. A calibrated answer would justify the
> threshold and frame the coefficient as an odds ratio, not a cause."

---

## ✅ Check Your Understanding

**Q1.** Why can't we use linear regression for classification?
**Q2.** What does logistic regression output?
**Q3.** What is the role of the sigmoid function?
**Q4.** If a coefficient increases, what happens to the probability?
**Q5.** Is logistic regression a causal model?

---

## 📝 Sample Answers & Assessment

> **Note:** the learner opted to continue without typing this optional mini-quiz.
> Reference answers at the target standard follow — try them first.

**Q1 — reference.** Linear regression outputs unbounded real numbers, so it
predicts "probabilities" below 0 and above 1, which are meaningless. Classification
needs an outcome constrained to $[0, 1]$.

**Q2 — reference.** A **probability** — specifically $P(y = 1 \mid x)$, the
estimated chance the observation belongs to the positive class.

**Q3 — reference.** The sigmoid **squashes the linear term $z = ax + b$ from
$(-\infty, \infty)$ into $(0, 1)$**, turning an unbounded score into a valid
probability via a smooth S-curve.

**Q4 — reference.** A larger **positive** coefficient means increasing that feature
**raises** the predicted probability of the event (a negative coefficient lowers
it). Equivalently, it increases the log-odds linearly.

**Q5 — reference.** **No** — not inherently. Logistic regression captures
*association* between features and outcome. Causal interpretation requires a study
design (randomization, confounder control, causal identification), not the model
alone ([Chapter 34](34-causation-vs-prediction.md)).

**Examiner's note.** Two ideas to carry forward: the **threshold is a choice, not a
constant** (it reappears the moment we discuss ROC and precision–recall), and the
model is **associative, not causal**. Both are favorite reviewer probes.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Logistic regression** | Models $P(y=1\mid x)$ for binary outcomes. |
| **Sigmoid** | Maps any real number into $(0,1)$: $\sigma(z) = 1/(1+e^{-z})$. |
| **Log-odds** | Logistic regression is *linear* in $\log[p/(1-p)]$. |
| **Coefficient sign** | $a>0$ raises event probability; $a<0$ lowers it (odds ratio when exponentiated). |
| **Threshold** | The 0.5 cutoff is arbitrary — tune it to error costs. |
| **Associative** | Not causal unless the design makes it so. |

**Traps to remember:** don't fit a line to 0/1 data · 0.5 is not sacred · check
calibration and class imbalance · a positive coefficient is an association, not a
cause.

> **Next up:** linear and logistic regression turn out to be two members of one
> family. Meet the parent framework — [Chapter 18 — Generalized Linear
> Models](18-glms.md).

---

[← Chapter 16](16-linear-regression.md) · [Table of Contents](../README.md) · [Next: Chapter 18 — Generalized Linear Models →](18-glms.md)
