# Chapter 4 — Data Visualization

> **Part I — Foundations of Statistical Thinking**
> [← Chapter 3](03-describing-data.md) · [Table of Contents](../README.md) · [Next: Chapter 5 — Probability Basics →](05-probability-basics.md)

---

A summary statistic compresses a dataset into one number — and compression
*loses information*. Visualization is how you check what was lost before you
trust the summary. For reviewers, bioinformaticians, and AI evaluators alike,
the discipline of *looking at the distribution first* prevents a large class of
embarrassing mistakes.

---

## 🎯 The Big Picture

Look at this dataset:

```
3, 4, 4, 5, 6, 7, 8, 100
```

Your instinct might be to reach for the mean or the variance. But before any
calculation, your brain should **see** it: seven values huddled near 5, and one
lone value at 100. Humans are extraordinary visual pattern detectors — a plot
exploits hardware that a table of numbers does not. The reviewer's golden rule:

> **Never trust a summary statistic before you've seen the distribution it came
> from.**

---

## 🧠 Core Intuition — three workhorse plots

### 1. Histogram — the shape of one variable

A histogram bins values and shows how often each bin occurs. Dataset
$1,1,2,2,2,3,4,10$:

```
value   frequency
  1     ██
  2     ███
  3     █
  4     █
 10     █          ← lonely bar far to the right = outlier / right skew
```

At a glance you see **clustering, skewness, multiple peaks, and outliers** —
none of which a single mean would reveal.

### 2. Boxplot — a five-number summary you can scan

A boxplot draws the median, the quartiles (Q1, Q3), the "whiskers," and outliers
as dots. Its anatomy:

```
        Q1     median   Q3
         |       |       |
   |-----[=======|=======]-----o
   whisker     the box      whisker  outlier
  (≈min)   (middle 50%, the IQR)   (≈max)
```

- The **box** spans the IQR (middle 50% of the data) — the robust spread from
  [Chapter 3](03-describing-data.md).
- The **line in the box** is the median.
- **Dots beyond the whiskers** are flagged outliers.

Boxplots are the reviewer's friend because they make skew and outliers jump out
and they compare groups side by side cleanly.

### 3. Scatter plot — the relationship between two variables

Plot one variable against another to reveal **trend, curvature, clusters, and
noise**. Coverage vs. assembly quality might show a positive trend that
**plateaus** — a pattern a single correlation coefficient would flatten into one
misleading number.

```mermaid
flowchart LR
    A["One variable?"] --> H["Histogram / boxplot<br/>→ shape, center, spread, outliers"]
    B["Two variables?"] --> S["Scatter plot<br/>→ trend, curvature, clusters"]
    C["Categories?"] --> Bar["Bar chart of counts<br/>→ frequencies"]
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
One variable?  → Histogram / boxplot   (shape, center, spread, outliers)
Two variables? → Scatter plot          (trend, curvature, clusters)
Categories?    → Bar chart of counts   (frequencies)
```

</details>

---

## 👁️ Visual Intuition — why the shape matters

Three histograms with **similar means** but very different stories:

```
Symmetric            Right-skewed           Bimodal
   ▁▃▅█▅▃▁              █▅▃▁▁▁▁                ▅█▃ ▁ ▃█▅
mean ≈ median       mean  >  median        mean hides TWO groups
```

The right-skewed case is the one to internalize: a long right tail pulls the
**mean above the median** (the reviewer's skew check from
[Chapter 3](03-describing-data.md)). The bimodal case is even more dangerous —
the mean lands in a *valley* where almost no data actually is, describing a
"typical" observation that doesn't exist.

> **The cautionary classic:** *Anscombe's quartet* — four datasets with nearly
> identical means, variances, and correlation coefficients that look completely
> different when plotted (one is linear, one curved, one a single outlier
> driving everything). It is the definitive argument for *always plotting your
> data.* (Its modern cousin, the "Datasaurus dozen," hides a cartoon dinosaur
> behind identical summary statistics.)

---

## 🔬 Worked Example — visualization catches what the mean hides

RNA-seq expression for five genes: $0.1, 0.2, 0.2, 0.3, 5.0$.

- **Mean** $\approx 1.16$ — but no gene is near 1.16.
- **Histogram** instantly shows four low-expression genes and one extreme gene.

This shape — most features low, a few enormous — is the *typical* RNA-seq
distribution and the reason expression data is usually log-transformed before
analysis. The plot tells you that in one second; the mean actively misleads.

---

## ⚠️ Common Misconceptions

- **"The summary is enough."** Identical means/variances can hide wildly
  different shapes (Anscombe). Plot first.
- **"A higher average means everything went up."** Not if one feature dominates
  the mean — see the AI-failure example below.
- **"Outliers are plotting clutter to hide."** They're often the most
  scientifically interesting points; a good plot *surfaces* them.
- **"Bar chart = histogram."** A bar chart compares categories (nominal); a
  histogram shows the distribution of one continuous variable. Different jobs.

---

## 🧬 Scientific Applications

- **RNA-seq / metagenomics:** histograms of expression or abundance reveal the
  heavy right skew that motivates log transforms and count models
  ([Chapter 20](20-count-data.md)).
- **Quality control:** boxplots of per-sample read counts expose failed
  libraries and batch structure ([Chapter 29](29-batch-effects.md)) at a glance.
- **Dose–response & growth:** scatter plots reveal saturation/plateau effects
  that a linear summary erases.
- **GWAS:** the Manhattan plot and Q–Q plot are specialized scatter/quantile
  visualizations built entirely on this logic.

---

## 🔎 The Reviewer's Perspective

Before accepting a reported mean, *p*-value, or model output, a strong reviewer
asks one question:

> **"What does the distribution actually look like?"**

If the paper shows only means and error bars, the reviewer wonders what the raw
points would reveal — skew? outliers? two hidden subpopulations? Many "modern"
journals now *require* showing individual data points over (or instead of) bar
charts for exactly this reason.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Average gene expression increased after treatment, therefore
> all genes increased their expression."

This is a textbook AI failure, and a visualization demolishes it:

> "The conclusion confuses a change in the **average** with a change in **every**
> gene. A histogram of per-gene changes would likely show that a few strongly
> up-regulated genes lifted the mean while most genes were unchanged or even
> down-regulated. The claim 'all genes increased' is not supported."

Pattern to score for: AI (and humans) routinely treat a moved average as if the
whole distribution shifted uniformly. The fix is always the same — *look at the
distribution.*

---

## ✅ Check Your Understanding

```
Dataset A:  1, 2, 2, 3, 3, 3, 4
Dataset B:  1, 1, 1, 1, 1, 10
```

**Q1.** Which dataset is more skewed?

**Q2.** Which dataset would have mean > median?

**Q3.** Which would best reveal the structure: a histogram or the mean?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"Dataset B. It has a big outlier value."*

**Assessment — ✔ Correct.** The lone value 10 stretches a long right tail,
creating **right (positive) skew**. Dataset A is roughly symmetric around 3.

> **Q2 — Sample answer:** *"Dataset B. Mean is swamped by the big outlier."*

**Assessment — ✔ Correct.** The outlier drags the mean upward far more than the
median. Dataset B: median $= 1$ but mean $= 2.5$. This is the reviewer's
one-line skew detector: **mean ≫ median ⇒ suspect right-skew.**

> **Q3 — Sample answer:** *"Histogram. It will show observations per
> category."*

**Assessment — ✔ Correct.** A mean compresses the whole dataset to one number; a
histogram preserves **shape, skewness, outliers, and multiple peaks**. For
Dataset B the histogram makes the "five 1's and one 10" structure obvious, while
the mean (2.5) describes no actual observation.

**Takeaway.** The transferable lesson behind all three: *never trust a summary
statistic before understanding the distribution it came from.*

---

## 🧾 Chapter Summary

| Plot | Shows | Reviewer use |
|---|---|---|
| **Histogram** | Distribution of one variable: shape, skew, peaks, outliers | "Is the mean even representative?" |
| **Boxplot** | Median, IQR, outliers; clean group comparison | "Is it skewed? Any outliers? Is the median shown?" |
| **Scatter plot** | Relationship between two variables: trend, curvature, clusters | "Is the relationship linear, or am I being sold a single $r$?" |

**Traps to remember:** identical summaries can hide different shapes (Anscombe) ·
a moved *average* ≠ a uniformly shifted *distribution* · mean ≫ median signals
right-skew · always visualize **before** you trust a number.

> **End of Part I.** You can now describe data honestly and see what summaries
> hide. Next we build the engine under all of inference — [Chapter 5 —
> Probability Basics](05-probability-basics.md).

---

[← Chapter 3](03-describing-data.md) · [Table of Contents](../README.md) · [Next: Chapter 5 — Probability Basics →](05-probability-basics.md)
