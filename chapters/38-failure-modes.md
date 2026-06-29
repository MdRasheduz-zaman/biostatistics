# Chapter 38 — Scientific Reasoning Failure Modes

> **Part X — Scientific Reasoning & the Reviewer's Mind**
> [← Chapter 37](37-evidence-hierarchies.md) · [Table of Contents](../README.md) · [Next: Chapter 39 — Survival Analysis →](39-survival-analysis.md)

---

This may be the single most important chapter in the course. Most published
studies that fail do so **not because of bad mathematics, but because of flawed
reasoning.** The failure modes below quietly corrupt biology, genomics,
metagenomics, breeding, medicine, and machine learning every single day. Learn to
name them and you can dismantle a flawed argument — human or AI — on sight.

---

## 🎯 The Big Picture

A flawless statistical test computed on a flawed *design* or *interpretation*
produces a confident, publishable, wrong answer. The defense is a catalog of
recurring traps and a checklist you run on every result. We'll cover ten.

---

## 🧠 Core Intuition — the ten failure modes

### 1. Selection bias — the sample isn't representative

Estimate mosquito viral prevalence sampling *only near human settlements* → your
20% may be wildly off for the true population.

> **The slogan that captures it:** *variance decreases with more data; **bias does
> not**.* Sample the wrong distribution and more data just makes you **more
> confident in the wrong answer** — CI shrinks around a biased value.

### 2. Survivorship bias — you only see the survivors

Sequence viruses only from *successful* infections and conclude "all viruses have
feature X" — when X merely *aided survival*. The famous WWII case: engineers wanted
to armor the bullet-riddled areas of *returning* planes; the right answer was the
**opposite** — the planes hit elsewhere never came back, so the *un*-hit areas were
the vulnerable ones. (Breeding version: studying only elite lines hides what made
the failures fail.)

### 3. Collider bias — conditioning creates a fake association

```mermaid
flowchart TD
    G["Genetics"] --> H["Hospitalization<br/>(collider)"]
    D["Disease severity"] --> H
    G -. "appear associated ONLY because<br/>we studied hospitalized patients" .- D
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Genetics          → Hospitalization (collider)
Disease severity  → Hospitalization (collider)
Genetics ┈ appear associated ONLY because we studied hospitalized patients ┈ Disease severity
```

</details>

If you study *only hospitalized* patients, Genetics and Severity can look
associated even when they're independent — because you **conditioned on a
collider** (a common effect). Many COVID studies suffered this. The rule:
**controlling for variables is not always good** — some should *never* be
conditioned on ([Chapter 35](35-dags-simpsons.md)).

### 4. Data leakage — test information enters training

Normalize or select features on the *whole* dataset before splitting → 99%
published accuracy, 60% in external validation. Any step that *learns from data*
must happen **after** the split — and feature selection must live **inside** the
cross-validation loop ([Chapter 23](23-data-leakage.md)).

### 5. *p*-hacking — torture the data until it confesses

Test overall → not significant. Then test males only, females only, young only, a
different transform, a different endpoint… until $p = 0.04$. The nominal *p*-value
is now invalid: 20 independent tests give
$1 - 0.95^{20} \approx 64\%$ chance of *at least one* false positive
([Chapter 26](26-multiple-testing.md)).

### 6. HARKing — Hypothesizing After Results are Known

Run the analysis, find a result, then *invent* a hypothesis and present it as
pre-specified. Exploration is fine; **disguising exploration as confirmation** is
not.

### 7. Multiple-testing fallacy

20,000 genes → ~1,000 significant by chance. The reason FDR/Benjamini–Hochberg
exist ([Chapter 28](28-fdr.md)).

### 8. Goodhart's Law

> *"When a measure becomes a target, it ceases to be a good measure."*

Reward a lab for *publication count* → many low-quality papers. Optimize hard for
a *validation metric* → real-world performance degrades. Ubiquitous in ML
leaderboards.

### 9. Publication bias

Journals favor positive results, so "drug works ×4" gets published while "drug
doesn't ×3" sits in file drawers — and meta-analyses inherit the distortion
([Chapter 37](37-evidence-hierarchies.md)).

### 10. "The result makes sense" — the most dangerous sentence

Humans excel at inventing plausible explanations *after* seeing an outcome. **A
plausible story is not evidence.** Evidence must come first; the narrative second.

---

## 👁️ The reviewer's failure-mode checklist

Run this on every paper (and every AI answer):

1. Could **selection bias** exist (is the sample representative)?
2. Could **survivorship bias** exist (are we seeing only winners)?
3. Could a **collider** have been conditioned on?
4. Could there be **data leakage**?
5. Could **multiple testing** explain this?
6. Was the hypothesis **truly pre-specified** (no HARKing/*p*-hacking)?
7. Is the metric being **gamed** (Goodhart)?
8. **What would make this conclusion wrong?**

> Question 8 is the master key: a scientist actively seeks the conditions under
> which their own claim fails.

---

## 🧬 Scientific Applications

These aren't abstractions — each maps to a routine bioinformatics mistake:
read-level leakage, ancestry-biased GWAS cohorts (selection bias), elite-line-only
breeding studies (survivorship), uncorrected differential-expression screens
(multiple testing), and leaderboard-chasing models (Goodhart). The failure modes
are the *why* behind half the methodological rules in this book.

---

## 🔎 The Reviewer's Perspective

The strongest reviewers don't just check the statistics — they audit the
*reasoning*: where the sample came from, what was conditioned on, whether the
hypothesis preceded the data, and what convenient story is doing the persuading.
The eight-question checklist above, applied honestly, *"will make you a better
scientist than many published authors."*

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "After examining subgroups, we found the treatment significantly
> improved outcomes in young males ($p = 0.03$), confirming our hypothesis."

> **Evaluation:** "Two red flags. (1) Significance found only after slicing into
> subgroups suggests **p-hacking / multiple comparisons** — the nominal *p* is
> invalid without correction. (2) 'Confirming our hypothesis' after a subgroup
> search is potential **HARKing**. The result is hypothesis-generating at best and
> needs pre-registered replication."

Spotting *p*-hacking, HARKing, and post-hoc storytelling is among the most valuable
things an evaluator can do, because these answers *sound* rigorous.

---

## ✅ Check Your Understanding

**Q1.** Why can't a huge sample size fix selection bias?

**Q2.** In a metagenomics ML project, how could feature selection *before*
cross-validation create data leakage?

**Q3.** Why is "trying many analyses until p < 0.05" statistically invalid?

**Q4.** In breeding, why might studying only successful elite lines create
survivorship bias?

**Q5.** A paper reports 500 significant genes from 20,000 tests but never mentions
FDR correction. What worries you, and why?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"We're at the wrong distribution. We get more confident in the
> wrong answer."* — **✔ Excellent.** Exactly the right intuition. Slogan to keep:
*variance decreases with more data; bias does not.* Sampling the wrong population
just shrinks the CI around a biased estimate.

**Q2 — Sample answer.** If you **select the top 500 genes using all 100
samples**, then cross-validate, the **test folds already influenced gene
selection** — the model "peeked" at the answers. The fix: feature selection must
happen **inside** each CV fold, on the training portion only. An extremely common
bioinformatics error ([Chapter 23](23-data-leakage.md)).

> **Q3 — Sample answer:** *"It's p-hacking — trying to find something that wasn't the
> research question to begin with."* — **✔ Correct.** One level deeper: *each extra
test raises the chance of a false positive.* Twenty tests →
$1 - 0.95^{20} \approx 64\%$ chance of at least one — so a "significant" hit is no
longer surprising.

> **Q4 — Sample answer:** *"Unsuccessful lines hold the information on what worsens
> survival; we never include them if we only use elite lines."* — **✔ Excellent.**
Precisely the lost information. If all elite lines carry Allele A, you might call it
"essential" — but it may sit in failed lines too. Without the failures, you can't
estimate the true effect.

> **Q5 — Sample answer:** *"500/20,000 = 0.025. At α = 0.05 we'd expect ~1,000 false
> discoveries. This is multiple testing; FDR correction is mandatory and wasn't
> done, so the discovery is meaningless."*

**Assessment — ✔ Very good, one refinement.** The "1,000 expected false discoveries"
holds *if all nulls are true* — and we don't know that; some genes may be genuinely
associated. The precise worry: **without correction, you cannot distinguish true
discoveries from chance discoveries.** Seeing 500 hits with *no* mention of FDR/BH/
Bonferroni/q-values is an immediate red flag.

**Takeaway.** Your strongest skill isn't mathematics — it's **experimental
reasoning**: you instinctively think about confounders, experimental units,
survivorship, and biological context, which is harder to teach than formulas. The
one nuance to carry: "expected false positives" assumes all nulls are true; the
honest framing is that *uncorrected results can't separate signal from chance.*

---

## 🧾 Chapter Summary

| Failure mode | One-line tell |
|---|---|
| **Selection bias** | Unrepresentative sample; more data ≠ less bias. |
| **Survivorship bias** | Only the survivors are observed (WWII planes). |
| **Collider bias** | Conditioning on a common effect fakes an association. |
| **Data leakage** | Test info enters training → inflated performance. |
| **p-hacking** | Many analyses until something is "significant." |
| **HARKing** | Inventing the hypothesis after seeing results. |
| **Multiple testing** | Thousands of tests → chance significance. |
| **Goodhart's Law** | A targeted measure stops being a good measure. |
| **Publication bias** | Positive results published; negatives buried. |
| **"It makes sense"** | A plausible story is not evidence. |

**Traps to remember:** bias doesn't shrink with $n$ · don't condition on colliders ·
feature-select inside the CV loop · pre-specify hypotheses · always ask *"what would
make this conclusion wrong?"*

> **Next up:** a specialized but essential method for "when does an event happen?"
> data — with two concepts (censoring and hazard) that separate understanding from
> button-pushing: [Chapter 39 — Survival Analysis](39-survival-analysis.md).

---

[← Chapter 37](37-evidence-hierarchies.md) · [Table of Contents](../README.md) · [Next: Chapter 39 — Survival Analysis →](39-survival-analysis.md)
