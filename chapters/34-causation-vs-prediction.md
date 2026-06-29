# Chapter 34 — Causation vs. Prediction

> **Part IX — Causal Inference**
> [← Chapter 33](33-hierarchical-mixed-models.md) · [Table of Contents](../README.md) · [Next: Chapter 35 — Confounding, DAGs & Simpson's Paradox →](35-dags-simpsons.md)

---

This chapter separates *data scientists* from *scientists*. A model can make
**perfect predictions while teaching us absolutely nothing about biology** — and
this happens constantly. Distinguishing "what will happen?" from "what causes it?"
is the foundation of real science, and the single skill that most often exposes a
convincing-but-wrong AI answer.

---

## 🎯 The Big Picture

Two questions that *sound* similar but are profoundly different:

| | **Prediction** | **Causation** |
|---|---|---|
| Asks | "Can I accurately guess $Y$?" | "What actually *produces* $Y$?" |
| Cares about | accuracy | mechanism |
| Formally | $P(Y \mid X)$ — *observe* $X$ | $P(Y \mid \text{do}(X))$ — *force* $X$ |

The notation captures everything. $P(Y \mid X)$ asks *"what happens when we
**observe** $X$?"* — that's prediction. $P(Y \mid \text{do}(X))$ asks *"what happens
when we **intervene** to set $X$?"* — that's causation. **They are not the same.**

> Observational: "antibiotic use correlates with higher infection severity."
> Causal: "if we *force* antibiotics, does severity go up or down?" Sicker patients
> get more antibiotics — so the observational correlation can point the *opposite*
> way from the intervention.

---

## 🧠 Core Intuition

### The rooster that "causes" sunrise

Every morning the rooster crows, then the sun rises. A model `crowing → sunrise`
would predict sunrise with ~100% accuracy. But the rooster does **not** cause the
sun to rise. **Perfect prediction, zero causal truth.** That gap is the whole
chapter.

### Confounders create predictive-but-false relationships

A **confounder** influences both $X$ and $Y$ ([Chapter 15](15-correlation-causation.md)).
Ice-cream sales predict drownings — because **temperature** drives both. The
predictive link is real; the causal story is wrong.

In biology: animals with high viral load have lower weight. Does the virus *cause*
weight loss? Maybe — or poor health causes *both* weight loss *and* higher viral
replication. **Same data, opposite causal stories, and prediction alone cannot
tell them apart.**

### Why ML often doesn't care — and why that's dangerous

Most ML optimizes prediction accuracy and *nothing else.* The algorithm is
perfectly happy if prediction works and the explanation is nonsense:

> Disease samples sequenced in Lab A, healthy in Lab B → the model learns **"Lab"**,
> hits **99% accuracy**, and delivers **0% biological insight**
> ([Chapter 29](29-batch-effects.md)).

This is why "Feature X predicts Y" must never be read as "Feature X causes Y."

```mermaid
flowchart LR
    P["Prediction<br/>P(Y | X)"] -->|"asks"| Q1["What will happen?"]
    C["Causation<br/>P(Y | do(X))"] -->|"asks"| Q2["Why does it happen?<br/>What if we intervene?"]
    style P fill:#eef3ff,stroke:#5577cc
    style C fill:#eafbea,stroke:#33aa55
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Prediction  P(Y | X)      → asks: What will happen?
Causation   P(Y | do(X))  → asks: Why does it happen? What if we intervene?
```

</details>

### Randomization breaks confounding

Randomized experiments are the causal gold standard because random assignment
makes treatment **independent of confounders** — measured *and* unmeasured. On
average, treatment and control groups match on everything else, so a difference in
$Y$ can be attributed to $X$ ([Chapter 30](30-experimental-design.md)). Most
biological data, though, are **observational** (metagenomics, ecology,
epidemiology) — valuable, but causal claims are harder because confounders lurk.

---

## ⚠️ Common Misconceptions

- **"High accuracy means we understand the mechanism."** The rooster predicts
  sunrise perfectly. Accuracy ≠ explanation.
- **"P(Y | X) tells me if X causes Y."** It tells you *prediction*; causation
  needs $P(Y \mid \text{do}(X))$ — an intervention.
- **"A good biomarker is a cause."** Many published biomarkers are predictive
  correlates, not causal drivers.
- **"Prediction and causation are rivals."** They answer *different* questions; a
  model can excel at one and fail the other.

---

## 🧬 Scientific Applications

- **RNA-seq:** "Gene A is high in disease" — does A *cause* disease or *respond* to
  it? Prediction can't say.
- **Metagenomics:** "Bacterium X predicts disease" (useful diagnostic) is different
  from "Bacterium X *contributes to* disease" (a mechanism, a drug target).
- **Breeding:** a marker can predict yield via linkage disequilibrium yet be
  non-causal — and selection on it fails once recombination breaks the linkage
  ([Chapter 36](36-causal-tools.md)).
- **AI evaluation:** LLM answers often sound convincing precisely because they
  *silently* slide from correlation to causation — a top thing to catch.

---

## 🔎 The Reviewer's Perspective

Whenever a reviewer reads *"Feature X predicts Y,"* they immediately ask:
**predicts, or causes?** Papers routinely switch between the two without noticing.
A predictive model is sufficient for a diagnostic; a causal claim (this gene drives
disease, this treatment works) demands intervention, randomization, or a careful
causal-inference design.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Bacterium X is highly predictive of disease (AUC 0.95),
> demonstrating that it drives disease progression."

> **Evaluation:** "The response slides from prediction to causation. High predictive
> accuracy (a correlate) does not establish that X *drives* disease — X could be a
> consequence of disease, or both could share a confounder (immune status, diet).
> A causal claim requires intervention or a causal-inference design (RCT,
> Mendelian randomization), none of which is reported."

Catching the silent correlation→causation jump is one of the most valuable
evaluator reflexes.

---

## ✅ Check Your Understanding

**Q1.** Why does correlation not imply causation?

**Q2.** What is a confounder?

**Q3.** Can a model achieve excellent prediction accuracy while learning the wrong
biological mechanism? Why?

**Q4.** Why are randomized experiments useful for causal inference?

**Q5.** A bacterial species strongly predicts disease. What additional evidence
would you want before claiming the bacterium *causes* the disease?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"A completely different variable can explain both variables.
> Correlation is prediction; it doesn't show causation."* — **✔ Correct.** The
"completely different variable" is the confounder.

> **Q2 — Sample answer:** *"A separate variable from the predictor and response that
> explains both — e.g., ice-cream sales and drowning both go up, but temperature
> explains both."* — **✔ Excellent.** Textbook confounder.

> **Q3 — Sample answer:** *"Yes. The model optimizes prediction accuracy, not mechanism.
> If training came from Lab A and test from Lab B, it might learn the lab instead of
> biology — yet predict fantastically."* — **✔ Excellent.** Exactly the
batch-as-predictor failure: 99% accuracy, 0% insight.

> **Q4 — Sample answer:** *"It randomly assigns confounders to both control and test
> groups, so the result is causal. For ice-cream/drowning, temperature would be
> randomized across both groups, and the ice-cream–drowning link would vanish."* —
> **✔ Excellent.** Precisely — randomization makes treatment independent of
confounders (measured and unmeasured), which is *why* the spurious link disappears.

> **Q5 — Sample answer (target standard).** Before claiming causation, you'd want:
> **(1)** intervention evidence — does manipulating the bacterium (gnotobiotic
> colonization, antibiotic depletion) change disease? **(2)** confounder control —
> rule out immune status, diet, host genetics, batch. **(3)** temporality — does the
> bacterium *precede* disease onset? **(4)** dose–response and mechanism — a
> plausible biological pathway. **(5)** ideally, a randomized or
> Mendelian-randomization design ([Chapter 36](36-causal-tools.md)). Prediction is
> the starting point, not the proof.

**Takeaway.** The instinct is exactly right: a model can be *fantastic* at
prediction while learning a technical artifact. The one habit to formalize is the
*evidence ladder* for a causal claim (intervention → confounder control →
temporality → mechanism) — that's what turns "X predicts Y" into "X causes Y," and
it's the spine of the next two chapters.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Prediction** | $P(Y\mid X)$ — guess $Y$ from observed $X$; cares about accuracy. |
| **Causation** | $P(Y\mid\text{do}(X))$ — effect of *intervening* on $X$; cares about mechanism. |
| **Rooster lesson** | Perfect prediction ≠ causal truth. |
| **Confounder** | Drives both $X$ and $Y$, faking a predictive link. |
| **Randomization** | Makes treatment independent of confounders → enables causal claims. |
| **Observational data** | Useful, but causal claims need extra care. |

**Traps to remember:** accuracy ≠ explanation · "predicts" ≠ "causes" · ML happily
learns artifacts · causal claims need intervention or a causal design.

> **Next up:** the tool for reasoning about *what to control for* — and the paradox
> that makes aggregated data lie: [Chapter 35 — Confounding, DAGs & Simpson's
> Paradox](35-dags-simpsons.md).

---

[← Chapter 33](33-hierarchical-mixed-models.md) · [Table of Contents](../README.md) · [Next: Chapter 35 — Confounding, DAGs & Simpson's Paradox →](35-dags-simpsons.md)
