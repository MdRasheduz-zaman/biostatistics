# Chapter 27 — The Bonferroni Correction

> **Part VII — Omics & High-Dimensional Statistics**
> [← Chapter 26](26-multiple-testing.md) · [Table of Contents](../README.md) · [Next: Chapter 28 — FDR & Benjamini–Hochberg →](28-fdr.md)

---

The Bonferroni correction is the **sledgehammer** of multiple testing: simple,
guaranteed, and intentionally brutal. It controls the family-wise error rate
([Chapter 26](26-multiple-testing.md)) by demanding far stronger evidence from
every test — and in doing so reveals where the famous GWAS threshold comes from,
and why omics largely abandoned it.

---

<details>
<summary>🧬 <b>Biology primer</b> — SNPs and genome-wide association (new to the biology? expand this)</summary>

- **SNP.** A single-letter position in the genome that varies between individuals (e.g., some people have an A, others a G). The human genome has millions of common SNPs.
- **GWAS (genome-wide association study).** Tests *each* of ~1,000,000 SNPs for association with a trait or disease, asking "do carriers of this variant differ?" That's a million hypothesis tests in one study.
- **Why correction is unavoidable.** At the usual 5% threshold, a million tests would throw ~50,000 false hits by chance alone. Genomics therefore uses extremely strict thresholds — the reason GWAS reports p-values like 5 × 10⁻⁸.

</details>

---

## 🎯 The Big Picture

If 100 tests each risk a 5% false positive, the chance of **at least one** false
positive across the family is high. Bonferroni's demand:

> **"Keep the probability of even one false positive below 5% across all tests."**

It achieves this by dividing the significance threshold among the tests.

---

## 🧠 Core Intuition

### The formula

$$\alpha_{\text{new}} = \frac{\alpha}{m}$$

where $\alpha$ is the desired family-wide error rate and $m$ is the number of
tests. Every test must now clear this much stricter bar.

| Scenario | $m$ | Bonferroni threshold |
|---|---:|---|
| Small study | 100 | $0.05/100 = 0.0005$ |
| Metagenomics | 1,000 taxa | $0.05/1000 = 5\times10^{-5}$ |
| RNA-seq | 20,000 genes | $0.05/20000 = 2.5\times10^{-6}$ |
| **GWAS** | 1,000,000 SNPs | $0.05/10^{6} = 5\times10^{-8}$ |

> **There it is:** the legendary genome-wide significance threshold
> $p < 5\times10^{-8}$ is *just Bonferroni* for a million SNPs. Now you know where
> it comes from.

### The castle analogy

Picture a castle with 100 gates, each allowing a 5% chance of an intruder. The
overall chance of *someone* getting in is high. Bonferroni's response: **make every
gate far stricter** so the castle as a whole stays secure. A raw $p = 0.001$ —
which looks spectacular in isolation — fails the RNA-seq threshold of
$2.5\times10^{-6}$ entirely.

### Nothing is free — the cost is power

```
Without Bonferroni        With Bonferroni
─────────────────────     ─────────────────────
many discoveries          few false positives ✓
many false positives ✗    few discoveries
```

Bonferroni slashes false positives (FWER ↓) but inflates **false negatives** and
**lowers power** ([Chapter 9](09-errors-and-power.md)): $\text{Power} = 1-\beta$,
and $\beta$ rises. Many *real* effects get missed. It is intentionally
**conservative**.

### Why omics often skips Bonferroni

In RNA-seq, *thousands* of genes may genuinely change. Bonferroni's threshold is so
strict that it erases not only false positives but most true positives too —
biologists end up with a near-empty results table. So modern omics prefers
controlling the **proportion** of false discoveries (FDR, [Chapter 28](28-fdr.md))
rather than forbidding *any*.

| | **Bonferroni (FWER)** | **FDR** |
|---|---|---|
| Question | "Can I avoid *even one* false positive?" | "Can I control the *proportion* of false discoveries?" |
| Strictness | very conservative | more permissive |
| Power | low | higher |
| Best for | few tests, costly errors (GWAS confirmation) | thousands of tests (RNA-seq, microbiome) |

---

## ⚠️ Common Misconceptions

- **"Bonferroni is *more accurate*."** It's more **conservative**, which is not the
  same — it can be *too* strict and miss real biology (a key wording fix in the
  assessment below).
- **"Lowering false positives is purely good."** It trades directly against power;
  you lose true discoveries.
- **"Use Bonferroni for everything."** For thousands of tests with many true
  effects, it's the wrong tool — use FDR.
- **"5 × 10⁻⁸ is a law of nature."** It's just $0.05/10^6$ — Bonferroni for
  a million SNPs.

---

## 🧬 Scientific Applications

- **GWAS:** Bonferroni gives the genome-wide threshold $5\times10^{-8}$; appropriate
  because a false SNP-disease claim is costly and most SNPs are truly null.
- **Small targeted panels:** testing a handful of pre-specified hypotheses —
  Bonferroni is reasonable and easy to defend.
- **Metagenomics:** for 1,000 taxa the Bonferroni threshold ($5\times10^{-5}$) makes
  a "p = 0.001" taxon non-significant — surprising to beginners, and usually why
  FDR is preferred here instead.

---

## 🔎 The Reviewer's Perspective

Bonferroni is easy to check, so a reviewer asks: was the correction applied, and
with the **right $m$** (the true number of tests, including the ones not reported)?
They also watch for the opposite failure — Bonferroni applied to a massive omics
screen where it's so conservative the study is underpowered, and FDR would have
been the appropriate choice.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "After Bonferroni correction at $\alpha/m$, no genes were
> significant, so there is no differential expression."

> **Evaluation:** "The conclusion overreaches. Bonferroni is extremely conservative
> on transcriptome-wide data and may miss many true effects (low power). 'No genes
> survived Bonferroni' is not evidence of 'no differential expression' — an
> FDR-based analysis (Benjamini–Hochberg) is the standard, more powerful choice and
> may reveal real signal."

The evaluator distinguishes *absence of significance under a harsh correction* from
*absence of effect.*

---

## ✅ Check Your Understanding

**Q1.** $\alpha = 0.05$, 100 tests. What Bonferroni threshold should be used?

**Q2.** 1,000 taxa tested. What is the Bonferroni-adjusted $\alpha$?

**Q3.** Why does Bonferroni reduce false positives?

**Q4.** What is the major disadvantage of Bonferroni?

**Q5.** Which is more conservative — raw *p*-values or Bonferroni?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"0.05/100 = 0.0005."* — **✔ Correct.**

> **Q2 — Sample answer:** *"Alpha/1000."*

**Assessment — ✔ Formula correct; finish the arithmetic.** $0.05/1000 = 0.00005 =
5\times10^{-5}$. In a real review or interview, *compute the number* — a formula left
unevaluated reads as incomplete.

> **Q3 — Sample answer:** *"Because many false positives can occur just by chance in a
> multiple-testing setting."*

**Assessment — ✔ Correct intuition.** Sharper mechanism: *Bonferroni makes the
significance threshold much stricter, so random fluctuations rarely clear the
cutoff.*

> **Q4 — Sample answer:** *"It is too strict, false negatives increase, and so does the
> power of the study."*

**Assessment — ✗ one critical error.** **Power does *not* increase — it
decreases.** The chain is: false positives ↓, false negatives (β) ↑, and since
$\text{Power} = 1 - \beta$, power **↓**. This is exactly the kind of slip a reviewer
catches instantly, so it's worth nailing: more β always means less power.

> **Q5 — Sample answer:** *"B. Bonferroni."* — **✔ Correct.**

**Takeaway.** One reflex to lock in: **stricter threshold ⇒ higher β ⇒ lower
power.** Bonferroni buys safety from false positives by *spending* power. And in
phrasing, prefer "conservative" over "accurate" — Bonferroni isn't more correct, it's
more cautious, sometimes to a fault.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Bonferroni** | Test each hypothesis at $\alpha/m$ to control FWER. |
| **Effect** | Far stricter threshold → few false positives. |
| **GWAS threshold** | $5\times10^{-8}$ is just $0.05/10^6$. |
| **Cost** | Higher false negatives, **lower power** — conservative. |
| **When to avoid** | Thousands of tests with many true effects → use FDR instead. |

**Traps to remember:** "conservative," not "accurate" · stricter threshold ⇒ lower
power · finish the numerical threshold · "nothing survived Bonferroni" ≠ "no
effect."

> **Next up:** the more permissive, more powerful approach that modern genomics
> actually uses — and the exact procedure behind DESeq2's `padj`:
> [Chapter 28 — False Discovery Rate & Benjamini–Hochberg](28-fdr.md).

---

[← Chapter 26](26-multiple-testing.md) · [Table of Contents](../README.md) · [Next: Chapter 28 — FDR & Benjamini–Hochberg →](28-fdr.md)
