# Chapter 39 — Survival Analysis

> **Part X — Scientific Reasoning & the Reviewer's Mind**
> [← Chapter 38](38-failure-modes.md) · [Table of Contents](../README.md) · [Next: Chapter 40 — Thinking Like an AI Evaluator →](40-ai-evaluator.md)

---

Survival analysis is one of the most important statistical fields in medicine,
cancer genomics, epidemiology, livestock breeding, infectious disease, and ecology.
Its defining twist is the question it asks:

> Not *"Does an event happen?"* but ***"When* does the event happen?"**

Two concepts — **censoring** and **hazard** — separate people who truly understand
survival analysis from those who merely run the software.

---

<details>
<summary>🧬 <b>Biology primer</b> — time-to-event and censoring (new to the biology? expand this)</summary>

- **Time-to-event (survival) data.** Instead of "did it happen?", you measure *how long until* an event — death, relapse, tumor progression, recovery, device failure.
- **Censoring.** Often the event hasn't happened yet when the study ends, or a patient drops out. You then know only that they survived *at least* this long — partial information that must not be thrown away.
- **Hazard.** The instantaneous risk of the event right now, given survival so far. A **hazard ratio** of 0.5 means roughly half the instantaneous risk — protective if the event is death, but harmful if the event is *recovery*.
- **Why ordinary methods fail.** You can't just average survival times (censored patients have no final time) or run a t-test — which is exactly why survival-specific methods exist.

</details>

---

## 🎯 The Big Picture

Study time-to-death for cancer patients:

| Patient | Outcome |
|---|---|
| A | dies at 3 months |
| B | dies at 12 months |
| C | **still alive when the study ends** |

What value do you give Patient C? You don't know their death time — only that it's
*beyond* the study window. Ordinary regression has no good answer, and *throwing C
away* biases survival downward (you'd disproportionately discard long survivors).
Survival analysis is built precisely to use C's partial information.

---

## 🧠 Core Intuition

### Censoring — partial information, not missing information

A **right-censored** observation is one where the event hasn't happened by the end
of observation:

$$T > t \quad\text{(we know survival exceeds } t \text{, but not the exact } T\text{)}$$

Patient C ("alive at 24 months") tells us $T > 24$ — genuinely valuable. In a
mosquito infection experiment, mosquitoes still alive when the experiment ends are
censored. Discarding them is **informative loss of data** and biases the result.

### The survival function $S(t)$

$$S(t) = P(\text{survive beyond time } t)$$

E.g. $S(12) = 0.8$ means 80% survive past 12 months. It starts at 1 and decreases
over time.

### Hazard — the concept students fight hardest

**Hazard is not probability.** Hazard is the *instantaneous risk* — "given survival
until now, how dangerous is the very next moment?" It changes over time (low in
year 1, high in year 5 for many cancers).

> **The bucket analogy:** imagine a bucket filling with water.
> **Probability** = how much water is *already in* the bucket (accumulates over
> time). **Hazard** = how *fast* water is entering *right now* (an instantaneous
> rate). Conflating the two is the most common survival-analysis error.

### Kaplan–Meier curves and the log-rank test

A **Kaplan–Meier curve** plots $S(t)$ as a descending step function; steeper drops
mean more events. To compare two groups:

```
Survival
1.0 ┤■■■□□
    │    ■■■□□□        ── Treatment A (survives longer)
    │       ■■■□□□
0.5 ┤····■■■···□□□·······
    │       ▨▨▨        ── Treatment B (drops faster)
    │          ▨▨▨▨
0.0 ┤              ▨▨▨▨▨▨
    └────────────────────► time
```

The **log-rank test** compares whole curves with $H_0:$ *the survival curves are
the same.*

### The Cox proportional-hazards model and the hazard ratio

The Cox model is **regression for time-to-event data**:

$$h(t) = h_0(t)\, e^{\beta X} \quad\Longleftrightarrow\quad \text{hazard} = \text{baseline hazard} \times \text{effect of predictors}$$

Its key output is the **hazard ratio (HR)**:

| HR | Meaning (event = death) |
|---|---|
| 2 | events occur ~twice as fast → harmful |
| 1 | no difference |
| 0.5 | events occur ~half as fast → protective |

> **HR is neutral until you define the event.** $HR = 0.5$ is *protective* if the
> event is death, but means *slower recovery* if the event is recovery. Always read
> the HR against the event definition.

---

## ⚠️ Common Misconceptions

- **"Drop the patients still alive at study end."** That discards real information
  ($T > t$) and biases survival estimates downward.
- **"Hazard = probability."** Hazard is an instantaneous *rate*; probability
  accumulates. (Bucket: flow rate vs. water level.)
- **"HR = 0.5 is always good."** Only if the event is bad (death). For a desirable
  event, a low HR is unfavorable.
- **"Use ordinary regression on survival times."** It mishandles censoring and the
  time-to-event structure.

---

## 🧬 Scientific Applications

- **Cancer genomics:** a mutation with $HR = 3$ → carriers progress ~3× faster; a
  staple of biomarker survival studies.
- **Breeding:** event = "cow leaves herd," time = months after first calving →
  which genotype increases longevity ($HR < 1$)?
- **Metagenomics / microbiome medicine:** event = viral clearance, time = days
  post-infection → which microbiome composition speeds recovery?
- **Vector biology:** mosquito survival under infection — event = death, censoring =
  alive at experiment's end.

---

## 🔎 The Reviewer's Perspective

A reviewer of a survival study checks: How was **censoring** handled (and is it
*non-informative*)? Does the **proportional-hazards** assumption hold (or do the
curves cross)? Is the **hazard ratio** interpreted correctly against the event
definition, with a confidence interval? And were confounders adjusted in the Cox
model ([Chapter 36](36-causal-tools.md))?

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The treatment group had a hazard ratio of 0.5, meaning 50% of
> patients survived."

> **Evaluation:** "Misinterpretation. $HR = 0.5$ means the *instantaneous event
> rate* is half that of the comparison group at any moment — **not** that 50%
> survived (that would be a point on the survival curve, $S(t)$). HR is a relative
> *rate*, not a survival *proportion*."

Confusing the hazard ratio with a survival probability is a classic, high-value
error to catch.

---

## ✅ Check Your Understanding

**Q1.** Why can't we simply exclude patients still alive when the study ends?

**Q2.** What information do we still obtain from a censored observation?

**Q3.** If a genotype has a hazard ratio of 0.5, what does that mean biologically?

**Q4.** Why is hazard not the same as probability?

**Q5.** In a mosquito infection experiment, give reasonable definitions of Event,
Time, and Censoring.

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"That would bias our claim. They are valid observations."* —
> **✔ Correct.** The deeper reason: those patients carry information ($T > t$).
Dropping long survivors **systematically biases survival downward** — *informative
loss of data.*

> **Q2 — Sample answer:** *"We know the event hasn't happened yet, but not when it
> eventually will."* — **✔ Perfect.** A censored observation contributes $T > t$ —
partial information that survival methods are designed to use efficiently.

> **Q3 — Sample answer:** *"The genotype halves the negative impact compared to not having
> it."*

**Assessment — ✔ Almost; sharpen it.** $HR = 0.5$ means *the instantaneous event
rate is half as large at any given time.* And the interpretation depends on the
event: if the event is **death**, $HR = 0.5$ is **protective**; if the event is
**recovery**, $HR = 0.5$ means **slower recovery.** The hazard ratio itself is
neutral until you name the event.

> **Q4 — Sample answer:** *"Hazard is the instantaneous risk of the event; hazard =
> baseline hazard × effect of predictors. It is not probability."* — **✔ Excellent.**
Exactly. Probability *accumulates* over time; hazard is the instantaneous *rate*
right now (the bucket's inflow vs. its water level).

> **Q5 — Sample answer:** *"Event = mosquito death; Time = time to death; Censoring =
> mosquitoes alive at the end."* — **✔ Perfect.** That's exactly how many vector-
biology survival studies are set up.

**Takeaway.** You consistently reason from biological intuition rather than
memorized definitions — exactly right for the two hard ideas here. The one
refinement: state the HR as a *rate* ratio and tie its meaning to the *event
definition* (protective vs. slower recovery). Censoring and hazard are the two
concepts that separate true understanding from button-pushing, and you have both.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Time-to-event** | The question is *when*, not just *whether*. |
| **Censoring** | $T > t$: partial info from subjects without the event yet — keep it. |
| **Survival function $S(t)$** | Probability of surviving beyond $t$. |
| **Hazard** | Instantaneous event *rate* (not probability) — the bucket's inflow. |
| **Kaplan–Meier / log-rank** | Plot and compare survival curves between groups. |
| **Cox model / HR** | Regression for survival; HR is a relative rate, read vs. the event. |

**Traps to remember:** don't discard censored subjects · hazard ≠ probability ·
HR is a rate ratio, not a survival fraction · its meaning flips with the event
definition.

> **Next up:** the capstone — assembling everything into the skill of judging
> scientific reasoning itself, human or machine-generated: [Chapter 40 — Thinking
> Like an AI Evaluator](40-ai-evaluator.md).

---

[← Chapter 38](38-failure-modes.md) · [Table of Contents](../README.md) · [Next: Chapter 40 — Thinking Like an AI Evaluator →](40-ai-evaluator.md)
