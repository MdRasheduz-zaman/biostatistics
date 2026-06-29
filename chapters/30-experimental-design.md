# Chapter 30 — Principles of Experimental Design & Power

> **Part VIII — Experimental Design**
> [← Chapter 29](29-batch-effects.md) · [Table of Contents](../README.md) · [Next: Chapter 31 — Biological vs. Technical Replicates →](31-replicates.md)

---

> *"Bad analysis can sometimes be fixed. Bad study design cannot."*

A huge fraction of published biological findings fail because of poor **design**,
not poor statistics. No amount of clever modeling rescues a confounded experiment
([Chapter 29](29-batch-effects.md)). This chapter covers the design principles —
experimental unit, replication, blocking, randomization, blinding, and power —
that determine whether your data can answer your question at all.

---

## 🎯 The Big Picture

Students imagine science as *collect → analyze → conclude.* The real workflow puts
design first:

```mermaid
flowchart LR
    Q["Question"] --> D["Study design"] --> C["Data collection"] --> A["Analysis"] --> R["Conclusion"]
    style D fill:#eef3ff,stroke:#5577cc
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Question → Study design → Data collection → Analysis → Conclusion
```

</details>

**The design determines everything downstream.** The single most important design
question is simply: *"What comparison will answer my scientific question?"*
Everything — treatment groups, controls, replication, randomization, the model —
follows from that.

---

## 🧠 Core Intuition — the building blocks

### The experimental unit

> The **experimental unit** is the smallest unit that *independently* receives a
> treatment (or is independently sampled).

This is the concept beginners most often miss:

| Scenario | Experimental unit | **Not** |
|---|---|---|
| 10 mice, 100 cells measured each | **mouse** | cell |
| 20 mosquitoes pooled, pool sequenced | **pool** | individual mosquito |
| 5 patients, blood drawn, PCR ×1000 | **patient** | PCR replicate |

Counting the wrong unit is the root of pseudoreplication
([Chapter 32](32-pseudoreplication.md)).

### Replication — two kinds

- **Biological replicates:** different biological entities (Mouse 1, 2, 3…) →
  estimate *natural variation*, the basis of most conclusions.
- **Technical replicates:** the same material measured repeatedly → estimate
  *measurement error*, not biological sample size.

(Full treatment in [Chapter 31](31-replicates.md).)

### Blocking

When a nuisance variable (farm, batch, day) adds variability, **block** on it:
group samples and apply *all* treatments *within* each block.

```
Farm A:  [Treatment | Control]
Farm B:  [Treatment | Control]
Farm C:  [Treatment | Control]
```

This removes between-farm variability from the comparison — the design-stage
cousin of adding a random effect ([Chapter 33](33-hierarchical-mixed-models.md)).

### Randomization — the greatest trick in science

Without randomization, treatment can line up with confounders ("treated animals
happened to be the healthy ones"). **Randomly** assigning treatment makes
assignment *independent of confounders* — including ones you never measured. As
$n$ grows, treatment and control groups become comparable on *everything*. This is
the foundation of causal inference ([Chapter 34](34-causation-vs-prediction.md)).

### Blinding

Humans bias measurements unconsciously. If a pathologist knows which slide is
"treated," scoring drifts. **Blinding** (the scorer doesn't know the group)
removes that bias.

### Power — planning to detect a real effect

**Power** = $1 - \beta$ = the probability of detecting a real effect if it exists
([Chapter 9](09-errors-and-power.md)). A study with power 0.30 misses a real
effect 70% of the time — a badly designed study. Power has four levers:

| Factor | Effect on power |
|---|---|
| Sample size ↑ | power ↑ |
| Effect size ↑ | power ↑ |
| Variability (noise) ↑ | power ↓ |
| Significance threshold α ↑ | power ↑ (at the cost of more false positives) |

> **Reviewer's caution:** a *large* sample makes even trivial effects significant.
> Always ask "is the effect **meaningful**?", not just "is it **significant**?"
> ([Chapter 11](11-effect-size.md)). Many omics studies (RNA-seq, microbiome,
> proteomics) are, conversely, *underpowered.*

Design also must anticipate **multiple testing** (20,000 genes → ~1,000 chance
hits, [Chapter 26](26-multiple-testing.md)) and **batch effects** (cases Monday,
controls Friday → disease = batch, [Chapter 29](29-batch-effects.md)).

---

## ⚠️ Common Misconceptions

- **"More measurements = bigger n."** Only more *experimental units* count; extra
  measurements per unit are technical replicates.
- **"Analysis can fix a bad design."** Confounding baked into the design (disease =
  batch) is often *unfixable* afterward.
- **"Randomization only balances known confounders."** It balances *unknown* ones
  too — its unique power.
- **"Statistically significant = well-powered + meaningful."** Significance can come
  from huge $n$ on a trivial effect, or be missed entirely by an underpowered study.

---

## 🧬 Scientific Applications

- **Breeding / agriculture:** field trials pioneered blocking and randomization
  (Fisher); plots are the experimental units, fields the blocks.
- **Metagenomics:** the pool (not the read or the mosquito) is the unit; distribute
  conditions across sequencing runs to avoid batch confounding.
- **Clinical trials:** randomization + blinding + power analysis are the pillars
  that make causal claims credible ([Chapter 37](37-evidence-hierarchies.md)).

---

## 🔎 The Reviewer's Perspective

A reviewer reconstructs the design before reading results: *What is the
experimental unit? How many biological replicates? Was treatment randomized? Is
condition confounded with batch? Was the study powered for a meaningful effect?*
Weaknesses here cannot be patched in the analysis, so they are often fatal.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "With 1,000,000 reads, the study had ample statistical power to
> detect viral differences."

> **Evaluation:** "Reads are not experimental units. If they come from one pool, the
> biological sample size is $n = 1$, and power for *biological* inference is
> minimal regardless of read count. The response confuses sequencing depth with
> replication."

The evaluator separates *depth* (reads) from *replication* (independent units) —
the core design literacy of this part.

---

## ✅ Check Your Understanding

**Q1.** If you sequence the same RNA sample five times, do you have five biological
replicates? Why or why not?

**Q2.** A mosquito pool of 50 mosquitoes produces one metagenomic sample. What is
the experimental unit?

**Q3.** Why can randomization help even with confounders you never measured?

**Q4.** Why is it dangerous if all disease samples are sequenced in one batch and
all controls in another?

**Q5.** A study has 3 biological replicates and 30 technical replicates. Which
number matters more for biological inference, and why?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"No. Biological replicates are independent experimental units;
> all 5 are from one RNA sample, so they're technical replicates. Biological = 1,
> technical = 5."* — **✔ Perfect.** Correctly separates biological from measurement
variation.

> **Q2 — Sample answer:** *"1 mosquito pool."* — **✔ Correct.** Treatment and sequencing
were applied to the *pool*, so the pool is the independent unit — not the 50
mosquitoes.

> **Q3 — Sample answer:** *"Randomization makes the confounders normally distributed among
> the groups, so estimation shows signal, not noise."*

**Assessment — ✔ Right intuition, one phrasing fix.** Randomization doesn't make
confounders *normally distributed*; it makes **treatment assignment independent of
confounders.** As $n$ grows, treatment and control groups become comparable on
**both measured and unmeasured** confounders — which is exactly why randomization
is so powerful.

> **Q4 — Sample answer:** *"One batch = diseased, another = control, so batch can act as
> the predictor instead of biology. Not separable. Both batches should include
> healthy and disease samples."* — **✔ Excellent.** You named the confounding and
the fix (balance conditions across batches). Statistically, the design matrix
becomes (near-)singular; you cannot tell biology from batch.

> **Q5 — Sample answer:** *"The 3 biological replicates matter most. Technical replicates
> (30) show measurement reproducibility, not the effect."* — **✔ Exactly right.**
Biological replicates estimate population variability — what conclusions depend on.

**Takeaway.** One phrase to upgrade: randomization makes *treatment
assignment independent of confounders* — that's the precise mechanism, and it's why
it handles confounders you never even measured. Everything else here is exactly how
a statistician reasons about design.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Design first** | The comparison you design determines what you can conclude. |
| **Experimental unit** | The smallest independently treated/sampled unit — count these, not measurements. |
| **Replication** | Biological replicates estimate variation; technical replicates estimate measurement error. |
| **Blocking** | Apply all treatments within each nuisance group to remove its variability. |
| **Randomization** | Makes treatment independent of *all* confounders, even unmeasured ones. |
| **Blinding** | Removes unconscious measurement bias. |
| **Power** | $1-\beta$; driven by sample size, effect size, noise, and α. |

**Traps to remember:** depth ≠ replication · bad design can't be fixed in analysis ·
randomization balances unknown confounders · big $n$ makes trivial effects
significant; small $n$ misses real ones.

> **Next up:** the replication distinction that underlies all of design — and the
> source of countless inflated *n*'s: [Chapter 31 — Biological vs. Technical
> Replicates](31-replicates.md).

---

[← Chapter 29](29-batch-effects.md) · [Table of Contents](../README.md) · [Next: Chapter 31 — Biological vs. Technical Replicates →](31-replicates.md)
