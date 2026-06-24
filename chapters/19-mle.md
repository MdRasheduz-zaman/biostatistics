# Chapter 19 — Maximum Likelihood Estimation

> **Part V — Regression & Predictive Modeling**
> [← Chapter 18](18-glms.md) · [Table of Contents](../README.md) · [Next: Chapter 20 — Count Data Models →](20-count-data.md)

---

Most courses skip this, which is a shame — it's one of statistics' biggest "aha!"
moments. You've learned to *use* regression, logistic regression, and GLMs, but
where do their parameters actually come from? Maximum Likelihood Estimation (MLE)
is the engine underneath linear/logistic/Poisson regression, DESeq2, hidden
Markov models, Bayesian statistics, and the training of neural networks. Learn it
once and you understand *how models learn from data.*

---

## 🎯 The Big Picture

Observe three heights — 170, 175, 180 — and a statistician says "the estimated
population mean is 175." Why 175? Why not 172, or 178, or 500? The honest answer
isn't "because that's the formula." It's:

> **175 is the value that makes the observed data most likely.**

That sentence is the whole of MLE, and it explains a huge fraction of modern
statistics.

---

## 🧠 Core Intuition

### Think like a detective

At a crime scene you observe evidence and ask: *"Which suspect most likely
produced this?"* MLE asks exactly that — but the **suspects are parameter values**
and the **evidence is your data.**

### The coin example

Toss a coin 10 times: `H H H H H H H H T T` — 8 heads, 2 tails. What is $p$, the
probability of heads? Consider candidates:

| Candidate $p$ | Would 8/10 heads happen? |
|:---:|---|
| 0.01 | astonishing — almost impossible |
| 0.5 | possible, but not especially likely |
| **0.8** | **highly compatible with what we saw** |
| 0.95 | a bit too many heads expected |

The value that makes "8 heads out of 10" most probable is $p = 0.8$ — which is
exactly $8/10$. That's MLE.

### The definition

> **Likelihood:** if a parameter value were true, how probable is the data we
> actually observed?
> **MLE:** choose the parameter value that **maximizes** that likelihood.

### Why the sample mean *is* the MLE

Here's the profound part: for the heights 170, 175, 180 under a Normal model, the
mean of 175 is not an arbitrary convention — **it is the value that maximizes the
likelihood.** The familiar "add up and divide by n" *emerges* from MLE. The same
is true for nearly every estimator you already use.

---

## 👁️ Visual Intuition — climb the likelihood mountain

Imagine a landscape where each location is a parameter value and the **height is
the likelihood** — how well that value explains the data:

```
likelihood
    ▲              ╱▔▔╲   ← peak = MLE (here, mean = 175)
    │            ╱      ╲
    │          ╱          ╲
    │      ╱─╯              ╲─╮
    └────┴────┴────┴────┴────┴───►  parameter value
        150   160  175   200  220
        poor  ok   BEST  ok  terrible
```

MLE is the act of **climbing to the peak** — the parameter that explains the
observed data best. (For complex models, an optimizer like gradient descent does
the climbing.)

### Why log-likelihood?

Real datasets have thousands of observations, and multiplying thousands of tiny
probabilities gives absurdly small numbers like $0.0000000000000003$ that cause
computer underflow. So we maximize the **log-likelihood** instead. Logs turn
products into sums:

$$\log(a \times b \times c) = \log a + \log b + \log c$$

Computers love adding, optimization becomes far easier, and — crucially —
**maximizing likelihood and maximizing log-likelihood give the same answer**
(the log is monotonic).

---

## 🔬 Worked Examples — MLE is everywhere

| Model | What MLE finds |
|---|---|
| **Sample mean** | the center that makes Normal data most likely (= the average) |
| **Logistic regression** | the coefficients $\beta_0, \beta_1$ that make the observed 0/1 outcomes most likely |
| **Poisson regression** | the rate/coefficients that make the observed counts most likely |
| **Neural network** | the millions of weights that maximize likelihood (equivalently, minimize a loss) |

For a Poisson model on mutation counts $2, 4, 5, 3, 6, 4$, MLE doesn't ask "what
rate do I *like*?" or "what *sounds* reasonable?" — it asks **"what rate makes
these exact observations most probable?"**

---

## ⚠️ Common Misconceptions

- **"The sample mean is just a definition."** It's the MLE under a Normal model —
  it *falls out* of the likelihood principle, it isn't arbitrary.
- **"Likelihood is the probability the parameter is true."** No — likelihood is the
  probability of the **data** given the parameter, $P(\text{data} \mid \theta)$,
  not $P(\theta \mid \text{data})$. (That flip is the Bayesian posterior —
  [Chapter 7](07-bayesian-thinking.md).)
- **"Log-likelihood gives a different answer."** It gives the *same* optimum;
  logs are used only for numerical convenience.
- **"MLE is always perfect."** Its nice properties (consistency, efficiency) are
  *large-sample* guarantees; with little data it can be biased or unstable.

---

## 🧬 Scientific Applications

- **DESeq2 / edgeR:** fit negative-binomial GLMs to RNA-seq counts by maximum
  likelihood — the statistical heart of differential expression
  ([Chapter 20](20-count-data.md)).
- **Phylogenetics & HMMs:** maximum-likelihood tree inference and gene-finding
  hidden Markov models choose parameters that best explain the sequence data.
- **Variant calling & population genetics:** allele-frequency and genotype
  estimates are maximum-likelihood (or Bayesian) under explicit models.

---

## 🔎 The Reviewer's Perspective

MLE reframes how a reviewer reads "the model was fit": every coefficient is the
answer to *"which parameter value best explains these data, under this model?"*
That immediately raises two questions: **is the model (the likelihood) appropriate
for the data?** and **is there enough data for the large-sample guarantees to
hold?** A maximum-likelihood estimate is only as trustworthy as the model it
maximizes.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The model's parameters were chosen to best fit the training
> data, which is fundamentally different from how statistical models like logistic
> regression work."

> **Evaluation:** "Incorrect contrast. Both are the *same* principle: logistic
> regression chooses coefficients by maximizing likelihood, and neural-network
> training maximizes likelihood (equivalently, minimizes a negative-log-likelihood
> loss). The mathematics differs; the principle — find parameters that best explain
> the observed data — is identical. The claimed fundamental difference is wrong."

The evaluator recognizes MLE as the unifying thread between classical statistics
and machine learning.

---

## ✅ Check Your Understanding

**Q1.** In one sentence, what is Maximum Likelihood Estimation?
**Q2.** 10 tosses, 8 heads. Which is more plausible, $p = 0.1$ or $p = 0.8$? Why?
**Q3.** Why do statisticians often use log-likelihood instead of likelihood?
**Q4.** In logistic regression, where do the coefficients come from?
**Q5.** What is the conceptual connection between logistic regression and neural
networks?

---

## 📝 Sample Answers & Assessment

> **Q1 — Learner:** *"The value of parameters that make the data most likely."*

**Assessment — ✔ Correct.** Tiny refinement: *"MLE finds the parameter values that
maximize the likelihood of observing the data we actually observed."*

> **Q2 — Learner:** *"p = 0.8 makes 8/10 heads most likely. Just the definition of
> MLE."*

**Assessment — ✔ Correct.** Exactly the MLE mindset — look at the evidence, ask
which parameter best explains it.

> **Q3 — Learner:** *"Computers don't like really small numbers (probabilities) and
> because of overflows the calculations get wrong. Log-likelihood makes the numbers
> manageable, and both tell the same story."*

**Assessment — ✔ Correct.** And the deeper reason: logs turn *multiplication into
addition* ($a\cdot b\cdot c \to \log a + \log b + \log c$), which computers handle
far more easily and which makes optimization dramatically simpler.

> **Q4 — Learner:** *(skipped)*

**Assessment — reference.** The coefficients are chosen by **maximizing
likelihood** — the algorithm searches for the $\beta$ values that make the observed
disease outcomes most probable. Not formulas, not magic — optimization.

> **Q5 — Learner:** *(skipped)*

**Assessment — reference.** Both are **MLE plus optimization**. Logistic regression
finds coefficients that maximize likelihood; a neural network finds weights and
biases that maximize likelihood (equivalently, minimize a loss). Different
mathematics, identical principle — which is why ML and statistics are far closer
than they appear.

**Examiner's note.** The instinct — *"which parameter best explains the evidence?"*
— is exactly right. The two skipped questions carry the payoff: **MLE is the single
engine** behind logistic regression, Poisson regression, DESeq2, and neural-net
training alike. That realization is one of the deepest unifying ideas in the field.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Likelihood** | $P(\text{data} \mid \text{parameter})$ — how well a parameter explains the data. |
| **MLE** | Pick the parameter that maximizes the likelihood. |
| **Sample mean** | The MLE of a Normal mean — not an arbitrary formula. |
| **Log-likelihood** | Same optimum, numerically stable (products → sums). |
| **Unifying engine** | Linear/logistic/Poisson regression, GLMs, and neural nets all use MLE. |

**Traps to remember:** likelihood is $P(\text{data}\mid\theta)$, not
$P(\theta\mid\text{data})$ · log-likelihood gives the same answer · MLE's
guarantees are large-sample · an MLE is only as good as its model.

> **Next up:** the most important GLM for genomics — modeling sequencing counts,
> where Poisson meets its overdispersed match: [Chapter 20 — Count Data Models
> (Poisson & Negative Binomial)](20-count-data.md).

---

[← Chapter 18](18-glms.md) · [Table of Contents](../README.md) · [Next: Chapter 20 — Count Data Models →](20-count-data.md)
