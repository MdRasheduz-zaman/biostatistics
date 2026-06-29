# Chapter 32 — Pseudoreplication

> **Part VIII — Experimental Design**
> [← Chapter 31](31-replicates.md) · [Table of Contents](../README.md) · [Next: Chapter 33 — Hierarchical & Nested Designs →](33-hierarchical-mixed-models.md)

---

Pseudoreplication is arguably the **most common statistical mistake in biology** —
the direct continuation of the replicate distinction from
[Chapter 31](31-replicates.md). It explains why *1,000,000 reads does **not** mean
$n = 1{,}000{,}000$*, and why ignoring it manufactures spectacular — and entirely
fake — statistical significance.

---

<details>
<summary>🧬 <b>Biology primer</b> — reads, organisms, and the experimental unit (new to the biology? expand this)</summary>

- **Read.** One short DNA/RNA string from a sequencer. A single sample yields millions of reads — but they all come from the *same* biological material.
- **Experimental unit.** The thing that was independently assigned to a condition: the mosquito, the patient, the plot. That — not the read, cell, or pixel — is what your sample size should count.
- **Why reads aren't replicates.** 100,000 reads from one mosquito are 100,000 correlated measurements of *one* organism, not 100,000 independent samples of the population. Treating them as independent is the error this chapter is about.

</details>

---

## 🎯 The Big Picture

Five mosquito pools, 20 mosquitoes each, sequenced to **5,000,000 reads** total. A
student announces "n = 5,000,000!" A statistician faints. Why? **Reads are
not independent biological samples.** The biological units are the 5 pools, so for
biological inference $n = 5$.

> **Definition:** *Pseudoreplication* occurs when non-independent observations are
> incorrectly treated as independent replicates — creating a **fake sample size.**

---

## 🧠 Core Intuition

### Correlated observations carry less information

The twin analogy makes it vivid. To estimate average human height:

- **1,000 people from different families** → 1,000 (roughly) independent
  observations. Good.
- **1,000 individuals who are actually 500 twin *pairs*** → only ~500 independent
  units, because twins share genetics and environment.

The observation *count* is the same; the *information* is not. Correlated
observations are partly redundant.

### The same trap, everywhere

| Setup | Looks like | True biological $n$ |
|---|---|---|
| 1 pool, 1,000,000 reads | $n = 1{,}000{,}000$ | **1** |
| 1 culture dish, 100 cells measured | $n = 100$ | **1** (dish) |
| 5 mice, 100 cells each | $n = 500$ | **5** (mice) |
| 1 patient, 1,000 PCRs | $n = 1{,}000$ | **1** (patient) |

In each case the reads/cells/PCRs are correlated *within* the true unit.

### Why it's dangerous — the uncertainty collapse

*P*-values, standard errors, and confidence intervals all shrink as $n$ grows. So
pretending $n = 5{,}000{,}000$ when really $n = 5$ makes:

```
fake n ↑↑↑   ⇒   SE ↓   CI ↓   p-value ↓
```

Everything looks **highly significant** — but the significance is an artifact of
the inflated count, *not* increased biological certainty. The biology became no
more certain; only the arithmetic lied.

> **The deep insight:** *One million measurements from one sample do not equal one
> million samples.* Or, in reviewer language: **the number of observations is not
> necessarily the number of independent experimental units.**

---

## 👁️ Visual Intuition

```
WRONG (pseudoreplication)          RIGHT (experimental units)
Read1 Read2 Read3 … Read 5,000,000     Pool1  Pool2  Pool3  Pool4  Pool5
   all treated as independent             five independent units
   → enormous fake confidence             → honest, modest confidence
```

A virus appearing in **Pools 1–5** is strong evidence (reproducible across
independent units). A virus with **1,000,000 reads in Pool 1 alone** is *not*
automatically strong evidence — it may just be one deeply-sequenced sample.

---

## ⚠️ Common Misconceptions

- **"More reads = bigger sample size."** Reads within a sample are correlated;
  they don't add independent units.
- **"100 cells from one dish = n = 100."** Usually $n = 1$ (the dish) — a classic
  pseudoreplication mistake.
- **"Tiny p-value = strong biology."** If it came from a fake $n$, it's strong
  *arithmetic*, not strong biology.
- **"Pseudoreplication only matters in ecology."** It pervades genomics, cell
  biology, neuroscience, and ML (see below).

---

## 🧬 Scientific Applications

- **Metagenomics:** the pool is the experimental unit; reads improve detection,
  coverage, and assembly, but do not increase biological replication.
- **Cell biology / breeding / agriculture:** cells within a dish, plants within a
  plot, animals within a cage — observations cluster within the true unit.
- **Machine learning:** 1,000 reads from Genome A in train and 1,000 more from the
  *same* Genome A in test is not "2,000 independent samples." The effective
  biological diversity is far smaller — a reason ML papers overestimate
  performance (closely related to leakage, [Chapter 23](23-data-leakage.md)).

---

## 🔎 The Reviewer's Perspective

Whenever a paper boasts a "huge sample size," the reviewer asks one question:

> **"What is the actual experimental unit — patient? pool? animal? genome?
> sequencing run?"**

This single question exposes pseudoreplication startlingly often. A reported
$n$ in the millions, traced back to a handful of biological units, collapses the
claimed significance.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Across 2 million reads, the viral abundance difference was
> highly significant ($p < 10^{-15}$)."

> **Evaluation:** "The *p*-value is driven by treating reads as independent
> replicates. If the reads come from a single pool (or a few), the true biological
> $n$ is tiny, and the standard error — hence the *p*-value — is invalid. The
> analysis should model the biological unit (e.g., a mixed model with pool as a
> random effect), not the read count."

The evaluator refuses to be impressed by an astronomically small *p*-value built on
a fake $n$.

---

## ✅ Check Your Understanding

**Q1.** Define pseudoreplication in your own words.

**Q2.** One mosquito pool, 2,000,000 reads — what is the biological sample size?

**Q3.** Why can pseudoreplication lead to artificially small *p*-values?

**Q4.** In a virome study, what are the most natural biological replicates?

**Q5.** Complete: *"One million measurements from one sample do not equal one
million ________."*

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"Miscounting correlated observations as independent
> experimental units. Independent observations ≠ experimental units. E.g., 1,000
> identical twins are really 500 independent units, since each pair isn't
> independent."* — **✔ Excellent.** Essentially the definition, and the twin example
nails the intuition: 1,000 observations, but not 1,000 independent units, because
twins share genetics and environment.

> **Q2 — Sample answer:** *"1."* — **✔ Correct.** No matter how many reads, contigs, or how
much coverage — $n = 1$ for biological inference.

> **Q3 — Sample answer:** *"Because we artificially incorporate many samples; more samples
> → more power."*

**Assessment — ✔ Correct, worth sharpening.** *P*-values are heavily driven by
sample size. Pretend $n = 2{,}000{,}000$ instead of $n = 1$ and the estimated
uncertainty collapses toward zero — **SE ↓, CI ↓, *p*-value ↓** — even though the
biology became no more certain. The significance is manufactured by the fake $n$.

> **Q4 — Sample answer:** *"Mosquito pools."* — **✔ Correct.** Pools 1–5 are the natural
biological replicates.

> **Q5 — Sample answer:** *"experimental units."* — **✔ Perfect.** (The original aphorism
says "...one million *samples*," but "experimental units" captures the same — and
arguably more precise — idea.)

**Takeaway.** The twin example shows you've internalized the *mechanism*, not
just the term. The one refinement: be explicit that the inflated $n$ **collapses the
standard error**, which is *why* the *p*-value shrinks. When the structure of the
data creates correlation, the cure is to model it — which is exactly where the next
chapter (hierarchical models) goes.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Pseudoreplication** | Treating correlated observations as independent replicates. |
| **Fake $n$** | Inflated sample size collapses SE/CI/*p* → false significance. |
| **The unit** | Count independent experimental units, not measurements/reads. |
| **ML version** | Many reads from one genome ≠ many independent samples. |
| **The fix** | Model the structure (mixed/hierarchical models, [Ch. 33](33-hierarchical-mixed-models.md)). |

**Traps to remember:** reads aren't replicates · 100 cells from one dish is $n = 1$ ·
a tiny *p* from a fake $n$ is meaningless · always ask "what is the experimental
unit?"

> **Next up:** when data has *levels* (mosquitoes in pools, students in schools, reads
> in genomes), the right tool models the hierarchy explicitly — [Chapter 33 —
> Hierarchical & Nested Designs (Mixed Models)](33-hierarchical-mixed-models.md).

---

[← Chapter 31](31-replicates.md) · [Table of Contents](../README.md) · [Next: Chapter 33 — Hierarchical & Nested Designs →](33-hierarchical-mixed-models.md)
