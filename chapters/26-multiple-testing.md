# Chapter 26 — Multiple Testing & the Family-Wise Error Rate

> **Part VII — Omics & High-Dimensional Statistics**
> [← Chapter 25](25-calibration.md) · [Table of Contents](../README.md) · [Next: Chapter 27 — The Bonferroni Correction →](27-bonferroni.md)

---

This is where classical statistics, designed for *one* hypothesis, collides with
modern biology, which tests *thousands at once*. The multiple-testing problem is
the reason a single small *p*-value means something very different in a
one-off experiment than in an RNA-seq study — and the reason every omics paper
must correct for it.

---

## 🎯 The Big Picture

Test one fair coin, get $p = 0.03$ at $\alpha = 0.05$ → "significant," with a 5%
false-positive risk by design. No problem. Now test **20,000 genes** where *none*
truly differ:

$$\text{expected false positives} = 20{,}000 \times 0.05 = 1{,}000$$

**One thousand "significant" genes — all fake.** The *p*-value didn't break; you
just asked the question 20,000 times, and 5% of the time it says "yes" by chance.
This is the **multiple-testing problem**, and it is the central statistical
hazard of high-dimensional biology.

---

## 🧠 Core Intuition

### Rare events become common when you look often enough

Twenty students each flip a fair coin 10 times. Will *someone* get 10 heads? Quite
possibly. Does that prove their coin is special? No. With enough tries, **rare
events become expected.** The same logic scales catastrophically:

| Tests | Expected false positives at α = 0.05 (under all-null) |
|---:|---:|
| 1 | 0.05 |
| 20 | 1 |
| 500 (taxa) | 25 |
| 20,000 (genes) | 1,000 |
| 1,000,000 (SNPs) | 50,000 |

> **The deep lesson:** *if you look hard enough, randomness will eventually look
> like biology.* The more questions you ask of the data, the more likely you are to
> find an apparently interesting answer that is pure noise.

### Even under pure randomness, some *p*-values are tiny

Under the null, *p*-values are uniformly distributed — so in 1,000 all-null tests,
about 50 land below 0.05 *by construction*. A small *p*-value, on its own, does
**not** imply a real effect when thousands of tests were run. The right question
becomes: *"Was this one of the expected false positives?"*

### Two ways to fight back

```mermaid
flowchart TD
    P["Multiple testing problem:<br/>too many false positives"] --> A["Control FWER<br/>'avoid even ONE false positive'"]
    P --> B["Control FDR<br/>'limit the PROPORTION<br/>of false discoveries'"]
    A --> Bon["Bonferroni<br/>(Chapter 27)"]
    B --> BH["Benjamini–Hochberg<br/>(Chapter 28)"]
    style A fill:#eef3ff,stroke:#5577cc
    style B fill:#eafbea,stroke:#33aa55
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Multiple testing problem: too many false positives
├─ Control FWER → "avoid even ONE false positive"
└─ Control FDR  → "limit the PROPORTION of false discoveries"
```

</details>

- **Family-Wise Error Rate (FWER):** the probability of making **even one** false
  positive across the whole *family* of tests. Controlling it (e.g., Bonferroni,
  [Chapter 27](27-bonferroni.md)) is strict.
- **False Discovery Rate (FDR):** accepts that some false positives are inevitable
  and controls their **proportion** among discoveries ([Chapter 28](28-fdr.md)) —
  the omics workhorse.

### The cost — power

Reducing false positives means stricter thresholds, which **lower power** ↑β
([Chapter 9](09-errors-and-power.md)). False positives ↓ buys false negatives ↑.
The correction you choose is really a choice about *which error you fear more.*

---

## 🔬 Worked Example — GWAS and the genome-wide threshold

A GWAS tests ~1,000,000 SNPs. Uncorrected, that's $1{,}000{,}000 \times 0.05 =
50{,}000$ expected false positives — completely unusable. This is *why* GWAS uses
the famous threshold $p < 5\times10^{-8}$ (Bonferroni for a million tests). Without
correction, every GWAS would be noise.

---

## ⚠️ Common Misconceptions

- **"A small *p*-value is always meaningful."** Not among thousands of tests, where
  small *p*-values arise by chance.
- **"500 of 10,000 genes were significant, so 500 are real."** You **cannot** know
  from raw *p*-values — all 500, none, or some fraction could be false. Correction
  is required first.
- **"More tests = more discoveries."** More tests = more *false* discoveries unless
  you correct.
- **"Correction is optional cleanup."** It's mandatory; without it, high-dimensional
  results are uninterpretable.

---

## 🧬 Scientific Applications

- **RNA-seq / proteomics:** tens of thousands of features → corrected (adjusted)
  *p*-values are non-negotiable.
- **Metagenomics:** testing 500–1,000 taxa for disease association yields ~25–50
  chance hits at α = 0.05; a reviewer's first question is "raw or corrected
  *p*-values?"
- **GWAS:** the $5\times10^{-8}$ threshold is multiple-testing correction made
  famous.

---

## 🔎 The Reviewer's Perspective

Whenever a reviewer sees *thousands of tests*, they immediately ask:

1. Was a **multiple-testing correction** applied?
2. **Bonferroni or FDR**?
3. Are reported *p*-values **raw or adjusted**?
4. **How many hypotheses** were tested in total?

"40 significant taxa out of 1,000" with no correction is treated as ~40 candidate
chance hits until proven otherwise.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Gene A was significant ($p = 0.03$), confirming its role in the
> disease."

> **Evaluation:** "If this came from a transcriptome-wide screen of ~20,000 genes,
> $p = 0.03$ is unremarkable — roughly 1,000 genes are expected to clear $p < 0.05$
> by chance. The claim needs a **multiple-testing-corrected** (adjusted) *p*-value.
> As stated, Gene A may simply be one of the expected false positives."

The evaluator always asks *how many tests produced this 'significant' result.*

---

## ✅ Check Your Understanding

**Q1.** 100 independent tests, all nulls true, α = 0.05. How many false positives
do we expect?

**Q2.** Why does the multiple-testing problem become severe in RNA-seq?

**Q3.** 10,000 genes tested; 500 have raw $p < 0.05$. Can we conclude 500 are truly
significant? Why or why not?

**Q4.** Which is more vulnerable to multiple testing — one *t*-test, or 1,000,000
SNP association tests?

**Q5.** Complete: *"If you look hard enough, randomness will eventually look like
________."*

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"100 × 0.05 = 5 false positives."* — **✔ Correct.**

> **Q2 — Sample answer:** *"RNA-seq tests tens of thousands of genes, so by random chance
> we get too many false-positive hits. 20,000 genes at α = 0.05 → 1,000 false
> positives."*

**Assessment — ✔ Excellent.** You connected the arithmetic directly to RNA-seq —
exactly how an omics scientist should reason.

> **Q3 — Sample answer:** *"Exactly 500 genes can be false positives at that rate. So we
> need multiple-testing correction."*

**Assessment — partially correct; one important fix.** Not *exactly* 500. With 500
raw hits among 10,000 tests, the number of false positives is **unknown** — it
could be all 500, none, or some fraction. Raw *p*-values cannot tell us, which is
precisely *why* we need correction.

> **Better answer:** "No. Thousands of tests were performed, so some of the 500 may
> be false positives. Multiple-testing correction is required before
> interpretation."

> **Q4 — Sample answer:** *"1,000,000 SNP tests — far more vulnerable, per our earlier
> calculations."* — **✔ Perfect.** This is why GWAS obsesses over correction.

> **Q5 — Sample answer:** *"Pattern / signal."* — **✔ Correct.** (The original phrasing was
"...look like **biology**," but pattern/signal captures the same idea.)

**Takeaway.** The subtle but important point: correction doesn't tell you that a
*specific* number of your hits are false — it bounds the *rate*. "We
expect about 5% to be false" is a statement about the *proportion*, not a verdict on
exactly which genes are real. That distinction is the whole point of FDR
([Chapter 28](28-fdr.md)).

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Multiple-testing problem** | Many tests → many false positives by chance (m × α). |
| **Under the null** | *p*-values are uniform, so some are tiny purely by chance. |
| **FWER** | Probability of *even one* false positive across all tests. |
| **FDR** | Expected *proportion* of false positives among discoveries. |
| **The cost** | Stricter thresholds reduce false positives but lower power. |
| **Reviewer reflex** | "How many tests? Raw or adjusted *p*-values?" |

**Traps to remember:** a small *p* among thousands of tests may be noise · you can't
name which hits are false from raw *p*-values · correction is mandatory, not
optional · controlling errors costs power.

> **Next up:** the strictest, most conservative correction — and where that famous
> GWAS threshold comes from: [Chapter 27 — The Bonferroni Correction](27-bonferroni.md).

---

[← Chapter 25](25-calibration.md) · [Table of Contents](../README.md) · [Next: Chapter 27 — The Bonferroni Correction →](27-bonferroni.md)
