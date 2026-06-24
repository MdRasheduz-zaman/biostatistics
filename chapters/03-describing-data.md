# Chapter 3 — Describing Data

> **Part I — Foundations of Statistical Thinking**
> [← Chapter 2](02-types-of-data.md) · [Table of Contents](../README.md) · [Next: Chapter 4 — Data Visualization →](04-data-visualization.md)

---

Now statistics becomes quantitative. This chapter answers a deceptively simple
question: **given a dataset, how do I summarize it honestly in a few numbers?**
Two families of summaries do almost all the work — measures of **center** (where
is the data?) and measures of **spread** (how much does it vary?). A summary
that reports center without spread is half a story, and reviewers notice.

---

## 🎯 The Big Picture

You measure the body lengths of five mosquitoes (mm):

```
4   5   5   6   20
```

Listing the raw numbers doesn't scale — a sequencing run gives you *millions* of
read lengths. You need **compact descriptions** that capture the essence:

1. **Center** — Mean, Median, Mode
2. **Spread** — Variance, Standard Deviation (and friends)

The art is choosing summaries that don't get fooled by the shape of your data —
and that mosquito of length 20 is already a warning sign.

---

## 🧠 Core Intuition — Measures of Center

### Mean (average)

Add everything, divide by how many:

$$\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$$

For $2, 4, 6, 8$: $\bar{x} = \frac{2+4+6+8}{4} = \frac{20}{4} = 5$.

The mean is the **balancing point** — the fulcrum where the data would balance
on a seesaw:

```
   2     4     6     8
   |-----|-----|-----|
            ▲
         mean = 5
```

Because it's a balance point, **every value pulls on it** — including extreme
ones, which is its strength and its weakness.

### Median

Sort the data; take the middle value (average the two middle values if $n$ is
even).

- $1\ 3\ 5\ 7\ 9$ → median $= 5$
- $1\ 3\ 5\ 7$ → median $= (3+5)/2 = 4$

The median cares only about **rank**, so a wild value can't drag it far.

### Mode

The most frequent value. In $1\ 2\ 2\ 2\ 3\ 4$, the mode is $2$. The mode is the
only center that works for **nominal** data ([Chapter 2](02-types-of-data.md)).

### Mean vs. Median — the outlier test

Consider $4\ 5\ 5\ 6\ 20$:

$$\bar{x} = \frac{4+5+5+6+20}{5} = \frac{40}{5} = 8, \qquad \text{median} = 5$$

Mean $8$, median $5$ — a big gap, caused entirely by the **outlier** 20. An
outlier is an unusually extreme value (contamination, a measurement error, or a
genuine rare event). It **strongly distorts the mean** and **barely moves the
median**.

> **Reviewer's quick test:** if the mean is much larger than the median, suspect
> a right-skewed distribution or an influential outlier — and ask to see the
> raw distribution.

This is why median household income is reported instead of mean income: a few
billionaires inflate the mean far above what a typical household earns. The same
thing happens to RNA-seq expression, where one runaway gene dominates the mean.

---

## 🧠 Core Intuition — Measures of Spread

Two datasets can share a mean yet be utterly different:

```
A:  5  5  5  5  5      → mean 5, no variation at all
B:  1  3  5  7  9      → mean 5, spread out widely
```

The mean alone cannot tell them apart. We need a number for **dispersion**.

### Variance

The recipe: measure each value's distance from the mean, **square** the
distances (so positives and negatives don't cancel), and average them.

$$s^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i - \bar{x})^2$$

> **Why $n-1$ and not $n$?** When you estimate spread *from a sample*, you've
> already "spent" one piece of information estimating the mean. Dividing by
> $n-1$ (the *degrees of freedom*) corrects a bias that would otherwise make the
> sample variance too small. For the whole population you'd divide by $n$. Don't
> worry about deriving this yet — just know the sample formula uses $n-1$.

### Standard deviation

Variance is in *squared* units (mm², which is hard to picture), so we take the
square root to return to the original units:

$$s = \sqrt{s^2}$$

Large SD → data spread out; small SD → data clustered. Same center can hide very
different SDs:

```
small SD:   8  9  10  10  11  12      (tightly packed around the mean)
large SD:   1  3   5  10  15  20      (widely scattered)
```

### Other spread measures worth knowing

- **Range** = max − min. Simple, but defined entirely by the two most extreme
  (and least reliable) points.
- **Interquartile range (IQR)** = Q3 − Q1, the spread of the middle 50%. Robust
  to outliers — the boxplot's backbone ([Chapter 4](04-data-visualization.md)).
- **Coefficient of variation (CV)** = $s / \bar{x}$. Spread *relative* to the
  mean, so you can compare variability across genes or measurements on different
  scales.

---

## 🔬 Worked Example — computing variance by hand

Dataset B: $1\ 3\ 5\ 7\ 9$, with $\bar{x} = 5$.

| $x_i$ | $x_i - \bar{x}$ | $(x_i - \bar{x})^2$ |
|:---:|:---:|:---:|
| 1 | −4 | 16 |
| 3 | −2 | 4 |
| 5 | 0 | 0 |
| 7 | 2 | 4 |
| 9 | 4 | 16 |
| | **Sum** | **40** |

Sample variance $s^2 = \dfrac{40}{5-1} = 10$, so $s = \sqrt{10} \approx 3.16$.

For Dataset A ($5\ 5\ 5\ 5\ 5$) every deviation is 0, so $s^2 = 0$ and $s = 0$.
Same mean, completely different spread — exactly what a dispersion measure is
for.

---

## ⚠️ Common Misconceptions

- **"Report the mean and you've described the data."** Without a spread measure,
  a mean is incomplete. Mean weight "30 g" could be a uniform colony (SD 1 g) or
  a wildly heterogeneous one (SD 10 g).
- **"The mean is always the center."** For skewed data the mean is *displaced*
  toward the long tail; the median is the more representative center.
- **"Outliers should always be deleted."** No — an outlier may be the most
  important real observation (a hypervirulent strain, a contamination event
  worth catching). Investigate before discarding.
- **"Bigger SD means worse data."** SD measures variability, not quality. High
  variability can be the biological signal you're studying.

---

## 🧬 Scientific Applications

- **RNA-seq:** expression values like $10, 11, 12, 10, 13, 500$ have a mean
  dragged up by one gene; the median (~11–12) is the honest center. Right-skew
  is the norm, not the exception — a key reason counts get log-transformed.
- **Quality control:** read-length or coverage SD flags inconsistent library
  prep. A huge SD across technical replicates means trouble upstream.
- **Population biology:** mean ± SD of a trait (body weight, yield) summarizes a
  population, and the SD itself is often the quantity of interest (uniformity).

---

## 🔎 The Reviewer's Perspective

> "Mean body weight was 30 g."

> **Reviewer:** "What was the *variability*? A mean without a spread measure
> (SD, IQR, or a visualized distribution) is uninterpretable — I cannot tell a
> tight, reproducible result from a noisy one. And given the likely skew, is the
> mean even the right summary, or should the median be reported?"

Demanding spread, and questioning whether the mean is appropriate, are two of
the most reliable reflexes a reviewer has.

---

## 🤖 The AI-Evaluation Perspective

A subtle thing the original tutoring caught: the learner's reasoning was
*correct* but phrased as loose intuition. AI-evaluation (and peer review) reward
**justification style**, not just the right label. Watch the upgrade:

| Loose intuition | Reviewer-grade rule |
|---|---|
| "Outliers exist → use the median." | "The median is preferred when the distribution is **skewed** or contains **influential extreme values that distort the mean**." |
| "Spread out → higher variance." | "Variance quantifies **average squared deviation from the mean**; larger deviations increase it." |

Same idea, but the second column states a **decision rule**, names the
*mechanism*, and is far harder to argue with. Train yourself to speak the second
column.

---

## ✅ Check Your Understanding

Dataset: `2  4  4  6  14`. Do these without a calculator — the reasoning matters
more than perfect arithmetic.

**Q1.** Calculate the mean.
**Q2.** Calculate the median.
**Q3.** Calculate the mode.
**Q4.** Would the mean or the median better represent the center? Why?
**Q5.** Compare Dataset A `5 5 5 5 5` and Dataset B `1 3 5 7 9`. Which has larger
variance, and why?

---

## 📝 Sample Answers & Assessment

> **Learner's answers:** *"6; 4; 4; median will do better since we have outliers;
> Dataset B has larger variance since the values are spread out from the mean.
> Dataset A has no variability from the centre."*

**Q1 — Mean — 10/10.** $\frac{2+4+4+6+14}{5} = \frac{30}{5} = 6$. ✔

**Q2 — Median — 10/10.** Sorted: $2,4,\mathbf{4},6,14$ → middle value $4$. ✔

**Q3 — Mode — 10/10.** Most frequent value $= 4$. ✔

**Q4 — Mean vs. median — 9/10.** Correct intuition, incomplete justification.
The missing word is **robustness**:

> "The median is more robust because the dataset contains a high-value outlier
> (14) that skews the mean upward, making the mean less representative of the
> central tendency."

**Q5 — Variance — 9.5/10.** Correct reasoning, sharpened:

> "Dataset B has higher variance because its observations lie farther from the
> mean (deviations of ±4, ±2, 0), whereas Dataset A has **zero dispersion** —
> every value equals the mean, so its variance is exactly 0."

**Examiner's note.** The arithmetic and intuition are excellent; the growth edge
is **language**. Convert "outliers exist → median" into the decision rule
"prefer the median under skew or influential extremes," and "spread out → bigger
variance" into "variance = average squared deviation from the mean." Precise
phrasing *is* the reviewer skill.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Mean** | Balancing point; sensitive to every value, including outliers. |
| **Median** | Middle by rank; robust to outliers and skew. |
| **Mode** | Most frequent value; the only center valid for nominal data. |
| **Outlier** | An extreme value that distorts the mean but barely moves the median. |
| **Variance** $s^2$ | Average squared deviation from the mean (sample uses $n-1$). |
| **Standard deviation** $s$ | $\sqrt{\text{variance}}$; spread in the original units. |
| **IQR / CV** | Robust spread (middle 50%) and relative spread. |

**Traps to remember:** never report a center without a spread · mean ≫ median
signals right-skew · don't reflexively delete outliers · SD measures
variability, not quality.

> **Next up:** numbers summarize, but the human eye catches what summaries hide.
> [Chapter 4 — Data Visualization](04-data-visualization.md).

---

[← Chapter 2](02-types-of-data.md) · [Table of Contents](../README.md) · [Next: Chapter 4 — Data Visualization →](04-data-visualization.md)
