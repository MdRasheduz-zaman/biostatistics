# Chapter 9 — Type I & Type II Errors and Power

> **Part III — Statistical Inference**
> [← Chapter 8](08-hypothesis-testing.md) · [Table of Contents](../README.md) · [Next: Chapter 10 — Confidence Intervals →](10-confidence-intervals.md)

---

This is where statistics stops feeling like formulas and starts feeling like
**decision-making under uncertainty**. Every hypothesis test is a decision, and
every decision can go wrong in exactly two ways. Understanding those two errors —
and the *power* to avoid one of them — is the backbone of experimental design,
diagnostics, and machine-learning evaluation.

---

## 🎯 The Big Picture

You will either **reject $H_0$** or **fail to reject $H_0$**. Reality is either
*$H_0$ is true* (no effect) or *$H_0$ is false* (real effect). Cross those and you
get four boxes — two correct, two mistakes:

| Reality ↓ \ Decision → | **Reject H₀** | **Fail to reject H₀** |
|---|---|---|
| **H₀ true** (no effect) | ❌ **Type I error** (false positive) | ✅ Correct |
| **H₀ false** (real effect) | ✅ Correct (a "hit") | ❌ **Type II error** (false negative) |

The entire chapter lives in this 2×2 table.

---

## 🧠 Core Intuition

### Type I error (false positive), rate $\alpha$

You declare an effect that **isn't there** — a false alarm. You said "the patient
has the disease," but they're healthy. In metagenomics: you "detect" a virus
that's actually absent (contamination, misclassification, noise).

$$\alpha = P(\text{reject } H_0 \mid H_0 \text{ true})$$

By convention $\alpha = 0.05$: we tolerate a 5% false-positive rate. (This
threshold is a *convention*, not a law of nature — see below.)

### Type II error (false negative), rate $\beta$

A real effect exists and you **miss it**. You said "no disease," but the patient
is sick. You failed to detect a rare virus that was truly present.

$$\beta = P(\text{fail to reject } H_0 \mid H_0 \text{ false})$$

### Power = 1 − β

**Power** is the probability of *correctly detecting a real effect*:

$$\text{Power} = 1 - \beta = P(\text{reject } H_0 \mid H_0 \text{ false})$$

It answers the question every experimenter should ask *before* running the study:
**"if the effect is real, how likely am I to catch it?"** A study with low power
is a study set up to miss its own discovery.

---

## 👁️ Visual Intuition — the two distributions

Picture two bell curves: results when $H_0$ is true (no effect) and when $H_A$ is
true (real effect). You pick a **cutoff**; everything to its right you "call
positive." The two error types are the two overlapping tails:

```
        H0 true (no effect)        HA true (real effect)
              ╱▔▔╲                       ╱▔▔╲
             ╱    ╲                     ╱    ╲
        ____╱      ╲___________________╱      ╲____
                          │
                       cutoff
   α (Type I):  H0's right tail past the cutoff  → false alarm
   β (Type II): HA's left tail before the cutoff → missed effect
   Power (1−β): HA's area to the RIGHT of cutoff → correct detection
```

Move the cutoff and you trade one error for the other — which is the chapter's
central insight.

```mermaid
flowchart LR
    A["Stricter cutoff<br/>(e.g. p &lt; 0.01)"] --> B["fewer false positives<br/>α ↓"]
    A --> C["more missed effects<br/>β ↑, power ↓"]
    D["Looser cutoff<br/>(e.g. p &lt; 0.10)"] --> E["more detections<br/>power ↑"]
    D --> F["more false positives<br/>α ↑"]
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Stricter cutoff (e.g. p < 0.01) → fewer false positives (α ↓)
                                → more missed effects   (β ↑, power ↓)
Looser cutoff   (e.g. p < 0.10) → more detections       (power ↑)
                                → more false positives   (α ↑)
```

</details>

### The fundamental trade-off

**You cannot minimize both errors at once for a fixed study.** Tighten the
threshold to cut false positives (α↓) and you miss more real effects (β↑). Loosen
it to catch more real effects and you raise false alarms. The only way to improve
*both* simultaneously is to **improve the study itself** — which is what power
analysis is about.

### What power depends on

Three levers raise power:

| Lever | Effect on power |
|---|---|
| **Effect size** ↑ | Bigger true effects are easier to detect |
| **Sample size** $n$ ↑ | More data → sharper distributions → more power |
| **Noise / variance** ↓ | Less scatter → cleaner signal → more power |

Of these, sample size is the one you most directly control — the reason power
analysis is really sample-size planning ([Chapter 30](30-experimental-design.md)).

---

## ⚠️ Common Misconceptions

- **"α = 0.05 is a fundamental constant."** It's a convention. Genomics
  uses $5\times10^{-8}$ for GWAS; particle physics demands "5 sigma." Pick the
  threshold to match the cost of each error.
- **"Non-significant means no effect."** It may mean the study was
  **underpowered** — too small to detect a real effect. Absence of evidence ≠
  evidence of absence ([Chapter 8](08-hypothesis-testing.md)).
- **"I can make both error rates tiny."** Not without more data or less noise. For
  a fixed experiment, α and β trade off.
- **"High accuracy ⇒ good detector."** On imbalanced data, a model can be 99%
  accurate while missing nearly every true case (β huge). Always ask about both
  error types ([Chapter 24](24-classifier-evaluation.md)).

---

## 🧬 Scientific Applications

**Pathogen detection pipelines** make this trade-off concrete:

| Pipeline | Threshold | False positives (α) | Missed pathogens (β) |
|---|---|---|---|
| **Conservative** | Call a virus only on very strong evidence | Few | Many (misses rare viruses) |
| **Sensitive** | Flag weak signals too | Many (contamination calls) | Few |

This is precisely why real pipelines layer **read-depth cutoffs, BLAST
confirmation, and consensus voting** — they're tuning the α/β balance
deliberately. The same logic governs cancer screening (miss a tumor vs. alarm a
healthy patient) and spam filters (lose an email vs. let spam through).

---

## 🔎 The Reviewer's Perspective

A reviewer reads results through the error/power lens:

- **A non-significant result** → "Was the study **underpowered**? What effect size
  could it actually have detected?"
- **A significant result** → "Is this a real effect, or did a large sample make a
  trivial difference significant?"
- **A strong positive claim** → "What is the **Type I error** risk, especially
  with many comparisons?"

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The model achieved 99% accuracy, therefore it is reliable."

> **Evaluation:** "Accuracy alone hides the error structure. What is the **Type I
> error** (false positives) and **Type II error** (false negatives)? Is the
> dataset **imbalanced** — if 99% of cases are negative, 99% accuracy is the
> trivial baseline of always predicting 'negative,' with power near zero for the
> rare class."

The evaluator's instinct: translate any single headline metric back into the 2×2
table of correct vs. incorrect decisions.

---

## ✅ Check Your Understanding

**Q1.** What is a Type I error?

**Q2.** What is a Type II error?

**Q3.** If you make a test stricter ($p < 0.01$ instead of $0.05$), what happens
to the Type I error rate and the Type II error rate?

**Q4.** What does statistical power measure?

**Q5.** A metagenomics pipeline is tuned to reduce false positives. What happens
to its sensitivity, its false negatives, and its power?

---

## 📝 Sample Answers & Assessment

Try each question yourself first, then compare with these model answers and the notes on what earns full marks.

**Q1 — Sample answer.** A Type I error is **rejecting $H_0$ when it is actually true**
— declaring an effect/difference that does not exist (a false positive). Its
probability is $\alpha$, conventionally 0.05.

**Q2 — Sample answer.** A Type II error is **failing to reject $H_0$ when it is
actually false** — missing a real effect (a false negative). Its probability is
$\beta$.

**Q3 — Sample answer.** A stricter threshold **lowers the Type I error rate (α↓)** but
**raises the Type II error rate (β↑)**, because demanding stronger evidence means
more genuine effects fall short of the bar. Power (1 − β) therefore **decreases**.

**Q4 — Sample answer.** Power is the probability of **correctly detecting a real
effect**, $\text{Power} = 1 - \beta = P(\text{reject } H_0 \mid H_0 \text{
false})$. It depends on effect size, sample size, and noise.

**Q5 — Sample answer.** Reducing false positives means raising the evidence bar, so:
**sensitivity decreases**, **false negatives increase (β↑)**, and **power
decreases**. You are buying fewer false alarms at the cost of missing more real
signals — the α/β trade-off in action.

**Takeaway.** This 2×2 table is worth returning to: nearly every later topic
(multiple testing, classifier metrics, power analysis, experimental design) is a
variation on Type I vs. Type II error. If you re-test yourself on one item, make
it Q5 — reasoning through the pipeline trade-off is the fastest way to confirm the
concept stuck.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Type I error (α)** | Reject a true $H_0$ — a false positive. Convention: α = 0.05. |
| **Type II error (β)** | Fail to reject a false $H_0$ — a false negative. |
| **Power (1 − β)** | Probability of detecting a real effect when it exists. |
| **The trade-off** | For a fixed study, lowering α raises β, and vice versa. |
| **Power levers** | Bigger effect, larger $n$, lower noise → more power. |

**Traps to remember:** α = 0.05 is a convention, not a law · non-significant may
mean underpowered · you can't shrink both errors without more/cleaner data ·
single accuracy numbers hide the error structure.

> **Next up:** instead of a yes/no verdict, can we report *how big* an effect is
> and *how sure* we are? [Chapter 10 — Confidence Intervals](10-confidence-intervals.md).

---

[← Chapter 8](08-hypothesis-testing.md) · [Table of Contents](../README.md) · [Next: Chapter 10 — Confidence Intervals →](10-confidence-intervals.md)
