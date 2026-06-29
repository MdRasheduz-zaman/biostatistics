# Chapter 12 — *t*-tests and Nonparametric Alternatives

> **Part IV — Comparing Groups & Relationships**
> [← Chapter 11](11-effect-size.md) · [Table of Contents](../README.md) · [Next: Chapter 13 — ANOVA →](13-anova.md)

---

This is where many researchers start **memorizing test names** instead of
understanding logic. We will do the opposite. The right question is never *"which
test should I use?"* It is:

> **"What question am I asking about my data, and what *type* of data do I have?"**

Answer that, and the test chooses itself.

---

## 🎯 The Big Picture

Most classical tests answer one of four questions, and the **type of variable**
decides which family applies:

| Question | Outcome type | Typical test |
|---|---|---|
| Are **two** groups different? | continuous | *t*-test, Mann–Whitney |
| Are **several** groups different? | continuous | ANOVA, Kruskal–Wallis |
| Are two **categorical** variables associated? | categorical | Chi-square, Fisher's exact |
| Is there a **relationship** between variables? | continuous | correlation, regression |

This chapter handles the first row. The unifying lesson — *data type → scientific
question → test* — carries through the rest of Part IV.

---

## 🧠 Core Intuition

### What a *t*-test actually does

You sequence mosquitoes from two regions and measure viral richness:

| Region A | Region B |
|:---:|:---:|
| 12 | 18 |
| 10 | 16 |
| 11 | 20 |
| 13 | 19 |

Is the difference real or just noise? The *t*-test computes, conceptually:

$$t \sim \frac{\text{observed difference in means}}{\text{expected random variation (noise)}}$$

A reviewer reads every *t*-test as exactly this ratio: **is the signal large
*relative to* the noise?**

| | Group A | Group B | Difference | Noise | Verdict |
|---|:---:|:---:|:---:|:---:|---|
| Easy | 10,10,10,10 | 20,20,20,20 | 10 | 0 | obvious difference |
| Hard | 1,20,8,15 | 30,5,25,10 | similar means | huge | can't tell |

Same gap in means can be convincing or meaningless depending entirely on the
spread — which is why you never compare means without comparing variability
([Chapter 3](03-describing-data.md)).

### The assumptions that actually matter

The classical *t*-test assumes:

1. **Independent observations** — *the assumption reviewers care about most.*
2. **Approximately normal data** — matters mainly for small samples.
3. **A continuous outcome** — read length, abundance, weight ✔; species, sex,
   infection status ✗.

> **The independence trap (critical).** Sequence 100,000 reads from mosquito A and
> 100,000 from mosquito B. A naïve analyst writes "n = 200,000." A reviewer
> writes "n = 2 mosquitoes." The reads are **pseudoreplicates**, not independent
> samples — a far worse problem than mild non-normality, and the subject of
> [Chapter 32](32-pseudoreplication.md).

### When to reach for Mann–Whitney

The **Mann–Whitney U test** compares **ranks** instead of means, asking: *"are
values in one group generally larger than in the other?"* It shines when data
are **skewed**, **small**, or **outlier-ridden** — all common in biology.

| Group | Values |
|---|---|
| A | 1, 2, 3, 4, **100** |
| B | 5, 6, 7, 8, 9 |

The outlier inflates A's *mean* above B's, so a *t*-test is misled — but A's
*ranks* are mostly low, and Mann–Whitney handles it gracefully.

> **The subtlety most courses skip:** "non-normal → Mann–Whitney" is *incomplete*.
> The deeper question is *what quantity do you want to compare?* A *t*-test
> compares **means**; Mann–Whitney compares **distributions/ranks**. They answer
> slightly different questions — choose by intent, not just by a normality check.

---

## 👁️ Visual Intuition — the decision tree

```mermaid
flowchart TD
    O["Outcome variable?"] --> C{"Continuous or<br/>categorical?"}
    C -->|Continuous| G{"How many<br/>groups?"}
    C -->|Categorical| Cat["Chi-square /<br/>Fisher's exact<br/>(Ch. 14)"]
    G -->|"Two"| Two{"Compare means<br/>or ranks?"}
    G -->|"More than two"| Multi["ANOVA /<br/>Kruskal–Wallis<br/>(Ch. 13)"]
    Two -->|Means| T["t-test"]
    Two -->|"Ranks (skew/outliers)"| MW["Mann–Whitney U"]
    style T fill:#eafbea,stroke:#33aa55
    style MW fill:#eef3ff,stroke:#5577cc
    style Cat fill:#fde8e8,stroke:#cc5555
    style Multi fill:#fef3e2,stroke:#d99933
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Outcome variable? → Continuous or categorical?
├─ Categorical → Chi-square / Fisher's exact   (Ch. 14)
└─ Continuous  → How many groups?
        ├─ More than two → ANOVA / Kruskal–Wallis  (Ch. 13)
        └─ Two → Compare means or ranks?
               ├─ Means                  → t-test
               └─ Ranks (skew/outliers)  → Mann–Whitney U
```

</details>

---

## ⚠️ Common Misconceptions

- **"More reads = bigger n."** Reads from the same organism are not independent.
  The experimental unit (the mosquito, the patient, the plate) is what counts.
- **"Non-normal ⇒ automatically Mann–Whitney."** Only if rank-comparison answers
  your question; sometimes a transformed *t*-test or a GLM is better
  ([Chapter 18](18-glms.md)).
- **"A *t*-test works on Yes/No data."** No — there is no meaningful mean of a
  category. Use a contingency-table test.
- **"Just run a *t*-test and report it."** A reviewer asks *why* that test, and
  whether its assumptions (especially independence) hold.

---

## 🧬 Scientific Applications

- **Sequencing QC:** comparing read length between two library-prep protocols —
  continuous, two groups → *t*-test or Mann–Whitney, **after** confirming the
  experimental unit isn't a single sample sequenced deeply.
- **Ecology / skewed data:** abundances and counts are notoriously right-skewed,
  making rank-based tests a frequent default.
- **Clinical biomarkers:** comparing a biomarker between treated and control
  patients — the textbook two-group continuous comparison.

---

## 🔎 The Reviewer's Perspective

Before accepting any two-group test, a reviewer runs a checklist:

1. What is the **response variable** — continuous or categorical?
2. **Two** groups or more?
3. Are the observations **independent** (or pseudoreplicated)?
4. Were **assumptions** checked, and is the **scientific question** about means or
   distributions?

Notice that *normality* is item 4, not item 1 — independence and design dominate.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "We compared infection status (Yes/No) between groups using a
> two-sample *t*-test."

> **Evaluation:** "Invalid: the outcome is **binary categorical**, so there is no
> mean to compare. The appropriate analysis is a contingency-table test
> (chi-square for large samples, Fisher's exact for small) or logistic
> regression. The response applies a mean-comparison test to data with no
> meaningful mean."

The evaluator checks **variable type against test assumptions** before anything
else.

---

## ✅ Check Your Understanding

**Study 1.** Outcome: read length (bp). Groups: Protocol A vs. Protocol B. Which
*family* of tests is appropriate?

**Study 2.** Outcome: virus detected? (Yes/No). Groups: Treatment vs. Control.
Would a *t*-test be appropriate? Why?

**Study 3.** Outcome: viral abundance. Groups: Forest, Urban, Agricultural,
Wetland (four groups). Is a *t*-test the natural first choice? Why or why not?

**Study 4.** A paper runs a *t*-test on the variable *Species*: Aedes, Culex,
Anopheles. What is the fundamental statistical mistake?

---

## 📝 Sample Answers & Assessment

> **S1 — Sample answer:** *"t-test or Mann–Whitney, since we're comparing a quantitative
> variable (read length) between two groups (protocols). But we must test the
> assumptions before choosing."*

**Assessment.** Continuous outcome ✔, two groups ✔, assumptions matter ✔.
One refinement: don't over-fixate on normality. The reviewer's bigger worry is
**independence / pseudoreplication** — "100,000 reads from mosquito A" is still
$n = 1$ mosquito.

> **S2 — Sample answer:** *"No, the variable is categorical. We need chi-square or
> Fisher's exact."*

**Assessment.** Exactly — Yes/No has no mean, so a *t*-test has nothing to
compare.

> **S3 — Sample answer:** *"No, more than two groups. Move to ANOVA or Kruskal–Wallis
> after checking assumptions."*

**Assessment.** Right, and for the right reason: running all six pairwise
*t*-tests (A–B, A–C, …) inflates false positives — exactly what ANOVA exists to
prevent ([Chapter 13](13-anova.md)).

> **S4 — Sample answer:** *"There were 3 (>2) groups. But you didn't mention the
> variable. Assuming a continuous variable, a t-test is wrong; ANOVA or KW
> should be the choice."*

**Assessment.** Good reasoning, but it misses the intended trap (and, to be
fair, the question *is* slightly terse). The key point:
**Species itself is the variable, and species is categorical.** The error isn't
just "3 groups"; it's *applying a mean-comparison test to a variable with no
mean at all.* A reviewer's lethal one-liner: *"What exactly are you taking the
mean **of**?"*

**Takeaway.** The *data type → question → test* workflow is the reviewer-grade
habit to internalize. The next refinement: when a test is wrong, diagnose the
**reason** (variable-type/assumption mismatch), not just the **symptom** ("wrong
test"). That precision is what regression — next up — will
demand.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Test selection** | Driven by variable type + number of groups + the question, not habit. |
| **t-test** | Compares two means; signal-to-noise ratio of difference vs. variability. |
| **Key assumptions** | Independence (most important), approximate normality, continuous outcome. |
| **Mann–Whitney U** | Rank-based two-group test; robust to skew and outliers. |
| **Means vs. ranks** | *t* compares means; Mann–Whitney compares distributions — choose by intent. |
| **Pseudoreplication** | Many reads from one unit ≠ many independent samples. |

**Traps to remember:** independence beats normality in importance · "non-normal →
Mann–Whitney" is incomplete · never run a mean-test on categorical data · diagnose
the *reason* a test is wrong.

> **Next up:** with more than two groups, pairwise *t*-tests multiply false
> positives. The fix is one global test — [Chapter 13 — ANOVA](13-anova.md).

---

[← Chapter 11](11-effect-size.md) · [Table of Contents](../README.md) · [Next: Chapter 13 — ANOVA →](13-anova.md)
