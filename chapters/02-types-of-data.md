# Chapter 2 — Types of Data

> **Part I — Foundations of Statistical Thinking**
> [← Chapter 1](01-what-is-statistics.md) · [Table of Contents](../README.md) · [Next: Chapter 3 — Describing Data →](03-describing-data.md)

---

This chapter looks trivial and is not. A startling fraction of real statistical
mistakes — in published papers, in pipelines, in AI answers — come from running
the wrong analysis for the **type** of data on hand. Before you can pick a
test, compute a mean, or trust a model, you have to know what kind of numbers
you're holding.

---

## 🎯 The Big Picture

Suppose I hand you four measurements from one patient:

| Variable | Value |
|---|---|
| Sex | Male |
| Height | 178 cm |
| Disease stage | Severe |
| Body temperature | 37 °C |

Can you compute a meaningful **average** of all of them? Obviously not — you
can't average "Male." But the deeper point is that even the *numeric-looking*
ones don't all behave the same way. "Severe" has an order but no arithmetic.
37 °C can be subtracted but not sensibly doubled. **Numbers carry different
amounts of information**, and your analysis must respect that.

Statisticians call this the **level of measurement** (the classic typology is
due to psychologist S. S. Stevens, 1946). There are four levels, and they form
a ladder — each rung adds one new mathematical privilege.

---

## 🧠 Core Intuition

Think of the four types as **levels of information**, from least to most:

```mermaid
flowchart TD
    Q1{"Are the values<br/>just labels /<br/>categories?"}
    Q1 -- "Yes" --> Q2{"Do the categories<br/>have a natural<br/>order?"}
    Q1 -- "No, they're numbers" --> Q3{"Is there a<br/>true, meaningful<br/>zero?"}
    Q2 -- "No order" --> NOM["NOMINAL<br/>blood type, species, sex"]
    Q2 -- "Ordered" --> ORD["ORDINAL<br/>disease severity, pain score"]
    Q3 -- "No (zero is arbitrary)" --> INT["INTERVAL<br/>°C, °F, calendar year"]
    Q3 -- "Yes (zero = none)" --> RAT["RATIO<br/>weight, age, read count"]
    style NOM fill:#fde8e8,stroke:#cc5555
    style ORD fill:#fef3e2,stroke:#d99933
    style INT fill:#eef3ff,stroke:#5577cc
    style RAT fill:#eafbea,stroke:#33aa55
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Are the values just labels / categories?
├─ Yes → Do the categories have a natural order?
│        ├─ No order → NOMINAL  (blood type, species, sex)
│        └─ Ordered → ORDINAL  (disease severity, pain score)
└─ No, they're numbers → Is there a true, meaningful zero?
         ├─ No (zero arbitrary) → INTERVAL  (°C, °F, calendar year)
         └─ Yes (zero = none)   → RATIO     (weight, age, read count)
```

</details>

| Type | Ordered? | Equal spacing? | True zero? | What it unlocks |
|---|:---:|:---:|:---:|---|
| **Nominal** | ✗ | ✗ | ✗ | Counting, frequencies, mode |
| **Ordinal** | ✓ | ✗ | ✗ | Median, rank-based tests |
| **Interval** | ✓ | ✓ | ✗ | Add/subtract, mean, SD |
| **Ratio** | ✓ | ✓ | ✓ | Multiply/divide, "twice as much" |

Each rung **keeps** the privileges of the rungs below and adds one more. The two
distinctions people miss are at the top: **equal spacing** (interval vs.
ordinal) and **true zero** (ratio vs. interval).

---

## 👁️ Visual Intuition & the Four Types

**Nominal — categories with no order.** Blood group, species, sex, country.

| Patient | Blood group |
|---|---|
| 1 | A |
| 2 | O |
| 3 | AB |

Is `AB > A`? No. There is no ranking. The only honest operation is to **count**:

| Blood group | A | B | AB | O |
|---|:---:|:---:|:---:|:---:|
| Count | 40 | 30 | 10 | 20 |

**Ordinal — categories *with* an order, but unknown spacing.** Disease severity
(Mild < Moderate < Severe), pain scores, education level, Likert survey items
("strongly disagree" → "strongly agree"), restaurant star ratings.

`Severe > Moderate > Mild` is meaningful. But is Severe *exactly twice* Moderate?
Unknown — the gaps between rungs need not be equal.

**Interval — real numbers, meaningful differences, but an *arbitrary* zero.**
Temperature in Celsius is the textbook case:

| Temp | 10 °C | 20 °C | 30 °C |
|---|:---:|:---:|:---:|

`20 − 10 = 10 °C` is meaningful. But "20 °C is twice as hot as 10 °C" is **not**,
because 0 °C does not mean *no temperature* — it's just the freezing point of
water, an arbitrary anchor. (Calendar years behave the same way: the year 2000
is not "twice" the year 1000.)

**Ratio — real numbers with a *true* zero.** Weight, height, age, sequencing
read count, viral abundance.

| Person | A | B |
|---|:---:|:---:|
| Weight | 50 kg | 100 kg |

Here 0 kg means *no mass*, so "100 kg is twice 50 kg" is a legitimate statement.
Likewise **200 reads is genuinely twice 100 reads** — read counts have a true
zero, so ratios are meaningful. This is the crisp line between interval and
ratio.

---

## 🔬 Worked Examples

Classify each, then check:

| Variable | Type | Why |
|---|---|---|
| Species name | **Nominal** | Pure labels, no order |
| Disease severity (Mild/Mod/Severe) | **Ordinal** | Ordered, spacing unknown |
| Body temperature (°C) | **Interval** | Differences valid, zero arbitrary |
| Sequencing read count | **Ratio** | True zero, ratios valid |
| Age | **Ratio** | 0 years is meaningful |
| Blood type | **Nominal** | Labels, no order |

**The trap that catches everyone.** Suppose you code severity numerically:

```
Mild = 1   Moderate = 2   Severe = 3
```

It is tempting to declare, "Great, it's numeric now — I'll take the average." But
**the numbers are still labels.** The step Mild→Moderate need not equal
Moderate→Severe. Encoding an ordinal variable as integers does **not** grant it
interval properties. This single confusion underlies a large share of
questionable analyses in clinical and survey research.

---

## ⚠️ Common Misconceptions

- **"It's a number, so I can average it."** Only if it's interval or ratio.
  Averaging ordinal codes (Likert means, "mean cancer stage") quietly assumes
  equal spacing you haven't earned.
- **"Zero is zero."** Not for interval data. 0 °C and the year 0 are arbitrary
  anchors, not absence. Without a true zero, *ratios* ("twice as hot") are
  meaningless even though *differences* are fine.
- **"Counts are just like any number."** Counts (reads, cells, individuals) are
  ratio-scale **and** discrete and often skewed — which is why they get their
  own models later (Poisson/negative binomial, [Chapter 20](20-count-data.md)).

---

## 🧬 Scientific Applications

- **Genomics/metagenomics:** read counts and abundances are ratio data → fold
  changes ("2× expression") are meaningful. Taxonomic labels are nominal →
  count them, don't average them.
- **Clinical research:** tumor stage and ECOG performance status are ordinal →
  report medians and use rank-based tests, not means.
- **Psychology/ecology/surveys:** Likert scales and ordinal abundance classes
  recur everywhere; the "is the mean of a Likert item legitimate?" debate is a
  direct consequence of this chapter.

---

## 🔎 The Reviewer's Perspective

A manuscript reports:

> "We averaged cancer-stage values to obtain a mean stage of 2.7."

The reviewer's reflex:

> "Cancer stage is an **ordinal** category. Are the authors treating it as a
> continuous interval measurement? A mean stage of 2.7 implicitly assumes the
> clinical gap between Stage I and II equals the gap between Stage III and IV,
> which is not established. A median stage, or an ordinal model, would be more
> defensible."

That is exactly the level-of-measurement check in action.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Disease-severity values of 1, 2, and 3 were averaged to
> obtain a mean severity of 1.8."

Do we reject it outright? Not necessarily — but a good evaluator **flags the
hidden assumption**:

> "The response treats ordinal severity codes as interval data. Averaging is
> only justified if the categories are equally spaced, which is asserted but not
> shown. The answer should either justify that assumption or use an
> order-appropriate summary (median/mode)."

The skill being scored is *noticing the unstated assumption*, not memorizing a
rule.

---

## ✅ Check Your Understanding

**Q1.** Classify each: (a) species name, (b) number of sequencing reads,
(c) disease severity (Mild, Moderate, Severe), (d) temperature in Celsius.

**Q2.** A researcher says: *"Patient B is twice as sick as Patient A because
their severity scores were 2 and 4."* What is the statistical problem?

**Q3.** Which of these have a **true zero**? (a) Age, (b) Weight, (c) Temperature
in Celsius, (d) Read count.

**Q4.** Why is it dangerous to automatically treat ordinal data as continuous
numerical data?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"a. nominal, b. ratio, c. ordinal, d. interval."*

**Assessment.** Perfect across the board.

---

> **Q2 — Sample answer:** *"Ordinal variables cannot be compared this way."*

**Assessment.** Correct, and worth sharpening. The deep issue isn't
*comparison* (we *can* say score 4 > score 2); it's the word **"twice."** A
ratio statement requires ratio-scale data. For ordinal scores we know `4 > 2`
but **not** `4 = 2 × 2`, because the spacing isn't guaranteed equal.

> **Reviewer phrasing:** "The conclusion assumes ordinal severity scores have
> ratio-scale properties. Score 4 indicates greater severity than score 2, but
> does not justify 'twice as sick.'"

---

> **Q3 — Sample answer:** *"a, c, d have a true zero."*

**Assessment.** Two slips. **Temperature in Celsius does *not* have a
true zero** (0 °C is arbitrary), so (c) is wrong. And **weight (b) *does* have a
true zero** and was left out. The correct set is **Age, Weight, Read count**.
This true-zero / arbitrary-zero distinction is subtle and shows up constantly —
worth memorizing.

---

> **Q4 — Sample answer:** *"Ordinal variables are labels and the spacing
> among them is unknown. So doing continuous numerical calculation on the labels
> (even after converting to numbers) is not correct."*

**Assessment.** Exactly the key idea.

> **Reviewer phrasing:** "Ordinal categories provide ranking information but do
> not guarantee equal spacing between levels. Treating them as continuous
> measurements can produce misleading numerical interpretations."

**Takeaway.** The one gap to close is **true zero vs. arbitrary zero** —
the boundary between interval and ratio. Memory hook: *ask "does zero mean
none?"* If yes → ratio (doubling is allowed). If no → interval (only differences
are allowed).

---

## 🧾 Chapter Summary

| Type | Ordered? | Equal spacing? | True zero? | Typical biology example |
|---|:---:|:---:|:---:|---|
| Nominal | ✗ | ✗ | ✗ | Species, blood type |
| Ordinal | ✓ | ✗ | ✗ | Disease severity, tumor stage |
| Interval | ✓ | ✓ | ✗ | Temperature (°C) |
| Ratio | ✓ | ✓ | ✓ | Read count, weight, age |

**Traps to remember:** encoding an ordinal variable as 1/2/3 does not make it
interval · "twice as much" requires a *true zero* · always ask "what kind of
data is this?" *before* choosing a summary or a test — the data type narrows
your options for you.

> **Next up:** now that we can tell data types apart, we learn to summarize a
> dataset with a handful of numbers — [Chapter 3 — Describing
> Data](03-describing-data.md).

---

[← Chapter 1](01-what-is-statistics.md) · [Table of Contents](../README.md) · [Next: Chapter 3 — Describing Data →](03-describing-data.md)
