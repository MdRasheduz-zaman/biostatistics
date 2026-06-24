# Chapter 14 — Chi-Square & Fisher's Exact Test

> **Part IV — Comparing Groups & Relationships**
> [← Chapter 13](13-anova.md) · [Table of Contents](../README.md) · [Next: Chapter 15 — Correlation, Causation, Confounding →](15-correlation-causation.md)

---

When the outcome is a **category** rather than a number, means are meaningless and
we work with **counts** in a contingency table. The chi-square test — and its
small-sample cousin, Fisher's exact test — answer one question: *are two
categorical variables associated?* These are the most common categorical tests in
biology, epidemiology, and genomics, and among the most misused.

---

## 🎯 The Big Picture

Chi-square asks:

> **"Are two categorical variables associated?"**

Not means, not medians, not abundances — **associations between categories.** For
example: *is virus presence associated with mosquito species?*

| Species | Virus + | Virus − |
|---|:---:|:---:|
| Aedes | 40 | 60 |
| Culex | 20 | 80 |

Aedes is 40% positive, Culex 20% positive. The test asks whether that gap is
larger than chance would produce **if species and infection were unrelated.**

---

## 🧠 Core Intuition — observed vs. expected

The engine of chi-square is a comparison of **observed** counts against the counts
you'd **expect under independence** (no association):

**Observed:**

| Species | Virus + | Virus − |
|---|:---:|:---:|
| Aedes | 40 | 60 |
| Culex | 20 | 80 |

**Expected if species didn't matter** (both rows share the overall 30% positive
rate):

| Species | Virus + | Virus − |
|---|:---:|:---:|
| Aedes | 30 | 70 |
| Culex | 30 | 70 |

The bigger the gap between observed and expected, the larger the statistic:

$$\chi^2 = \sum \frac{(\text{Observed} - \text{Expected})^2}{\text{Expected}}$$

You don't need to memorize the formula — just the idea: **large discrepancies
between what you saw and what independence predicts → large $\chi^2$ → evidence of
association.**

---

## 🧠 Core Intuition — when counts get small: Fisher's exact

Chi-square relies on an approximation that **breaks down when counts are small**
(a common rule of thumb: any expected cell count < 5). Consider:

| Treatment | Infected | Not infected |
|---|:---:|:---:|
| Drug | 1 | 7 |
| Control | 5 | 3 |

With totals this tiny, the chi-square approximation is unreliable. **Fisher's
exact test** answers the *same* association question but computes the probability
**exactly** (by enumerating possible tables), so it's valid for small samples.

| Situation | Use |
|---|---|
| Large counts (expected cells ≥ 5) | **Chi-square** |
| Small counts / sparse table | **Fisher's exact** |

> **Reviewer reflex:** see a small $n$ (say, $n = 12$) analyzed with chi-square?
> Immediately ask, *"Why not Fisher's exact?"*

---

## 👁️ Visual Intuition — the test-selection table

This single table prevents a huge fraction of beginner mistakes (it ties together
Chapters 12–14):

| Outcome type | Groups | Common test |
|---|---|---|
| Continuous | 2 | *t*-test |
| Continuous (nonparametric) | 2 | Mann–Whitney |
| Continuous | > 2 | ANOVA |
| Continuous (nonparametric) | > 2 | Kruskal–Wallis |
| **Categorical** | large sample | **Chi-square** |
| **Categorical** | small sample | **Fisher's exact** |

The decisive split is the **top of the table (continuous → mean/rank tests)** vs.
the **bottom (categorical → count tests)**.

---

## ⚠️ Common Misconceptions

- **"Use a *t*-test / ANOVA on Yes/No outcomes."** There is no mean of a category.
  This should trigger "why not a contingency-table approach?" — the symptom of a
  **variable-type mismatch**, not just a "wrong test."
- **"Chi-square always works."** It fails on sparse tables; use Fisher's exact.
- **"Significant chi-square ⇒ causation."** It shows *association* between
  categories, nothing about cause ([Chapter 15](15-correlation-causation.md)).
- **"Chi-square measures the size of the effect."** It measures evidence of
  association; effect size needs a separate measure (e.g., odds ratio, Cramér's V).

---

## 🧬 Scientific Applications

- **Metagenomics / virology:** is virus detection (Yes/No) dependent on host
  species (Aedes/Culex/Anopheles)? Categorical predictor, categorical outcome →
  chi-square, or Fisher's exact if some species have few samples.
- **Epidemiology:** association between exposure and disease in a 2×2 table —
  chi-square is the classic public-health workhorse.
- **Genetics:** testing Hardy–Weinberg equilibrium and case/control genotype
  associations are chi-square (or exact) tests at heart.

---

## 🔎 The Reviewer's Perspective

A reviewer's categorical-data checklist mirrors the whole of Part IV:

1. **Outcome variable type?** (categorical → count test)
2. **Predictor variable type?**
3. **Sample size?** (large → chi-square; small → Fisher's exact)
4. **Scientific question?** (association, not causation)

Most statistical mistakes come from asking *"which test do I know?"* instead of
*"what type of variable am I analyzing?"*

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "We used ANOVA to test whether virus presence (Yes/No) differed
> between treatment and control."

> **Evaluation:** "Incorrect test for the data type. ANOVA assumes a numeric
> outcome with a meaningful mean and variance; a binary Yes/No outcome has
> neither. The right analysis is a contingency-table test — chi-square for large
> samples, Fisher's exact for small — or logistic regression. The flaw is a
> **variable-type mismatch**, not merely a suboptimal choice."

Note the upgrade in critique: name the **reason** (categorical outcome incompatible
with ANOVA's assumptions), not just the **symptom** (wrong test).

---

## ✅ Check Your Understanding

**Q1.** Drug vs. placebo, outcome infection status (Yes/No), sample size 500.
Which test?
**Q2.** Same setup, sample size 8. Which test now?
**Q3.** What is the fundamental difference between ANOVA and chi-square in terms
of data type?
**Q4.** A paper uses ANOVA to analyze "Virus Present? (Yes/No)." What is wrong with
that choice?

---

## 📝 Sample Answers & Assessment

> **Q1 — Learner:** *"Chi-square."* — **10/10.** Large sample ($n = 500$) → expected
counts are comfortably large enough.

> **Q2 — Learner:** *"Fisher's exact test."* — **10/10.** Small sample ($n = 8$) →
chi-square's approximation breaks; Fisher's exact is valid.

> **Q3 — Learner:** *"ANOVA on a continuous variable, chi-square on categorical."*

**Assessment — 8.5/10.** Correct but compressible into something sharper: **ANOVA
compares the means of a continuous outcome across groups; chi-square tests
association between categorical variables via counts.** One works on *numeric
measurements*, the other on *frequency tables*.

> **Q4 — Learner:** *"Should have used chi-square or Fisher's exact depending on
> sample number. Wrong test."*

**Assessment — 9/10.** Right conclusion, but go one level deeper than "wrong
test." The real flaw: **treating a binary categorical outcome as if it were a
continuous variable with a meaningful mean and variance.** ANOVA presumes a
numeric scale, a meaningful mean, and a variance structure — *Virus = Yes/No* has
none of these. The precise critique is **"the variable type is incompatible with
ANOVA's assumptions,"** which *explains* why chi-square/Fisher is the fix.

**Examiner's note.** Test selection is now nearly automatic — a real strength. The
recurring coaching point across Part IV: state the **reason structure**
(*variable-type / assumption mismatch*) rather than the **symptom** (*"wrong
test"*). That habit is exactly what separates a competent analyst from a
convincing reviewer.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Chi-square** | Tests association between categorical variables via counts. |
| **Observed vs. expected** | Larger discrepancies from "independence" → larger $\chi^2$. |
| **Fisher's exact** | Same question, valid for **small/sparse** tables. |
| **Selection rule** | Large counts → chi-square; small counts → Fisher's exact. |
| **Association ≠ causation** | A significant table shows linkage, not cause. |

**Traps to remember:** never run a mean-test on categorical data · chi-square
fails on sparse tables · diagnose the *variable-type mismatch*, not just "wrong
test" · association is not causation — the subject of the next chapter.

> **Next up:** the single most quoted warning in statistics, and the source of a
> huge fraction of scientific errors — [Chapter 15 — Correlation, Causation, and
> Confounding](15-correlation-causation.md).

---

[← Chapter 13](13-anova.md) · [Table of Contents](../README.md) · [Next: Chapter 15 — Correlation, Causation, Confounding →](15-correlation-causation.md)
