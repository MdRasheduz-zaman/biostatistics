# Chapter 18 — Generalized Linear Models

> **Part V — Regression & Predictive Modeling**
> [← Chapter 17](17-logistic-regression.md) · [Table of Contents](../README.md) · [Next: Chapter 19 — Maximum Likelihood Estimation →](19-mle.md)

---

By now you've met the *t*-test, ANOVA, linear regression, logistic regression,
and (soon) Poisson regression. They look like separate methods — different
formulas, assumptions, and software commands. This chapter delivers one of the
great unifications in statistics: **they are all the same model wearing different
clothes.** That model is the **Generalized Linear Model (GLM)**.

---

## 🎯 The Big Picture

Almost every analysis in this book asks the *same* question:

> **"How does Y change when X changes?"**

| X | Y | Y's type |
|---|---|---|
| Age | Blood pressure | continuous |
| Treatment | Recovery (Yes/No) | binary |
| Sequencing depth | Number of detected taxa | count |

The scientific question is identical. Only the **type of Y** changes — and that
single fact is what forces us to switch models. GLMs make the switch systematic
instead of a grab-bag of memorized recipes.

---

## 🧠 Core Intuition

### Why one model isn't enough — and why three is too many to memorize

- **Continuous Y** (blood pressure): a straight line works → **linear
  regression.**
- **Binary Y** (disease 0/1): a line predicts impossible values like 1.8 or −0.4
  → **logistic regression** (probabilities in [0,1]).
- **Count Y** (number of mutations: 0, 1, 2, …): a line predicts impossible values
  like −5 → **Poisson regression** (non-negative integers).

Same question, three response types, three models. The GLM insight: these aren't
three unrelated tools — they're three settings of **one** framework.

### The three pieces of every GLM

Think of a GLM as a sandwich with three layers:

| Piece | What it specifies | Examples |
|---|---|---|
| **1. Random component** | the distribution of Y | Normal (continuous), Binomial (binary), Poisson (counts) |
| **2. Systematic component** | the predictors, combined linearly | $\beta_0 + \beta_1 X_1 + \beta_2 X_2 + \dots$ |
| **3. Link function** | translates the linear predictor onto Y's scale | identity, **logit**, **log** |

Piece 2 — the linear predictor — is **almost identical across all GLMs.** What
changes is the *distribution* (piece 1) and the *link* (piece 3).

### The link function, demystified

A linear predictor can output any real number: −3, 12, 100. But a probability must
stay in [0,1], and a count must stay ≥ 0. The **link function** transforms the
scale so predictions are always valid:

> **Analogy:** the predictors "speak English," the response "speaks German," and
> the link function is the *translator*. Without it, communication fails.

| Model | Y's range | Link | Why |
|---|---|---|---|
| Linear | any real | identity | no transform needed |
| Logistic | [0, 1] | **logit** $\log\frac{p}{1-p}$ | stretches probabilities to $(-\infty, \infty)$ |
| Poisson | 0, 1, 2, … | **log** | guarantees positive predictions |

---

## 👁️ Visual Intuition — one framework, many models

```mermaid
flowchart TD
    Q["Same question:<br/>How does Y change with X?"] --> T{"What type<br/>is Y?"}
    T -->|Continuous| L["Normal distribution<br/>+ identity link<br/>= Linear regression"]
    T -->|"Binary (0/1)"| Lo["Binomial distribution<br/>+ logit link<br/>= Logistic regression"]
    T -->|"Count (0,1,2…)"| P["Poisson distribution<br/>+ log link<br/>= Poisson regression"]
    style L fill:#eafbea,stroke:#33aa55
    style Lo fill:#eef3ff,stroke:#5577cc
    style P fill:#fef3e2,stroke:#d99933
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Same question: How does Y change with X?  → What type is Y?
├─ Continuous     → Normal   + identity link = Linear regression
├─ Binary (0/1)   → Binomial + logit link    = Logistic regression
└─ Count (0,1,2…) → Poisson  + log link       = Poisson regression
```

</details>

The structure is identical; only the **distribution** and **link** change. Learn
the frame once and every member comes nearly free.

---

## 🔬 Worked Examples — same question, different GLM

| Question | Response | Type | GLM |
|---|---|---|---|
| Does age affect blood pressure? | blood pressure | continuous | Linear regression |
| Does smoking affect lung-cancer risk? | cancer (Yes/No) | binary | Logistic regression |
| Does radiation increase mutation count? | # mutations | count | Poisson regression |

Each is the same "how does Y change with X" question — the response type alone
dictates the model.

---

## ⚠️ Common Misconceptions

- **"These are unrelated techniques to memorize separately."** The whole point of
  GLMs is that they're one family. Memorize the *frame*, not five recipes.
- **"Linear regression is fine for any numeric-looking outcome."** Not for binary
  or count data — it predicts impossible values and mis-models the variance.
- **"Poisson is automatically right for counts."** Often a good *first* model — but
  biological counts are usually **overdispersed**, demanding the negative binomial
  ([Chapter 20](20-count-data.md)).
- **"The link function is just a formula to memorize."** It's a *purpose*: keep
  predictions on the legal scale for Y.

---

## 🧬 Scientific Applications

- **Omics:** RNA-seq, metagenomic, and mutation **counts** are not normally
  distributed, so plain linear regression performs poorly. GLMs (Poisson /
  negative binomial) model the data with a distribution that matches reality —
  the statistical foundation of DESeq2 and edgeR
  ([Chapter 20](20-count-data.md)).
- **Epidemiology:** logistic GLMs produce odds ratios; Poisson GLMs model
  incidence rates.
- **Ecology:** species counts, presence/absence, and abundance all map onto
  different GLM families with the same predictors.

---

## 🔎 The Reviewer's Perspective

A reviewer's first question about any regression: **does the model's distribution
match the data type?** A linear model on count data, or on a bounded proportion,
is a red flag — the residuals will be non-normal and heteroscedastic, and
predictions can fall outside the legal range. The fix is naming the right GLM
family, not patching a mis-specified linear model.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "We modeled the number of detected taxa with ordinary linear
> regression and found a significant positive effect of depth."

> **Evaluation:** "Count data violate linear regression's assumptions (normal,
> constant-variance errors) and the model can predict negative counts. A GLM with
> a Poisson or — accounting for overdispersion — negative binomial distribution
> and a log link is appropriate. The reported significance may be unreliable under
> the mis-specified model."

The evaluator matches **response type → distribution → link** before trusting any
coefficient.

---

## ✅ Check Your Understanding

**Q1.** Which response is most appropriate for ordinary linear regression?
(A) disease status Yes/No; (B) number of mutations; (C) blood pressure.

**Q2.** Why is logistic regression preferred over linear regression for disease
status?

**Q3.** What is the main purpose of a link function?

**Q4.** A researcher studies the number of mosquitoes trapped. Which GLM family is
the first to consider?

**Q5.** What is the biggest conceptual lesson of GLMs? (A) Statistics is many
unrelated methods; (B) Many models are special cases of one framework.

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"C."* — **✔ Correct.** Blood pressure is continuous → linear
regression.

> **Q2 — Sample answer:** *"Because it's a yes/no (binomial) response, not a continuous
> one."*

**Assessment — ✔ Correct.** Refinement: *"Logistic regression naturally models
probabilities in [0,1]; linear regression can predict impossible values like −0.2
or 1.7."*

> **Q3 — Sample answer:** *"To make the connection between predictor and response
> variable."*

**Assessment — ✔ Good intuition.** Sharper: *"The link function transforms the
response scale so the linear predictor can operate appropriately"* — predictors →
linear combination → link → valid response values.

> **Q4 — Sample answer:** *"It's count data, so Poisson."*

**Assessment — ✔ Correct.** And the expert's immediate next question: *"Is there
overdispersion?"* In biological counts the answer is usually yes, so **negative
binomial** often beats Poisson ([Chapter 20](20-count-data.md)).

**Q5 — Sample answer.** **B** — "Many statistical models are special cases of one
broader framework." If you remember one thing from GLMs, remember this.

**Takeaway.** The goal is to *see the family*. Two refinements make the answers
reviewer-grade: phrase the link function as a *scale translator*, and after
choosing Poisson, reflexively ask about **overdispersion**.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **GLM** | One framework unifying linear, logistic, Poisson regression, and more. |
| **Random component** | The distribution of Y (Normal / Binomial / Poisson). |
| **Systematic component** | The linear predictor $\beta_0 + \beta_1X_1 + \dots$ (nearly identical across GLMs). |
| **Link function** | Translates the linear predictor onto Y's valid scale (identity / logit / log). |
| **Big lesson** | Many "separate" methods are special cases of one model. |

**Traps to remember:** match distribution to data type · don't fit a line to
binary/count outcomes · Poisson is a first guess for counts, not the last word ·
the link keeps predictions legal.

> **Next up:** GLMs *find* their coefficients somehow — what's the engine? The
> single principle behind regression, DESeq2, HMMs, and neural-net training:
> [Chapter 19 — Maximum Likelihood Estimation](19-mle.md).

---

[← Chapter 17](17-logistic-regression.md) · [Table of Contents](../README.md) · [Next: Chapter 19 — Maximum Likelihood Estimation →](19-mle.md)
