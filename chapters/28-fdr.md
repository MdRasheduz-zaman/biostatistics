# Chapter 28 — False Discovery Rate & Benjamini–Hochberg

> **Part VII — Omics & High-Dimensional Statistics**
> [← Chapter 27](27-bonferroni.md) · [Table of Contents](../README.md) · [Next: Chapter 29 — Batch Effects & Signal vs. Noise →](29-batch-effects.md)

---

This is the multiple-testing chapter that actually matters for a working
bioinformatician. Open any DESeq2, edgeR, limma, microbiome, or proteomics output
and you'll see `padj`, `q-value`, or `FDR` — **not** Bonferroni. The False
Discovery Rate, and the Benjamini–Hochberg procedure that computes it, is the most
widely used multiple-testing method in all of modern biology. It's the idea that
made large-scale genomics workable.

---

<details>
<summary>🧬 <b>Biology primer</b> — genes, screens, and 'discoveries' (new to the biology? expand this)</summary>

- **High-throughput screen.** Modern biology rarely tests one thing — an RNA-seq experiment tests *every* gene (often 20,000+) at once for a difference between conditions.
- **A "discovery"** here means a gene flagged as significantly different (e.g., differentially expressed). With 20,000 tests, a naïve 5% threshold alone would flag ~1,000 genes by pure chance.
- **q-value / adjusted p-value (`padj`).** What tools like DESeq2 and edgeR actually report — a p-value already corrected for all the tests run. "Significant at q < 0.05" is the genomics standard this chapter explains.

</details>

---

## 🎯 The Big Picture

Bonferroni ([Chapter 27](27-bonferroni.md)) asks a yes/no question: *"Can I avoid
even one false positive?"* For 20,000 genes where 500 truly change, its threshold
is so strict that most real genes are discarded along with the false ones —
biologists lose the biology. FDR asks a smarter question:

> **"Among the genes I report as significant, what *fraction* might be false?"**

Accepting a *controlled proportion* of false discoveries, instead of forbidding
all of them, recovers vastly more true signal.

---

## 🧠 Core Intuition

### The fishing analogy

You catch 100 fish; 5 are rotten → 5% are bad. FDR is the same: among 100 genes
declared significant, if ~5 are expected to be false positives, the **FDR = 5%**.

> **Definition:** the **False Discovery Rate** is the *expected proportion of false
> positives among the discoveries you declare significant.* This is **not** the
> Bonferroni question (probability of *any* false positive).

| You report | Expected false | FDR | Interpretation |
|---:|---:|:---:|---|
| 100 genes | 5 | 5% | ~95 are real |
| 1,000 taxa | 50 | 5% | ~950 are real |

Notice the *count* of false positives changes, but the *proportion* is fixed —
that's the quantity FDR controls.

### The q-value

A **q-value** (or adjusted *p*-value, `padj`) is a *p*-value passed through
multiple-testing correction. Where a *p*-value answers "how surprising under the
null?", a q-value answers "what FDR do I accept if I call this significant?" A
common cutoff is $q < 0.05$.

> **How to read DESeq2 output:** a beginner scans the `pvalue` column; an
> experienced analyst reads `padj`. Conclusions should rest on **q-values, not raw
> *p*-values.**

---

## 🔬 Worked Example — the Benjamini–Hochberg procedure

BH is the algorithm that turns *p*-values into FDR control. Three steps, with $m =
10$ tests and target FDR $Q = 0.05$:

**Step 1 — sort the *p*-values, smallest first** (rank $i = 1 \ldots m$).

**Step 2 — compute each rank's BH threshold** $\frac{i}{m}Q$:

| Rank $i$ | *p*-value | BH threshold $\frac{i}{m}Q$ |
|:---:|:---:|:---:|
| 1 | 0.001 | 0.005 |
| 2 | 0.004 | 0.010 |
| 3 | 0.010 | 0.015 |
| 4 | **0.020** | **0.020** |
| 5 | 0.030 | 0.025 |
| … | … | … |
| 10 | 0.900 | 0.050 |

Note the threshold **relaxes as rank increases** — the opposite of Bonferroni's
single strict cutoff.

**Step 3 — find the largest rank where $p \le$ threshold; everything up to it is
significant.**

- Rank 4: $0.020 \le 0.020$ ✓ (passes)
- Rank 5: $0.030 > 0.025$ ✗ (fails)

So **ranks 1–4 are significant.** Compare to Bonferroni ($0.05/10 = 0.005$), which
passes only ranks 1–2. **BH finds 4 discoveries where Bonferroni finds 2** — more
power, still with controlled FDR.

```mermaid
flowchart LR
    A["Sort p-values<br/>smallest → largest"] --> B["Threshold for rank i:<br/>(i/m) × Q"]
    B --> C["Find largest rank<br/>with p ≤ threshold"]
    C --> D["That rank & all below<br/>= significant (q < Q)"]
    style D fill:#eafbea,stroke:#33aa55
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Sort p-values (smallest → largest)
   → Threshold for rank i:  (i/m) × Q
   → Find largest rank with p ≤ threshold
   → That rank & all below = significant (q < Q)
```

</details>

---

## 👁️ Visual Intuition — the philosophical shift

| | **Bonferroni** | **Benjamini–Hochberg (FDR)** |
|---|---|---|
| Assumes | every false positive is a disaster | some false positives are fine if we gain real biology |
| Threshold | one strict cutoff $\alpha/m$ | a *sliding* cutoff $\frac{i}{m}Q$ |
| Discoveries | few | more |
| Power | low | higher |
| Goal | *eliminate* false positives | *manage* false discoveries |

A real metagenomics example: 1,000 taxa, 50 with raw $p < 0.05$ → after BH, perhaps
**7 with $q < 0.05$.** Those 7 are the defensible findings.

> **The deep insight:** BH doesn't try to eliminate false positives — it makes them
> *manageable*. That subtle shift is what made large-scale genomics possible.

---

## ⚠️ Common Misconceptions

- **"BH eliminates every false positive."** No — it **controls their proportion.** By
  design, an FDR of 5% means ~5% of your discoveries are expected to be false.
- **"Small raw *p*-value ⇒ real hit."** In DESeq2, three genes with small `pvalue`
  may yield only two with acceptable `padj`. Trust the adjusted column.
- **"FDR is just a looser Bonferroni."** It answers a *different question* —
  proportion of false discoveries, not probability of any.
- **"q-value = probability the hit is false."** It's an FDR threshold, not a
  per-gene probability — a subtle but real distinction.

---

## 🧬 Scientific Applications

- **RNA-seq / proteomics / microbiome:** DESeq2, edgeR, limma, and differential-
  abundance tools all report BH-adjusted `padj`/q-values; biological conclusions
  rest on these.
- **GWAS:** sometimes uses FDR in discovery phases, with Bonferroni-style thresholds
  for confirmation.
- **Any large screen:** FDR is the default whenever you'd rather keep most true
  signals at the cost of a few controlled false ones.

---

## 🔎 The Reviewer's Perspective

A reviewer reading an omics paper checks: were results filtered on **adjusted**
*p*-values (q-values), and at what FDR threshold? "200 genes at q < 0.05" is
interpretable (~10 expected false); "200 genes at raw p < 0.05" out of 20,000 is
not. Reporting raw *p*-values from a transcriptome-wide screen is a red flag.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "We found 500 significant genes ($p < 0.05$) out of 20,000,
> revealing widespread differential expression."

> **Evaluation:** "500 raw hits out of 20,000 is roughly the ~1,000 expected by
> chance — actually *fewer*. The analysis must report **FDR-adjusted** *p*-values
> (Benjamini–Hochberg). The number of genes surviving $q < 0.05$, not raw $p <
> 0.05$, is what supports a claim of differential expression."

The evaluator insists on the adjusted column before accepting any "N significant
features" claim.

---

## ✅ Check Your Understanding

**Q1.** 100 significant genes, FDR = 5%. About how many are expected to be false
positives?

**Q2.** What is the main difference between Bonferroni and FDR?

**Q3.** Which usually has higher power — Bonferroni or FDR?

**Q4.** In RNA-seq, which column matters more — raw *p*-value or adjusted *p*-value
(`padj`)? Why?

**Q5.** Complete: *"FDR controls the proportion of false positives among the
________."*

*(And from the BH procedure: why does BH usually find more significant features
than Bonferroni?)*

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"100 × 0.05 = 5 are false positives by FDR."* — **✔ Correct.**
~95 true discoveries, ~5 false.

> **Q2 — Sample answer:** *"Bonferroni asks the probability of any false positive. FDR
> finds the proportion of false positives among the discoveries — not the same
> question. Bonferroni is more accurate but has less power; FDR is more permissive
> and has more power. Biologists love FDR because it lets them find real biological
> effects."*

**Assessment — one word to fix.** The philosophical difference is right. The one
refinement: don't call Bonferroni *"more accurate"* — call it *"more
conservative."* Bonferroni can be *too* conservative and miss real effects, so
"accurate" is misleading.

> **Q3 — Sample answer:** *"FDR."* — **✔ Correct.** Higher power, more discoveries, more
false positives tolerated.

> **Q4 — Sample answer:** *"padj, because it's after considering multiple testing and
> FDR."* — **✔ Correct.** Exactly how experienced bioinformaticians read DESeq2.

> **Q5 — Sample answer:** *"discoveries."* — **✔ Perfect.**

> **BH bonus — Sample answer:** *"Because BH takes the rank of the raw p-values into
> account, and the threshold gets less strict as rank increases (rank/#tests × Q).
> Bonferroni controls any false positive; BH assumes some are inevitable and manages
> them."*

**Assessment — ✔ Excellent.** That's the mechanism precisely: the *sliding*
$\frac{i}{m}Q$ threshold is what gives BH its extra power over Bonferroni's single
cutoff.

**Takeaway.** This is reviewer-level understanding, not memorization. The
single wording upgrade — **"conservative," not "accurate"** — matters because it
captures *why* omics left Bonferroni behind: not that Bonferroni is wrong, but that
it's so cautious it buries real biology. FDR trades a controlled sliver of false
discoveries for the power to find what's actually there.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **FDR** | Expected *proportion* of false positives among declared discoveries. |
| **vs. Bonferroni** | FWER forbids *any* false positive; FDR controls their *fraction*. |
| **q-value / `padj`** | A *p*-value adjusted for multiple testing; use $q < 0.05$. |
| **Benjamini–Hochberg** | Sort *p*-values; compare to sliding $\frac{i}{m}Q$; take largest passing rank. |
| **Why BH wins in omics** | More power than Bonferroni while controlling false discoveries. |

**Traps to remember:** FDR manages, not eliminates, false positives · trust `padj`,
not raw `pvalue` · BH's threshold slides up with rank · "conservative," not
"accurate," describes Bonferroni.

> **Next up:** even with perfect statistics, a hidden technical variable can
> manufacture entirely fake biology — [Chapter 29 — Batch Effects & Signal vs.
> Noise](29-batch-effects.md).

---

[← Chapter 27](27-bonferroni.md) · [Table of Contents](../README.md) · [Next: Chapter 29 — Batch Effects & Signal vs. Noise →](29-batch-effects.md)
