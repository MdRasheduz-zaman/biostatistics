# Chapter 15 — Correlation, Causation, and Confounding

> **Part IV — Comparing Groups & Relationships**
> [← Chapter 14](14-chi-square.md) · [Table of Contents](../README.md) · [Next: Chapter 16 — Linear Regression →](16-linear-regression.md)

---

This chapter is responsible for a huge fraction of scientific mistakes — in
papers, in headlines, and in AI-generated answers. The warning *"correlation does
not imply causation"* is the most-quoted sentence in statistics, and also the
most-ignored. Here we make it precise, give it teeth, and turn it into a reviewer
reflex. It is also the gateway to all of causal inference (Part IX).

---

## 🎯 The Big Picture

**Correlation** means two variables tend to change together:

| As A increases… | B does… | Example |
|---|---|---|
| **Positive** | increases | coverage ↑ → genome completeness ↑ |
| **Negative** | decreases | drug dose ↑ → viral load ↓ |

The trap: *moving together* is not *one causing the other.* Two variables can be
tightly correlated while neither causes the other at all.

---

## 🧠 Core Intuition — three ways a correlation can arise

When you see "X is associated with Y," there are **three** explanations, and only
one is "X causes Y":

```mermaid
flowchart TD
    subgraph one["1 - X causes Y"]
        X1["X"] --> Y1["Y"]
    end
    subgraph two["2 - Y causes X (reverse)"]
        Y2["Y"] --> X2["X"]
    end
    subgraph three["3 - A confounder Z causes both"]
        Z["Z (confounder)"] --> X3["X"]
        Z --> Y3["Y"]
    end
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
A correlation between X and Y has three explanations:
1. X causes Y              :  X → Y
2. Y causes X (reverse)    :  Y → X
3. A confounder Z does both:  X ← Z → Y
```

</details>

A **confounder** is a third variable that drives *both* X and Y, manufacturing a
correlation between them even when they have no direct link.

### The classic confounder

> Ice-cream sales ↑ correlate with drowning deaths ↑. Does ice cream cause
> drowning?

No — **temperature** is the confounder. Hot weather independently raises ice-cream
sales *and* swimming (hence drownings):

```mermaid
flowchart TD
    T["Temperature ↑"] --> I["Ice-cream sales ↑"]
    T --> D["Drownings ↑"]
    I -. "spurious correlation" .- D
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Temperature ↑ → Ice-cream sales ↑
Temperature ↑ → Drownings ↑
Ice-cream sales ┈ spurious correlation ┈ Drownings  (no direct link)
```

</details>

### A biology version

> Mosquitoes carrying Virus X are larger. Does Virus X cause larger body size?

Not necessarily. **Age** is a plausible confounder: older mosquitoes are both
larger *and* have had more time to acquire infection. Age drives both, faking a
virus–size link.

---

## 👁️ Visual Intuition — the correlation coefficient *r*

Pearson's $r$ summarizes the strength and direction of a **linear** relationship:

$$-1 \le r \le 1$$

| $r$ | Meaning |
|:---:|---|
| $+1$ | Perfect positive linear relationship |
| $0$ | **No *linear* relationship** (not necessarily *no* relationship!) |
| $-1$ | Perfect negative linear relationship |

> **The subtlety that trips up everyone:** $r = 0$ means **no *linear*
> correlation**, not "no relationship." For $y = x^2$ over a symmetric range, the
> relationship is perfectly deterministic, yet Pearson's $r \approx 0$ because it's
> curved, not straight. **Always plot the data** ([Chapter 4](04-data-visualization.md))
> before trusting a single $r$.

And a correlation of $-1$ is still *just* a correlation: a perfect line does **not**
prove causation.

---

## ⚠️ Common Misconceptions

- **"Strong correlation ⇒ causation."** The headline error. A high $r$ (or a tiny
  *p*) says nothing about *why* the variables move together.
- **"r = 0 ⇒ no relationship."** Only no *linear* one; nonlinear links hide from
  Pearson's $r$.
- **"A predictive feature is a causal feature."** A model that finds GC content
  predicts pathogen class hasn't shown GC content *causes* pathogenicity — it may
  ride along with the real driver ([Chapter 34](34-causation-vs-prediction.md)).
- **"Adjusting for one confounder settles it."** There may be others (and
  sometimes adjusting for the *wrong* variable makes things worse — collider bias,
  [Chapter 38](38-failure-modes.md)).

> **For fun, and as a warning:** Tyler Vigen's *Spurious Correlations* collects
> real, absurdly tight correlations (cheese consumption vs. deaths by bedsheet
> entanglement). They're a vivid reminder that correlation is cheap and causation
> is expensive.

---

## 🧬 Scientific Applications

- **Omics confounders:** "Gene A expression is associated with disease severity"
  invites a list of usual suspects — age, sex, treatment, **batch effects**
  ([Chapter 29](29-batch-effects.md)), sequencing depth, library prep. Any of
  these can manufacture the association.
- **Sequencing-depth artifact:** "deeper-sequenced samples have more viral
  species." Often this is pure detection probability — more reads → more chances
  to observe rare species — *not* greater true biodiversity. Depth is the
  confounder if you conclude "these environments are more diverse."
- **Machine learning:** feature importance ranks *predictive* value, not *causal*
  value; a feature can be important purely because it correlates with the cause.

---

## 🔎 The Reviewer's Perspective

Whenever a reviewer reads *"X is associated with Y,"* they run three questions:

1. Could **Y cause X** (reverse causation)?
2. Could **X cause Y**?
3. Could a **third variable cause both** (confounding)?

If any of these is plausible and unaddressed, **causation is not established** —
no matter how small the *p*-value. This is the reflex behind every demand for
"adjusted analyses" and "controls."

---

## 🤖 The AI-Evaluation Perspective

AI systems leap from association to causation constantly:

> **AI response:** "Gene A expression correlates with disease severity, therefore
> Gene A causes severe disease."

> **Evaluation (low score):** "The conclusion infers causation from correlation. A
> correlation is consistent with Gene A → severity, severity → Gene A, or a shared
> confounder (e.g., age, treatment, batch). Establishing causation requires
> intervention or a causal-inference design, none of which is reported."

The evaluator's signature move: detect the *correlation → causation* leap and name
the missing evidence.

---

## ✅ Check Your Understanding

**Q1.** A study finds people who carry lighters have higher lung-cancer rates.
Does carrying a lighter likely *cause* lung cancer? If not, what is the likely
confounder?

**Q2.** A metagenomics study finds samples with higher sequencing depth contain
more viral species. Does this mean depth increases biodiversity? Why or why not?

**Q3.** What does a correlation of $r = 0$ mean?

**Q4.** What does a correlation of $r = -1$ mean?

**Q5.** *(Reviewer)* A paper concludes: *"Because Gene A expression correlates
with disease severity, Gene A causes severe disease."* What is the main flaw?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"Confounder might be smoking."*

**Assessment.** Exactly. The causal structure is **smoking → lighters** and
**smoking → lung cancer**; the lighter is merely a marker of the real cause.

> **Q2 — Sample answer:** *"Not really. Correlation ≠ causation. The library/sample
> preparation step might explain it."*

**Assessment.** Good reviewer instinct. The most common mechanism is even
simpler: **more reads → higher detection probability → more *observed* species.**
Depth becomes a confounder the moment someone concludes "these environments are
biologically more diverse."

> **Q3 — Sample answer:** *"No correlation."*

**Assessment.** Add one crucial word: **no *linear* correlation.** A strong
nonlinear relationship (e.g., $y = x^2$) can have $r \approx 0$. So $r = 0$ does
**not** guarantee "no relationship."

> **Q4 — Sample answer:** *"Again, correlation ≠ causation; other factors can influence
> both."*

**A common slip.** It's easy to answer a *different* question here. Q4 asks
for the **interpretation of the coefficient**: $r = -1$ means a **perfect negative
linear relationship** — as X rises, Y falls exactly along a line. (The instinct
that even $r = -1$ doesn't prove causation is correct and valuable — it just
isn't what this question asks.)

**Q5 — Sample answer.** The flaw is precisely **inferring causation from
correlation** — the paper never rules out reverse causation or confounding. This
is the single error reviewers hunt for most.

**Takeaway.** The confounder reasoning in Q1–Q2 is the model standard. Two
precision points: (1) $r = 0$ rules out only *linear* association; (2) **answer the
question that was asked** — Q4 wants the *meaning of the coefficient*, not another
(correct) causation caveat. Reading the exact question is itself an examined skill.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Correlation** | Two variables change together (positive or negative). |
| **Causation** | One variable actually drives the other — a much stronger claim. |
| **Confounder** | A third variable causing both X and Y, faking a correlation. |
| **r** | Strength/direction of a *linear* relationship, $-1 \le r \le 1$. |
| **r = 0** | No *linear* relationship — nonlinear links may still exist. |
| **Reviewer's 3 questions** | Reverse cause? Direct cause? Common cause? |

**Traps to remember:** strong correlation ≠ causation · $r = 0$ ≠ "no
relationship" · predictive ≠ causal · always list candidate confounders (age, sex,
batch, depth) · plot before trusting an $r$.

> **End of Part IV.** You can now choose tests and read relationships critically.
> Next we build the model that underlies most of modern biology, genomics, and ML
> — [Chapter 16 — Linear Regression](16-linear-regression.md).

---

[← Chapter 14](14-chi-square.md) · [Table of Contents](../README.md) · [Next: Chapter 16 — Linear Regression →](16-linear-regression.md)
