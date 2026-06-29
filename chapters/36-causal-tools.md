# Chapter 36 — Causal Inference Tools & Population Structure

> **Part IX — Causal Inference**
> [← Chapter 35](35-dags-simpsons.md) · [Table of Contents](../README.md) · [Next: Chapter 37 — Evidence Hierarchies →](37-evidence-hierarchies.md)

---

We've established the goal (causation, [Chapter 34](34-causation-vs-prediction.md))
and the obstacle (confounding, [Chapter 35](35-dags-simpsons.md)). This chapter is
the **toolkit**: the concrete strategies scientists use to extract causal claims
from data — randomization, matching, regression adjustment, and instrumental
variables — plus the genomics-specific menace of **population structure**, which
mixed models and these tools were built to tame.

---

## 🎯 The Big Picture

> Correlation tells you **prediction**. Causation tells you **intervention**.

In biology, prediction is easy and causation is the real science. The tools below
are graded ways to approximate the ideal experiment — *"what would happen if we
forced $X$?"* — when a true forced intervention isn't always possible.

---

## 🧠 Core Intuition — the causal toolkit

```mermaid
flowchart TD
    G["Goal: estimate the causal effect of X on Y"] --> A["A - Randomized experiment<br/>(gold standard)"]
    G --> B["B - Matching / stratification<br/>(compare like with like)"]
    G --> C["C - Regression adjustment<br/>(control confounders in the model)"]
    G --> D["D - Instrumental variables<br/>(borrow natural randomization)"]
    style A fill:#eafbea,stroke:#33aa55
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Goal: estimate the causal effect of X on Y
├─ A. Randomized experiment        (gold standard)
├─ B. Matching / stratification    (compare like with like)
├─ C. Regression adjustment        (control confounders in the model)
└─ D. Instrumental variables       (borrow natural randomization)
```

</details>

### (A) Randomized experiments — the gold standard

Clinical trials, gene-knockout experiments. Random assignment makes treatment
**independent of all confounders** (measured *and* unmeasured), so a difference in
$Y$ is attributable to $X$ ([Chapter 30](30-experimental-design.md)). When you can
randomize, you should.

### (B) Matching / stratification

Compare *similar* individuals — match on age, sex, batch — so the groups differ
mainly in the exposure of interest. This is the design-stage answer to confounding,
closely related to **blocking** and to the stratified analyses that defeat Simpson's
Paradox ([Chapter 35](35-dags-simpsons.md)).

### (C) Regression adjustment

Put confounders into the model as covariates so their effect is "held constant."
Powerful, but only as good as your DAG: **adjusting for a mediator or collider
introduces bias** ([Chapter 35](35-dags-simpsons.md)). You must adjust for
confounders and *leave alone* variables on the causal path.

### (D) Instrumental variables — borrowed randomization

When you can't randomize, find a variable that influences $X$ but affects $Y$
*only through* $X$, and isn't tied to confounders — a "natural experiment." The
flagship genomics example is **Mendelian randomization**: genetic variants are
randomly assorted at conception (nature's coin flip), so using a SNP as an
instrument for an exposure (e.g., LDL cholesterol) can estimate its causal effect
on disease while sidestepping lifestyle confounders.

### Population structure — the genomics confounder

A huge application. People of shared ancestry are genetically similar, so a SNP can
look disease-associated merely because **ancestry** drives both allele frequency
and disease rate:

```
Population A: mostly healthy, mostly allele A
Population B: mostly diseased, mostly allele B
  → "allele B ↔ disease"  — but ANCESTRY caused both (confounding)
```

This produced false hits in early human GWAS. The fixes: **adjust for population
structure** (principal components of genotype), or use **linear mixed models** with
a kinship matrix ([Chapter 33](33-hierarchical-mixed-models.md)) — the reason tools
like EMMAX, GEMMA, and GCTA exist. The same logic recurs in a causal genomics
pipeline: use a SNP as an instrument, control for batch, adjust for ancestry — or
report false "biomarkers" instead of causal genes.

---

## ⚠️ Common Misconceptions

- **"Regression adjustment fixes any confounder."** Only if you adjust for the
  *right* variables; adjusting for mediators/colliders makes it worse.
- **"A strong marker association is causal."** It may ride on **linkage
  disequilibrium** (hitchhiking) — selecting it fails once recombination breaks the
  linkage.
- **"GWAS hits are causal SNPs."** Often they tag a causal locus via LD; fine-mapping
  and functional work are needed to find the driver.
- **"Observational data can't yield causal claims."** They can — with instruments,
  careful adjustment, and the right design — just never *automatically*.

---

## 🧬 Scientific Applications

- **Mendelian randomization:** SNPs as instruments to test whether a biomarker
  *causes* disease — a workhorse of modern epidemiology.
- **GWAS:** PCA/mixed-model correction for ancestry is mandatory to avoid spurious
  associations.
- **Breeding:** marker-assisted selection can fail when the marker is merely in LD
  with the causal locus (hitchhiking), not causal itself.
- **Microbiome causation:** gnotobiotic/colonization experiments are the
  randomized-intervention answer to "does this microbe *cause* the phenotype?"

---

## 🔎 The Reviewer's Perspective

For any causal claim from observational data, the reviewer asks: *Which tool earns
this claim?* Was there randomization; if not, a valid instrument; were confounders
(including **population structure**) adjusted *correctly* (no mediators/colliders);
and is a marker association possibly just **LD hitchhiking**? A causal verb
("drives," "causes," "improves") with none of these is unsupported.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The GWAS found SNP rs123 significantly associated with the
> disease, identifying it as a causal variant."

> **Evaluation:** "Two issues. (1) Association ≠ causation: rs123 may merely tag the
> causal locus via linkage disequilibrium; fine-mapping is needed. (2) The claim
> doesn't mention controlling for **population structure**, a classic confounder
> that produces spurious GWAS hits. 'Associated' is supported; 'causal variant' is
> not, as stated."

The evaluator distinguishes *associated* from *causal* and checks for ancestry
control and LD.

---

## ✅ Check Your Understanding

**Q1.** In a microbiome study, what is a possible confounder if "diet type
correlates with gut bacteria composition"?

**Q2.** Why is $P(Y \mid X)$ insufficient for deciding whether a gene is causal for a
disease?

**Q3.** Give a genomics example where controlling for a variable can *introduce*
bias instead of removing it.

**Q4.** What makes randomized experiments fundamentally different from observational
studies?

**Q5.** In a breeding program, why might a marker strongly associated with yield
still fail to improve yield when selected?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"Sample pool could be a confounder."*

**Assessment.** The textbook answers are biological/host
confounders — **age, sex, antibiotic use, host genetics, geography, health status** —
since these affect *both* diet and microbiome. That said, the "sample pool" answer
isn't wrong: if it means different studies, hospitals, or sequencing runs, it acts
as a **batch-effect confounder** too ([Chapter 29](29-batch-effects.md)).

> **Q2 — Sample answer:** *"It's for prediction. Causation is $P(Y \mid do(X))$ — we
> intervene to change X and see what happens to Y."* — **✔ Excellent.** Exactly the
observation-vs-intervention distinction. Many biomarker papers stop at $P(Y\mid X)$
and quietly claim causation.

**Q3 — Sample answer (one of the hardest ideas).** **Over-adjustment / collider
bias.** With `Mutation → Drug Response → Survival`, controlling for *Drug Response*
while studying `Mutation → Survival` **blocks part of the real causal pathway** — you
erase the effect you're trying to measure. Adjusting for a mediator (or a collider)
*adds* bias. The DAG tells you which variables to leave alone
([Chapter 35](35-dags-simpsons.md)).

> **Q4 — Sample answer:** *"Confounders are randomly distributed across control and case
> groups, so the random confounder effect is nullified."* — **✔ Very good.** More
precisely: randomization makes **treatment assignment independent of confounders**,
so on average the groups match on known *and* unknown confounders — the basis of the
causal gold standard.

> **Q5 — Sample answer:** *"The marker might be in LD with a functional part and was just
> hitchhiking."* — **✔ Excellent genomics answer.** The marker is linked to the true
causal locus but isn't causal itself; selecting it eventually fails once
recombination breaks the LD. A classic breeding/genomics problem.

**Takeaway.** Two strong genomics instincts here — the do-operator and LD
hitchhiking. The concept worth adding to your toolkit is **over-adjustment /
collider bias** (Q3): more control variables is *not* always safer. Knowing *what
not to adjust for* — mediators and colliders — is what separates a careful causal
analysis from a confidently biased one.

---

## 🧾 Chapter Summary

| Tool | What it does |
|---|---|
| **Randomized experiment** | Gold standard; makes treatment independent of all confounders. |
| **Matching / stratification** | Compare like with like across confounders. |
| **Regression adjustment** | Hold confounders constant — but never adjust for mediators/colliders. |
| **Instrumental variables** | Borrow natural randomization (e.g., Mendelian randomization). |
| **Population-structure control** | PCA / kinship mixed models prevent spurious GWAS hits. |

**Traps to remember:** adjust for confounders, *not* mediators/colliders · marker
association may be LD hitchhiking, not causation · GWAS needs ancestry control ·
"associated" ≠ "causal."

> **End of Part IX.** You can now distinguish prediction from causation, map
> confounding with DAGs, and name the tools that earn a causal claim. Part X steps
> back to the broadest skill of all — judging the *strength* of scientific evidence
> and thinking like a reviewer: [Chapter 37 — Evidence Hierarchies & Scientific
> Confidence](37-evidence-hierarchies.md).

---

[← Chapter 35](35-dags-simpsons.md) · [Table of Contents](../README.md) · [Next: Chapter 37 — Evidence Hierarchies →](37-evidence-hierarchies.md)
