# Chapter 20 — Count Data Models (Poisson & Negative Binomial)

> **Part V — Regression & Predictive Modeling**
> [← Chapter 19](19-mle.md) · [Table of Contents](../README.md) · [Next: Chapter 21 — Bias–Variance Tradeoff →](21-bias-variance.md)

---

This chapter explains *why tools like DESeq2 and edgeR exist* — and why RNA-seq
and metagenomic counts should **not** be analyzed with ordinary *t*-tests.
Sequencing produces **counts**, and counts misbehave in ways that break the
normal-distribution machinery of earlier chapters. It's the most directly
applicable chapter for anyone doing differential abundance or expression.

---

<details>
<summary>🧬 <b>Biology primer</b> — genes, expression, and read counts (new to the biology? expand this)</summary>

- **Gene / gene expression.** A *gene* is a stretch of DNA coding for a product (often a protein). A cell "expresses" a gene by transcribing it into **RNA**; more RNA copies ≈ the gene is **more active**.
- **RNA-seq.** A technology that fragments all the RNA in a sample and **sequences** it, producing millions of short strings called **reads**. The number of reads landing on a gene is its **count** — a proxy for how strongly that gene is expressed.
- **Differential expression.** The central question: *does a gene's expression differ between conditions* (diseased vs. healthy, treated vs. control)? That is a comparison of **counts** — exactly this chapter's subject.
- **Metagenomics / differential abundance.** Same idea, but reads come from a whole microbial community, and counts measure how abundant each microbe is. "Differential abundance" is the metagenomic cousin of differential expression.
- **Why counts misbehave.** You don't measure expression on a smooth scale — you *count* reads. Counts are non-negative integers whose variance grows with the mean, which is why ordinary normal-based statistics misfire.

</details>

---

## 🎯 The Big Picture

**Count data** record *how many times something happened*: viral reads (120),
gene reads (400), mutations (3), mosquitoes trapped (27). Counts have three
properties that ordinary statistics ignores at its peril:

- they **cannot be negative**,
- they are **often heavily skewed**, and
- their **variance depends on the mean** (bigger counts vary more).

Compare a roughly symmetric variable like height (170, 171, …, 178) with typical
gene counts: `0, 0, 1, 0, 2, 0, 150, 0, 500`. The second is nothing like a bell
curve — and applying normal-based methods to it produces unreliable results.

---

## 🧠 Core Intuition

### Poisson: the simplest count model

The Poisson distribution models counts of events — mutations, arrivals, rare
occurrences. Its defining property:

$$\text{mean} = \text{variance} \qquad (\mu = \sigma^2)$$

If the average is 5 mutations per genome, Poisson assumes the variance is *also*
5: most genomes show 4–6, fewer show 0 or 10.

### Overdispersion: where Poisson breaks

Real biological counts routinely violate $\mu = \sigma^2$. You observe a mean of 5
but a variance of 50. This is **overdispersion**:

$$\text{variance} > \text{mean}$$

It's the norm in biology, because samples vary for reasons beyond random counting
noise — different individuals, environments, and sequencing runs all add
variability. Gene-expression counts of 100, 500, 50, 900 across four patients have
a variance far exceeding their mean. Poisson, which *assumes* variance = mean,
badly underestimates the spread — and therefore overstates significance.

### Negative binomial: the fix

The **negative binomial** distribution allows **variance > mean**, modeling
"biological variability beyond random counting noise." This is exactly why
RNA-seq tools (DESeq2, edgeR) fit negative-binomial GLMs ([Chapter 18](18-glms.md))
by maximum likelihood ([Chapter 19](19-mle.md)) rather than Poisson or a *t*-test:

| Distribution | Variance assumption | Reality fit |
|---|---|---|
| Poisson | variance = mean | too rigid for biology |
| **Negative binomial** | variance ≥ mean (extra dispersion) | matches biological data |

---

## 🔬 Worked Examples — depth, normalization, and fold change

### Sequencing depth confounds raw counts

| Sample | Library size | Gene counts |
|---|:---:|:---:|
| A | 1 million reads | 100 |
| B | 10 million reads | 1000 |

Did expression increase 10×? **Probably not** — Sample B simply has more reads.
Raw counts mix **biological signal** with **sequencing effort**, and you must
separate them before comparing.

### Normalization

RNA-seq tools estimate **size factors** to put samples on a common scale,
conceptually:

$$\text{normalized count} \approx \frac{\text{observed count}}{\text{sequencing depth (size factor)}}$$

After normalization, A and B above may show *identical* expression — the apparent
10× difference was pure depth.

### Fold change and log fold change

The standard effect-size measure for expression. Control = 100, Treatment = 200:

$$\text{fold change} = \frac{200}{100} = 2 \quad (\text{a 2-fold increase})$$

Usually reported as **log₂ fold change** for its elegant symmetry:

$$\log_2(2) = +1 \quad (\text{2× up}), \qquad \log_2(0.5) = -1 \quad (\text{2× down})$$

Up- and down-regulation become symmetric around zero — far easier to read and plot
than raw ratios (where "up" runs 1→∞ but "down" is squeezed into 0–1).

---

## 👁️ Visual Intuition — the volcano plot

The signature omics figure combines effect size and significance — the very
pairing from [Chapter 11](11-effect-size.md):

```
 -log10(p)
     ▲                    ● ●        ← high significance + large |log2FC|
 high│   ●●               ● ●  ●        = the interesting genes (corners)
     │     ● ●          ● ●
     │  ● ● ● ● ●   ● ● ● ● ●
 low │ ●●●●●●●●●●●●●●●●●●●●●●●●
     └────────────┼────────────►  log2 fold change
                  0
       down-reg        up-reg
```

- **X-axis:** $\log_2$ fold change (effect size, direction).
- **Y-axis:** $-\log_{10}(p)$ (significance — higher = more significant).
- **Upper corners** = large effect *and* strong evidence = the genes worth chasing.

A gene needs **both** a large fold change and a small *p*-value to land in a
corner — neither alone suffices, exactly the lesson of effect size vs.
significance.

---

## ⚠️ Common Misconceptions

- **"Run a *t*-test on raw counts."** Counts are skewed, non-negative, and
  variance-scales-with-mean — they violate the *t*-test's normal, constant-variance
  assumptions.
- **"Average count doubled, therefore significant."** Significance requires a model
  plus a **variability estimate** plus **replication** — not just a bigger mean.
- **"Poisson handles all counts."** Only when variance ≈ mean. Biological
  overdispersion usually demands the negative binomial.
- **"Bigger raw count = more expression."** Not without **normalization** —
  deeper sequencing inflates everything.

---

## 🧬 Scientific Applications

- **RNA-seq differential expression:** DESeq2/edgeR fit negative-binomial models,
  normalize by size factors, and report log₂ fold changes with FDR-adjusted
  *p*-values ([Chapter 28](28-fdr.md)) — visualized as volcano plots.
- **Metagenomic differential abundance:** "Virus X: 100 reads in healthy, 200 in
  diseased" cannot be called an increase without normalization, replication, and a
  variability estimate.
- **Mutation / variant counts:** Poisson or negative-binomial models for mutational
  burden and rare-event rates.

---

## 🔎 The Reviewer's Perspective

When a paper claims "viral abundance doubled," the reviewer asks four questions:

1. Were the counts **normalized** for sequencing depth?
2. Was the comparison **replicated** (biological replicates, not just reads)?
3. Was **variance/overdispersion** estimated (Poisson vs. negative binomial)?
4. Is the **model appropriate** for count data at all?

A doubling of a raw average, with none of the above, is not evidence of
differential abundance.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Treatment counts (200) are double the control counts (100), a
> statistically significant 2-fold increase in expression."

> **Evaluation:** "Unsupported. (1) Significance is asserted with no variability
> estimate, replication, or model. (2) Raw counts aren't normalized for sequencing
> depth. (3) Count data require a Poisson/negative-binomial model, not a bare
> ratio. The fold change (2×) is a descriptive effect size, not a significance
> test."

The evaluator separates the **descriptive** fold change from the **inferential**
claim, and checks for normalization and an appropriate count model.

---

## ✅ Check Your Understanding

**Q1.** Why is a *t*-test often inappropriate for raw RNA-seq counts?

**Q2.** What does overdispersion mean?

**Q3.** Why is the negative binomial often preferred over Poisson in biology?

**Q4.** Why is normalization necessary before comparing counts?

**Q5.** Control = 50 counts, Treatment = 200 counts. What is the fold change?

---

## 📝 Sample Answers & Assessment

Try each question yourself first, then compare with these model answers and the notes on what earns full marks.

**Q1 — Sample answer.** Raw counts are **skewed, non-negative, and have
variance that grows with the mean**, violating the *t*-test's assumptions of
normality and constant variance. They also aren't normalized for library size.
Count-appropriate GLMs (Poisson/negative binomial) are the right tools.

**Q2 — Sample answer.** Overdispersion means the **variance exceeds the mean**
($\sigma^2 > \mu$) — more spread than a Poisson model predicts, caused by genuine
biological variability between individuals, environments, and runs.

**Q3 — Sample answer.** Poisson forces variance = mean, which biological data violate.
The **negative binomial adds a dispersion parameter**, letting variance exceed the
mean and thereby matching reality — preventing the understated variance (and
inflated significance) that Poisson would produce.

**Q4 — Sample answer.** Because raw counts confound **biological signal with sequencing
depth.** A sample with 10× more reads shows ~10× higher counts even with identical
underlying expression. Normalization (size factors) puts samples on a comparable
scale so differences reflect biology, not effort.

**Q5 — Sample answer.** $\dfrac{200}{50} = 4$ — a **4-fold increase**
($\log_2 4 = +2$). (Still descriptive: significance needs a model, normalization,
and replication.)

**Takeaway.** The thread tying this chapter to your work: metagenomic
abundance, Kraken2 classifications, and differential-abundance analyses are all
**count** problems, not continuous ones. Reaching for a *t*-test on raw counts is
the single most common — and most consequential — modeling error in the field.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Count data** | Non-negative, skewed, variance tied to mean — not normal. |
| **Poisson** | Simplest count model; assumes variance = mean. |
| **Overdispersion** | Variance > mean — the biological norm. |
| **Negative binomial** | Adds dispersion so variance can exceed mean (DESeq2/edgeR). |
| **Normalization** | Removes sequencing-depth effects via size factors. |
| **(log₂) fold change** | Effect size for expression; symmetric around 0 on the log scale. |
| **Volcano plot** | log₂FC (x) vs. −log₁₀(p) (y); corners = big effect + strong evidence. |

**Traps to remember:** no *t*-tests on raw counts · a doubled mean isn't a
significance test · Poisson assumes too little variance · always normalize before
comparing.

> **End of Part V.** You can now model continuous, binary, and count outcomes
> within one framework. Next we turn to the statistics of *machine learning* —
> starting with the idea that governs all of it: [Chapter 21 — Overfitting,
> Regularization & the Bias–Variance Tradeoff](21-bias-variance.md).

---

[← Chapter 19](19-mle.md) · [Table of Contents](../README.md) · [Next: Chapter 21 — Bias–Variance Tradeoff →](21-bias-variance.md)
