# Chapter 7 — Bayesian Thinking

> **Part II — Probability**
> [← Chapter 6](06-conditional-probability.md) · [Table of Contents](../README.md) · [Next: Chapter 8 — Hypothesis Testing →](08-hypothesis-testing.md)

---

If this course could teach only one chapter to scientists, clinicians,
reviewers, and AI evaluators, it would be this one. Bayesian thinking answers a
single, profound question:

> **How should my belief change after seeing new evidence?**

It is also the chapter that produces the most genuine *shock* — the moment you
realize a "99% accurate" test can be wrong most of the time.

---

<details>
<summary>🧬 <b>Biology primer</b> — genes, expression, and diagnostic tests (new to the biology? expand this)</summary>

- **A diagnostic test** (PCR, antigen test, ELISA, a screening assay) returns *positive* or *negative* for some condition — an infection, a mutation, a disease.
- **Sensitivity** = of the people who truly *have* the condition, what fraction the test correctly flags positive. **Specificity** = of the people who truly *don't*, what fraction it correctly clears.
- **Prevalence** = how common the condition actually is in the population being tested. This is the piece people forget — and the whole point of this chapter is that a test's reliability depends on it.
- A test is never "99% accurate" in a vacuum: the same test is trustworthy when screening a high-risk clinic and nearly useless when screening the whole healthy population, purely because prevalence changed.

</details>

---

## 🎯 The Big Picture

A positive medical test feels like it should mean "you almost certainly have the
disease." Whether that's true depends on something the test result alone can't
tell you: **how common the disease is to begin with.** Bayesian reasoning is the
machinery for combining:

1. what you believed **before** the evidence (the *prior* — here, the
   prevalence), with
2. the **new evidence** (the test result),

to get an updated belief (the *posterior*). Ignore the prior and you will be
confidently, dangerously wrong.

---

## 🔬 The Worked Example That Changes Minds

A disease with **1% prevalence**. A test with **99% sensitivity** and **95%
specificity**:

$$P(\text{positive}\mid\text{disease}) = 0.99, \qquad P(\text{negative}\mid\text{no disease}) = 0.95$$

so the false-positive rate is $1 - 0.95 = 0.05$.

**A patient tests positive. What is $P(\text{disease}\mid\text{positive})$?**
Most people answer "about 99%." Let's count, using 10,000 people:

```mermaid
flowchart TD
    Pop["10,000 people"]
    Pop -->|"1% prevalence"| D["100 have disease"]
    Pop -->|"99%"| H["9,900 healthy"]
    D -->|"sensitivity 99%"| TP["99 test positive<br/>(True Positives)"]
    D -->|"1%"| FN["1 tests negative<br/>(False Negative)"]
    H -->|"false-positive 5%"| FP["495 test positive<br/>(False Positives)"]
    H -->|"specificity 95%"| TN["9,405 test negative<br/>(True Negatives)"]
    style TP fill:#eafbea,stroke:#33aa55
    style FP fill:#fde8e8,stroke:#cc5555
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
10,000 people
├─ 1% prevalence → 100 have disease
│        ├─ sensitivity 99% → 99 test positive   (True Positives)
│        └─ 1%              →  1 tests negative   (False Negative)
└─ 99%           → 9,900 healthy
         ├─ false-positive 5% → 495 test positive (False Positives)
         └─ specificity 95%   → 9,405 test negative (True Negatives)
```

</details>

Now look **only at the people who tested positive** — there are $99 + 495 = 594$
of them, and only 99 truly have the disease:

$$P(\text{disease}\mid\text{positive}) = \frac{99}{594} \approx 0.167 = 16.7\%$$

> **The shock.** A test that is 99% sensitive and 95% specific yields a positive
> result that means only a **~17% chance of disease.** Why? Because the disease
> is *rare*, the few true positives are swamped by false positives drawn from the
> huge healthy majority.

This is **base-rate neglect**, and it is everywhere.

---

## 🧠 Core Intuition — Prior, Evidence, Posterior

Three words carry Bayesian reasoning:

| Term | Meaning | In the example |
|---|---|---|
| **Prior** | Belief *before* the evidence | prevalence = 1% |
| **Evidence** | The new observation | a positive test |
| **Posterior** | Updated belief *after* the evidence | ≈ 17% |

The formal statement is **Bayes' theorem**:

$$P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}$$

Don't memorize it yet — understand the *logic*. The posterior $P(A\mid B)$ takes
the prior $P(A)$ and reweights it by how well the evidence fits. When the prior
is tiny (a rare disease), even strong evidence leaves the posterior modest.

> **Why "natural frequencies" feel easier.** Notice we never plugged numbers into
> the formula — we counted people out of 10,000. Decades of research (Gigerenzer
> and colleagues) show that re-expressing the problem as *counts of people*
> instead of *probabilities* makes base-rate reasoning click for almost
> everyone. When a Bayesian problem confuses you, **build the 10,000-person
> table.**

---

## ⚠️ Common Misconceptions

- **"High sensitivity ⇒ reliable positives."** Sensitivity is
  $P(+\mid\text{disease})$; it says nothing about prevalence. The reliability of
  a positive, $P(\text{disease}\mid+)$, can be low for rare conditions.
- **Base-rate neglect.** Forgetting the prior is the single most common Bayesian
  error — in patients, doctors, journalists, and AI alike.
- **"Accuracy tells me how trustworthy a prediction is."** A 99%-accurate
  classifier on a rare class can still have terrible *precision* — same math,
  different vocabulary ([Chapter 24](24-classifier-evaluation.md)).
- **Confusing specificity with the false-positive rate.** Specificity is
  $P(-\mid\text{healthy})$; the false-positive rate is its **complement**,
  $1 - \text{specificity}$. (This exact slip appears in the assessment below — it
  is extremely common.)

---

## 🧬 Scientific Applications

- **Diagnostics & screening:** the reason mass-screening for rare diseases
  generates floods of false alarms — and why confirmatory testing exists.
- **Metagenomic classification:** "the classifier is 99% accurate, so a 'Virus X'
  call is 99% reliable" is the same fallacy. For a *rare* taxon, most positive
  calls can be false — which is why orthogonal confirmation (e.g., assembly,
  BLAST) matters ([Chapter 24](24-classifier-evaluation.md),
  [Chapter 40](40-ai-evaluator.md)).
- **Variant calling:** the posterior probability a called variant is real depends
  on its prior frequency, not just the caller's per-site error rate.
- **Everyday reasoning:** updating beliefs proportionally to evidence — the core
  of good scientific judgment — *is* Bayesian thinking
  ([Chapter 37](37-evidence-hierarchies.md)).

---

## 🔎 The Reviewer's Perspective

> "Test sensitivity is 99%, therefore positive results are highly reliable."

> **Reviewer:** "What is the **prevalence**? Without it, the positive predictive
> value is undefined. For a rare condition, a 99%-sensitive test can still yield
> mostly false positives. The claim is incomplete as stated."

The reflex — *"where is the base rate?"* — is the signature of someone who
internalized this chapter.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The model is 99% accurate, therefore every positive
> prediction is 99% reliable."

> **Evaluation (low score):** "Accuracy does not determine the probability that a
> positive prediction is correct. That quantity (precision / positive predictive
> value) depends on class prevalence. For rare classes, false positives can
> dominate. The answer commits base-rate neglect."

A calibrated answer always asks for the prior. An overconfident one assumes the
posterior equals the sensitivity.

---

## ✅ Check Your Understanding

A disease affects **2% of people**. A test has **90% sensitivity** and **90%
specificity**. Assume **10,000 people**.

**Q1.** How many people have the disease?

**Q2.** How many diseased people test positive?

**Q3.** How many healthy people test positive (falsely)?

**Q4.** How many total positive tests occur?

**Q5.** Among positive tests, what proportion truly have the disease?

Build the 10,000-person table — no calculator beyond simple arithmetic needed.

---

## 📝 Sample Answers & Assessment

> **Sample answers:** *"Q1: 10000×0.2 = 200. Q2: 200×0.9 = 180. Q3:
> 9800×0.9 = 8820 false positives. Q4: 180 + 8820 = 9000. Q5: 180/(180+8820)."*

The Bayesian *workflow* is correct — and one important error propagates through
the answer. Let's walk it.

**Q1 — 200 diseased. ✔ (answer correct).** Note the expression should be
$10{,}000 \times 0.02$ (2% = 0.02, not 0.2); the arithmetic landed on 200 anyway.

**Q2 — True positives = 180. ✔.** $200 \times 0.90 = 180$.

**Q3 — the critical mistake.** Specificity 90% means
$P(\text{negative}\mid\text{healthy}) = 0.90$. It does **not** mean the *positive*
rate among healthy people is 0.90. The false-positive rate is the **complement**:

$$P(\text{positive}\mid\text{healthy}) = 1 - 0.90 = 0.10$$

So among $10{,}000 - 200 = 9{,}800$ healthy people:

$$\text{False positives} = 9{,}800 \times 0.10 = 980 \quad(\text{not } 8{,}820).$$

A common slip is to use specificity (0.9) where the *false-positive rate* (0.1)
belongs — the specificity/complement trap flagged above.

**Q4 — total positives.** $TP + FP = 180 + 980 = 1{,}160$.

**Q5 — the posterior.**

$$P(\text{disease}\mid\text{positive}) = \frac{180}{1{,}160} \approx 0.155 = 15.5\%$$

> **The Bayesian shock, again.** 90% sensitivity *and* 90% specificity, yet a
> positive test means only a **15.5%** chance of disease — because at 2%
> prevalence the false positives (980) far outnumber the true positives (180).

**Takeaway.** The reasoning structure was exactly right — the entire
result hinged on one conceptual point: **specificity is not the false-positive
rate; its complement is.** This is the same family of error as the conditional
flip in [Chapter 6](06-conditional-probability.md). Guardrail: before computing
false positives, write `FP rate = 1 − specificity` explicitly, every time.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Prior** | What you believed before the evidence (often the base rate / prevalence). |
| **Evidence** | The new observation (e.g., a positive test). |
| **Posterior** | Updated belief = prior reweighted by evidence. |
| **Bayes' theorem** | $P(A\mid B) = \dfrac{P(B\mid A)P(A)}{P(B)}$ — understand the logic before the algebra. |
| **Base-rate neglect** | Forgetting the prior; the most common Bayesian error. |
| **FP rate = 1 − specificity** | Specificity is $P(-\mid\text{healthy})$, not the false-positive rate. |
| **Natural frequencies** | Counting people out of 10,000 makes the math intuitive. |

**Traps to remember:** a positive result means different things for rare vs.
common conditions · sensitivity/accuracy ≠ predictive value · always ask "what's
the prevalence?" · build the 10,000-person table when confused.

> **End of Part II.** You now speak the language of uncertainty. Next we use it to
> make decisions from data — starting with the most used and most misused tool in
> science: [Chapter 8 — Hypothesis Testing and *p*-values](08-hypothesis-testing.md).

---

[← Chapter 6](06-conditional-probability.md) · [Table of Contents](../README.md) · [Next: Chapter 8 — Hypothesis Testing →](08-hypothesis-testing.md)
