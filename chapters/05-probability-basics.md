# Chapter 5 — Probability Basics

> **Part II — Probability**
> [← Chapter 4](04-data-visualization.md) · [Table of Contents](../README.md) · [Next: Chapter 6 — Conditional Probability →](06-conditional-probability.md)

---

This is where real statistical thinking begins. Everything ahead — *p*-values,
confidence intervals, Bayesian inference, machine-learning metrics, diagnostic
tests — rests on probability. Probability is simply the **mathematical language
of uncertainty**, and uncertainty is the permanent condition of working with
samples ([Chapter 1](01-what-is-statistics.md)).

---

## 🎯 The Big Picture

Ask a question you cannot answer with certainty:

> "Will the next mosquito I catch be infected?"

You can't *know*. But you can describe **how likely** it is. That is all
probability does — it puts a number between 0 and 1 on uncertainty, so that we
can reason about it precisely instead of waving our hands.

---

## 🧠 Core Intuition

### Experiment, outcome, event

Three words that appear everywhere:

| Term | Meaning | Example (rolling a die) |
|---|---|---|
| **Experiment** | An action that produces a result | Rolling the die |
| **Outcome** | A single possible result | Rolling a 4 |
| **Event** | A *collection* of outcomes we care about | "an even number" = {2, 4, 6} |

In biology: the **experiment** is "pick a sequencing read at random"; an
**outcome** is "this read is from Virus A"; an **event** is "this read belongs
to any virus in Family X."

### Probability and its scale

Probability measures how likely an event is, on a fixed scale:

$$0 \le P(\text{event}) \le 1$$

```
0 ───────────────────────────── 1
impossible      coin = 0.5     certain
```

- $P = 0$: impossible (rolling a 7 on a six-sided die).
- $P = 1$: certain (rolling *less than* 7).
- $P = 0.5$: happens half the time on average (a fair coin landing heads).

### Two ways to get a probability

**Classical (equally likely outcomes):** count favorable outcomes over total
outcomes.

$$P(4) = \frac{1}{6}, \qquad P(\text{even}) = \frac{|\{2,4,6\}|}{6} = \frac{3}{6} = 0.5$$

**Relative frequency (the long run):** the fraction of times an event occurs
over many repetitions. Toss a coin 10 times and you might get 7 heads
($P \approx 0.7$); toss it 1,000 times and you converge to ~0.502. Probability
is **what happens in the long run** — a direct echo of "larger samples
stabilize estimates" from [Chapter 1](01-what-is-statistics.md).

### The complement rule

The probability that an event does *not* happen:

$$P(A^c) = 1 - P(A)$$

If disease prevalence is 10%, then $P(\text{no disease}) = 1 - 0.10 = 0.90$. If
virus prevalence is 5%, a random sample is virus-free with probability
$1 - 0.05 = 0.95$. Often the complement is far easier to compute than the event
itself — a trick we'll lean on constantly.

### Independence

Two events are **independent** if one occurring does not change the probability
of the other.

- Coin toss #1 and coin toss #2 are independent: even after five heads, the next
  toss is still $P(\text{heads}) = 0.5$. **A coin has no memory.**

---

## 👁️ Visual Intuition — abundance *is* probability

In metagenomics, true abundances translate directly into probabilities. If a
sample truly contains:

| Virus | True proportion | $P(\text{random read} = \text{virus})$ |
|---|:---:|:---:|
| A | 70% | 0.7 |
| B | 20% | 0.2 |
| C | 10% | 0.1 |

then picking a read at random *is* a probability experiment, with
$P(A) = 0.7$, and so on. This connection — abundance ↔ probability — is the
hinge that later opens up binomial distributions, Bayesian inference, and
classifier scores.

---

## ⚠️ Common Misconceptions

**The Gambler's Fallacy.** After `H H H H H`, many people feel "tails is due."
Wrong: the next toss is still $0.5$. Independent random events do not
"compensate" for their past. The same error in research: *"100 patients
responded to treatment, so patient 101 surely will too"* — each patient is a
fresh, independent observation.

**Confusing probability with certainty.** Most biological systems are
*probabilistic*, not deterministic. "The patient has the mutation, therefore
disease *will* occur" is wrong; the mutation *increases risk*. Replacing "will"
with "is more likely to" is often the entire fix.

**Treating one observation as an estimate.** A single positive sample does not
establish that something is "common." One data point carries almost no
information about a population proportion.

---

## 🧬 Scientific Applications

- **Diagnostics:** sensitivity and specificity are probabilities — the
  foundation of [Chapter 6](06-conditional-probability.md) and
  [Chapter 7](07-bayesian-thinking.md).
- **Metagenomics:** read-level probabilities feed taxonomic classifiers; the
  probability a read is correctly assigned depends on abundance and reference
  completeness.
- **Genetics:** penetrance is literally $P(\text{disease} \mid \text{genotype})$ —
  rarely 1.0, which is why "carries the variant" ≠ "will get the disease."
- **Machine learning:** a classifier's output score is a probability; calibrated
  models report it honestly ([Chapter 25](25-calibration.md)).

---

## 🔎 The Reviewer's Perspective

> "We observed one pathogen-positive sample; therefore the pathogen is common."

> **Reviewer:** "A single observation is insufficient to estimate prevalence. The
> claim treats one data point as a reliable population proportion and reports no
> uncertainty."

> "The patient carries the risk mutation, therefore disease will occur."

> **Reviewer:** "This treats a *probabilistic association* as a *deterministic
> outcome*. Penetrance is rarely complete; the mutation raises risk, it does not
> guarantee the phenotype."

Both critiques are probabilistic thinking applied at first read.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Because the mutation is associated with disease, the patient
> will develop disease."

> **Evaluation (low score):** "The response converts a probabilistic association
> into a deterministic certainty. A calibrated answer would state that the
> mutation increases disease risk, with the magnitude depending on penetrance
> and other factors."

The recurring AI failure mode: collapsing "more likely" into "will happen." A
strong evaluator catches the missing uncertainty every time.

---

## ✅ Check Your Understanding

**Q1.** A fair six-sided die is rolled. What is $P(5)$?
**Q2.** What is $P(\text{odd number})$?
**Q3.** If disease prevalence is 3%, what is the probability a random individual
does **not** have the disease?
**Q4.** A coin lands heads five times in a row. What is the probability the next
toss is heads? Why?
**Q5.** *(Reviewer)* A paper states: *"A mutation was observed in one patient.
Therefore the mutation causes disease."* What is the main reasoning flaw?

---

## 📝 Sample Answers & Assessment

> **Q1 — Learner:** *"1/6."* — **10/10.** ✔ Six equally likely faces.

> **Q2 — Learner:** *"3/6 ⇒ 1/2."* — **10/10.** ✔ Favorable outcomes {1,3,5}.

> **Q3 — Learner:** *"1 − 0.03 = 0.97."* — **10/10.** ✔ Textbook complement rule.

> **Q4 — Learner:** *"Still 1/2. A coin does not have memory."* — **10/10.**
Exactly the intuition behind independence. Reviewer phrasing: *"Previous tosses
do not affect future tosses because coin tosses are independent events."*

> **Q5 — Learner:** *"There is not enough evidence to support the claim. There is
> no uncertainty, no effect size. Only one observation."*

**Assessment — 9/10.** Good scientific reasoning, but there's a deeper flaw
worth naming. Beyond the tiny sample, the statement leaps from *"mutation
observed"* to *"mutation causes disease"* — a **correlation-to-causation** jump.
Even with the mutation seen in *many* patients, causation would require ruling
out alternative explanations (the heart of [Chapter 15](15-correlation-causation.md)
and Part IX).

> **Reviewer phrasing:** "The conclusion infers causation from a single
> observation, without establishing a causal relationship or excluding
> alternative explanations."

**Examiner's note.** The standout strength here is *answering with reasoning
rather than memorized formulas* — exactly what statistics rewards. The one thing
to add to Q5: name the **correlation ≠ causation** leap explicitly, not just the
small sample.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Experiment / outcome / event** | An action, a single result, and a set of results we care about. |
| **Probability** | A number in $[0,1]$ measuring how likely an event is. |
| **Classical probability** | Favorable outcomes ÷ total equally likely outcomes. |
| **Relative frequency** | Long-run fraction; stabilizes as repetitions grow. |
| **Complement rule** | $P(A^c) = 1 - P(A)$ — often the easy route. |
| **Independence** | One event doesn't change another's probability (coins have no memory). |
| **Gambler's fallacy** | Past random outcomes don't make a future one "due." |

**Traps to remember:** probabilistic ≠ deterministic ("will" vs. "more likely")
· independent events don't compensate · one observation is not a prevalence
estimate · association is not causation.

> **Next up:** the single idea that powers diagnostic testing and exposes the
> most famous error in medical statistics — [Chapter 6 — Conditional
> Probability](06-conditional-probability.md).

---

[← Chapter 4](04-data-visualization.md) · [Table of Contents](../README.md) · [Next: Chapter 6 — Conditional Probability →](06-conditional-probability.md)
