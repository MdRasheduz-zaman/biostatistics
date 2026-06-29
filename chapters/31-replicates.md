# Chapter 31 — Biological vs. Technical Replicates

> **Part VIII — Experimental Design**
> [← Chapter 30](30-experimental-design.md) · [Table of Contents](../README.md) · [Next: Chapter 32 — Pseudoreplication →](32-pseudoreplication.md)

---

This distinction causes enormous confusion — even experienced researchers get it
wrong — and it directly determines your *true* sample size. Mislabel technical
replicates as biological ones and every *p*-value, confidence interval, and claim
that follows is inflated.

---

<details>
<summary>🧬 <b>Biology primer</b> — biological vs. technical replicates (new to the biology? expand this)</summary>

- **Biological replicate.** An *independent* biological unit subjected to the same condition — a different mouse, a different patient, a different field plot. These capture real biological variation, and they are what counts as your sample size *n*.
- **Technical replicate.** The *same* biological sample measured more than once — re-sequenced, re-pipetted, split across two lanes. These capture measurement noise, not biological variation.
- **Pool.** Several organisms physically combined into one sample before measurement. A pool is a single biological unit, however many individuals went into it.
- **Why it matters.** Statistics about a *population* need independent biological replicates. Re-measuring one sample ten times tells you about the instrument, not the population.

</details>

---

## 🎯 The Big Picture

You sequence one mosquito pool and detect 50 viral taxa. How confident should you
be? You can't tell — maybe the library prep was unusual, the flow cell performed
oddly, or contamination crept in. So you sequence it *again*. Now you have the
same sample measured twice. Have you learned more *biology*? Barely — you've mostly
learned about **measurement variability.** That single scenario is the whole
chapter.

| Replicate type | Answers the question | Estimates |
|---|---|---|
| **Technical** | "If I repeat the *measurement*, do I get the same answer?" | measurement error |
| **Biological** | "If I observe a *different biological unit*, do I reach the same conclusion?" | natural biological variation |

---

## 🧠 Core Intuition

### Technical replicates — same biology, repeated measurement

The biology is unchanged; only the measurement repeats:

- same RNA → two library preps,
- same DNA → two flow cells,
- same pool → three sequencing runs.

They tell you whether to *trust your instrument and protocol* — valuable, but they
do **not** increase biological sample size.

### Biological replicates — different biology

Different independent biological units — Pool 1…Pool 5, Mouse A/B/C, Animal 1/2/3.
*Now biology changes*, which is what lets you generalize to a population. To answer
"do *all* pools carry Virus X?", sequencing Pool 1 again is useless — you need
Pools 2, 3, 4, 5.

### The trap, in one line

> **One biological sample measured many times is still $n = 1$.** One patient, one
> blood draw, 1,000 PCRs → $n = 1$ patient. One pool, three runs → 1 biological
> replicate, 3 technical replicates.

### Why biological variation is usually what matters

Compare the two kinds of spread:

```
Technical replicates (same pool):   20%  21%  19%  20%   → tiny spread
Biological replicates (5 pools):    0%   5%   20%  35%  50%  → huge spread
```

The *biological* variability is typically far larger — and it's the variability
scientific conclusions actually depend on. A virus that shows up *across
independent pools* is evidence it's genuinely in the population; a virus with a
million reads in *one* pool may just be one deeply-sequenced sample.

---

## 👁️ Visual Intuition — reads ≠ replicates

```mermaid
flowchart TD
    P["1 mosquito pool"] --> R1["Run 1"]
    P --> R2["Run 2"]
    P --> R3["Run 3"]
    R1 & R2 & R3 --> N["Biological n = 1<br/>Technical n = 3"]
    style N fill:#fde8e8,stroke:#cc5555
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
1 mosquito pool
├─ Run 1 ┐
├─ Run 2 ┼→ Biological n = 1,  Technical n = 3
└─ Run 3 ┘
```

</details>

> **The sequencing trap:** "1,000,000 reads" feels like a huge sample. But if those
> reads come from **one pool**, then for *biological* inference $n = 1$. Read count
> and biological replication are entirely different concepts — reads buy detection
> sensitivity, coverage, and assembly quality, not biological generalization.

---

## ⚠️ Common Misconceptions

- **"1 sample × 5 runs = n = 5."** No — $n = 1$ biologically; the 5 are technical
  replicates.
- **"Technical replicates are useless."** Far from it — they validate
  reproducibility (ONT consistency, library prep, contamination, sequencing
  precision). They just answer a *different* question.
- **"More reads = more statistical power for biology."** Reads raise depth, not
  biological $n$.
- **"Deeply sequenced = strong evidence."** Depth in one sample ≠ reproducibility
  across samples.

---

## 🧬 Scientific Applications

- **Metagenomics / virome:** pool-to-pool consistency is the real evidence a virus
  is present in a population, not read count in one pool.
- **RNA-seq:** biological replicates (independent individuals) drive
  differential-expression conclusions; technical replicates are largely retired in
  modern protocols because the sequencer is reproducible enough.
- **Breeding / agriculture:** independent animals or plots are the biological
  replicates; repeated assays on the same sample are technical.
- **Clinical:** one patient assayed many times is still one patient.

---

## 🔎 The Reviewer's Perspective

The reviewer's instinct on seeing a sample size: *what is the experimental unit,
and is the reported $n$ biological or technical?*

| Paper says | Reviewer reads it as |
|---|---|
| "We sequenced one pool five times." | useful **technical validation** |
| "We sequenced five independent pools." | much stronger **biological evidence** |

A study reporting "n = 1,000,000" (reads) from one pool will be flagged for
pseudoreplication ([Chapter 32](32-pseudoreplication.md)).

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The virus was supported by over a million reads, providing
> strong evidence of its presence in the population."

> **Evaluation:** "Read count is not biological replication. A million reads from a
> single pool establish that the virus is abundant *in that one sample*, not that
> it's a reproducible feature of the population. Strong population-level evidence
> requires detection across independent biological replicates (multiple pools)."

The evaluator distinguishes *depth in one sample* from *reproducibility across
samples* — the heart of this chapter.

---

## ✅ Check Your Understanding

**Q1.** What is the main purpose of a technical replicate?

**Q2.** What is the main purpose of a biological replicate?

**Q3.** One mosquito pool sequenced five times — how many biological replicates?

**Q4.** Five independent mosquito pools, each sequenced once — how many biological
replicates?

**Q5.** Complete: *"Technical replicates estimate measurement variability, whereas
biological replicates estimate ________ variability."*

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"To test reproducibility of the measurement done in the
> experiment."* — **✔ Correct.** "If I repeat the measurement, do I get
approximately the same answer?"

> **Q2 — Sample answer:** *"To test biological reproducibility — it shows biological
> variability for better decisions and interpretation."* — **✔ Correct.** Even
sharper: *to estimate natural biological variability*, since biology is inherently
variable.

> **Q3 — Sample answer:** *"n = 1 here. Only one real biological sample. The 5 are
> technical replicates."* — **✔ Perfect.** One of the most common sequencing traps,
avoided cleanly.

> **Q4 — Sample answer:** *"n = 5."* — **✔ Correct.** The five independent pools are the
experimental units.

> **Q5 — Sample answer:** *"Biological."* — **✔ Correct.**

**Takeaway.** Full marks, and the underlying skill is the valuable part:
**you're reasoning in terms of experimental units**, exactly like a statistician or
careful reviewer. For your virome work, this means pool-to-pool reproducibility —
not read count — is your strongest evidence that a virus genuinely inhabits the
insectarium population.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Technical replicate** | Same biology, repeated measurement → estimates measurement error. |
| **Biological replicate** | Different biological unit → estimates natural variation. |
| **The trap** | One sample measured many times is still $n = 1$. |
| **Reads ≠ replicates** | Depth aids detection/assembly, not biological generalization. |
| **What matters** | Biological replicates drive most scientific conclusions. |

**Traps to remember:** 1 sample × k runs = $n = 1$ · technical replicates are useful
but answer a different question · a million reads from one pool is still one pool ·
report the biological $n$, not the read count.

> **Next up:** the formal name for treating non-independent observations as
> independent — and the most common statistical mistake in biology:
> [Chapter 32 — Pseudoreplication](32-pseudoreplication.md).

---

[← Chapter 30](30-experimental-design.md) · [Table of Contents](../README.md) · [Next: Chapter 32 — Pseudoreplication →](32-pseudoreplication.md)
