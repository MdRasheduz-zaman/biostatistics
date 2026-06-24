# Chapter 33 — Hierarchical & Nested Designs (Mixed Models)

> **Part VIII — Experimental Design**
> [← Chapter 32](32-pseudoreplication.md) · [Table of Contents](../README.md) · [Next: Chapter 34 — Causation vs. Prediction →](34-causation-vs-prediction.md)

---

Pseudoreplication ([Chapter 32](32-pseudoreplication.md)) is the *disease*;
hierarchical (mixed) models are the *cure*. Most biological data have **structure**
— mosquitoes in pools, students in schools, repeated measures in patients, animals
in families, reads in genomes. Ignoring that structure produces wrong *p*-values
and false discoveries. Mixed models represent the structure explicitly. They are
central to breeding, GWAS, RNA-seq, metagenomics, and longitudinal studies.

---

## 🎯 The Big Picture

Ordinary regression makes one fatal assumption for biology:

$$\text{Cov}(\epsilon_i, \epsilon_j) = 0 \quad\text{— every observation is independent.}$$

But biology is full of **clustering**: 10 schools × 100 students is *not* 1,000
independent students (they share teachers, curriculum, environment); 5 pools × 20
mosquitoes is *not* 100 independent mosquitoes (they share collection, handling,
storage). When observations cluster, ordinary regression gives **wrong *p*-values,
wrong confidence intervals, and inflated false discoveries.**

---

## 🧠 Core Intuition

### "Nested" means levels within levels

A variable is **nested** inside another when each lower unit belongs to exactly one
higher unit:

```
Mosquitoes  inside  Pools  inside  Time points
Reads       inside  Samples inside  Sequencing batches
Students    inside  Schools
```

Units within the same cluster are **more similar to each other** than to units in
other clusters — so they carry *partly redundant* information.

### Two sources of variability

The key idea: variation lives at **multiple levels.** For viral abundance:

| Level | Example | Question it speaks to |
|---|---|---|
| **Between pools** | Pool1 = 5%, Pool2 = 25%, Pool3 = 40% | how much do pools differ? |
| **Within pools** | mosquito1 = 10%, mosquito2 = 12%, mosquito3 = 14% | how much do individuals differ? |

If all 20 mosquitoes in Pool 1 carry Virus A, you did *not* discover it 20 times —
you mostly learned **"Pool 1 carries Virus A."** Counting each mosquito as
independent overstates the evidence twentyfold.

### Fixed vs. random effects — the heart of mixed models

```mermaid
flowchart LR
    Y["Abundance ~ Treatment + (Pool)"] --> F["Treatment = FIXED effect<br/>(we want its specific value)"]
    Y --> R["Pool = RANDOM effect<br/>(we model the variance,<br/>not each pool's identity)"]
    style F fill:#eef3ff,stroke:#5577cc
    style R fill:#eafbea,stroke:#33aa55
```

| | **Fixed effect** | **Random effect** |
|---|---|---|
| What it is | a factor whose specific effect you want to estimate | a source of variability you must account for but don't care about individually |
| Examples | disease status, treatment, sex | patient, farm, family, batch, cage, school |
| The question | "How much does treatment change abundance?" | "How much do farms differ?" — *not* "what is Farm #37's effect?" |

Instead of estimating each cluster separately, the model assumes cluster effects
follow a distribution (e.g., $\text{farm effects} \sim \text{Normal}$) and
estimates their **variance** — far more efficient, and it prevents
pseudoreplication automatically.

> **One-line intuition:** ordinary regression says *"every observation is equally
> independent"*; a mixed model says *"observations belong to groups, and groups
> matter."*

---

## 🔬 Worked Examples across fields

- **Breeding:** `Yield ~ Feed + Breed + (Animal)`. Feed and breed are *fixed* (you
  want their effects); Animal is *random* — you don't care about Animal #37, you
  care about genetic variability among animals. (This is the logic behind
  estimating breeding values / heritability.)
- **GWAS & population structure:** people of shared ancestry are genetically
  similar. Without correction, a SNP can look disease-associated merely because
  **ancestry** drives both allele frequency and disease rate (confounding,
  [Chapter 35](35-dags-simpsons.md)). Linear **mixed models** with a kinship matrix
  fix this — the reason tools like EMMAX, GEMMA, and GCTA exist.
- **Repeated measures:** `Viral_Load ~ Treatment + (Patient)`. Monthly samples from
  one patient are correlated; the patient-specific baseline is modeled as a random
  effect, preventing pseudoreplication.

### A metagenomics ML connection — why read classification is hierarchical

This course's learner studies read classification (e.g., Kraken2): a read is drawn
from some region of *some* genome (possibly the host), and we assign it to a
taxon. Two statistical ideas from this book converge here:

- **It's a Bayesian assignment** ([Chapter 7](07-bayesian-thinking.md)): a read's
  *k*-mers give evidence; combined with a **prior** (which taxa are plausibly
  present), we get a posterior over taxa. A "Virus X" call for a *rare* taxon needs
  the same base-rate caution as a rare-disease test.
- **It's inherently hierarchical** because organisms share **homology**: taxa nest
  into a tree (strain ⊂ species ⊂ genus ⊂ family…). A read may be confidently
  placed at the *genus* level but ambiguous at *species* — which is exactly why
  Kraken2 assigns reads to the **lowest common ancestor** when evidence is shared
  across relatives. Treating each read as an independent, flat classification
  ignores both the tree structure *and* the fact that reads from one genome are
  correlated (pseudoreplication again). The honest model is hierarchical:
  *reads within genomes within taxa.*

---

## ⚠️ Common Misconceptions

- **"10 schools × 100 students = 1,000 independent observations."** No — students
  cluster within schools; effective information is much less.
- **"A big dataset has lots of independent information."** Not if it's highly
  structured. *Structure*, not size, determines effective sample size.
- **"Random effect = random noise."** A random effect is a *modeled* source of
  grouped variability (with its own variance), not unstructured error.
- **"Mixed models are optional sophistication."** For clustered data they're often
  the *only* way to get valid *p*-values.

---

## 🧬 Scientific Applications

- **Breeding/quantitative genetics:** animal models and BLUP are mixed models;
  heritability *is* a ratio of variance components.
- **GWAS:** mixed models control population structure and relatedness.
- **Microbiome/metagenomics:** samples within subjects/farms/time points →
  random effects for the grouping.
- **Longitudinal clinical studies:** repeated measures per patient → patient as a
  random effect.

---

## 🔎 The Reviewer's Perspective

Whenever a reviewer sees clustered or repeated data analyzed with ordinary
regression, they ask: *were the levels modeled?* Hallmarks that demand a mixed
model — repeated measurements, family/pedigree structure, breeding populations,
farms, hospitals, sequencing batches, longitudinal sampling, GWAS. The reflex
question is simply: **"Do I need a mixed model here?"** — and in structured
biology, the answer is usually yes.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "We pooled all cells from all mice and fit a single regression,
> giving $n = 1{,}500$ cells and a highly significant treatment effect."

> **Evaluation:** "Cells are nested within mice; pooling them treats correlated
> observations as independent (pseudoreplication), invalidating the standard errors
> and *p*-value. The correct analysis models mouse as a random effect — `outcome ~
> treatment + (1|mouse)` — so inference reflects the ~handful of mice, not 1,500
> cells."

The evaluator checks whether the analysis respects the **levels** in the data.

---

## ✅ Check Your Understanding

**Hierarchical structure.**
**Q1.** What does "nested" mean in a dataset?
**Q2.** Are reads nested inside samples, or samples nested inside reads?
**Q3.** Why might mosquitoes from the same pool be more similar than mosquitoes from
different pools?
**Q4.** 10 pools × 100 mosquitoes — do you automatically have 1,000 independent
observations? Why or why not?

**Mixed models.**
**Q5.** Would "farm" more naturally be a fixed or a random effect? Why?
**Q6.** In a GWAS, why can population structure create false SNP associations?
**Q7.** In `GeneExpression ~ Disease + (Batch)`, identify the fixed and random
effects.

---

## 📝 Sample Answers & Assessment

> **Q1 — Learner:** *"Structure within a dataset — like a nested loop in
> programming. E.g., samples within a batch; the same batch causes similarity."* —
> **✔ Correct.** The nested-loop analogy is apt.

> **Q2 — Learner:** *"Reads are nested inside samples."* — **✔ Correct.**

> **Q3 — Learner:** *"Hatching/rearing environment, handling, family condition,
> transfer, infection, etc. make mosquitoes of the same pool more similar."* — **✔
> Correct.** Shared collection/environment induces within-pool correlation.

> **Q4 — Learner:** *"No. Mosquitoes inside a pool are more similar than between
> pools. Pools have an effect, which isn't biological here."* — **✔ Correct.** Pool
is a (non-biological-question) grouping factor → random effect; the 1,000 are not
independent.

> **Q5 — Learner:** *"Farm is more naturally a random effect, because most research
> questions are about treatment/temperature/species, etc. Farm can be fixed if we
> specifically want to estimate the farm's own effect."* — **✔ Excellent.** Exactly
the statistician's test: *do I care about these specific farms, or are they
representatives of a larger population of farms?* Representatives → random;
specific → fixed.

> **Q6 — Learner:** *"Because it falsely increases sample size, which can show small
> p-values, more power, more false discovery."*

**Assessment — partially correct; important fix.** That explanation describes
**pseudoreplication**, not population structure. The population-structure problem is
**confounding**: if Population A is mostly healthy *and* mostly allele A, while
Population B is mostly diseased *and* mostly allele B, then allele B looks
associated with disease — but **ancestry caused both.** It's a confounder, not an
inflated $n$. (This is why early human GWAS produced false hits before ancestry
correction became standard.)

> **Q7 — Learner:** *"Disease is the fixed effect; batch is the random effect, since
> we want gene expression by disease status, and batch is a technical confounder
> from sample prep — not biological."* — **✔ Excellent.** And recognizing batch as
*technical rather than biological* is precisely the point — many RNA-seq analyses
spend more effort removing batch than testing biology.

**Examiner's note.** The one distinction to lock in: **pseudoreplication inflates
$n$; population structure is *confounding*.** They both break ordinary regression and
both are handled by mixed models (random effects for clustering, kinship matrices
for ancestry), but the *mechanism* differs — and a reviewer will expect you to name
the right one. Your fixed-vs-random instincts are otherwise exactly on target.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Nested / hierarchical data** | Units cluster within higher units (reads in samples in batches). |
| **Within vs. between variation** | Variability lives at multiple levels. |
| **Fixed effect** | A factor whose specific effect you want to estimate. |
| **Random effect** | A grouping whose *variance* you model (patient, farm, batch). |
| **Mixed model** | Combines both; gives valid inference for clustered data. |
| **GWAS / breeding** | Kinship/ancestry and animal effects are random effects. |
| **Read classification** | Bayesian *and* hierarchical (homology → taxonomic tree). |

**Traps to remember:** clustered data break ordinary regression · random effect ≠
random noise · pseudoreplication (inflated $n$) ≠ population structure (confounding)
· structure, not size, sets effective sample size.

> **End of Part VIII.** You can now design experiments and model their structure
> honestly. Next, the deepest distinction in all of data analysis: predicting *what
> will happen* versus understanding *what causes it* — [Chapter 34 — Causation vs.
> Prediction](34-causation-vs-prediction.md).

---

[← Chapter 32](32-pseudoreplication.md) · [Table of Contents](../README.md) · [Next: Chapter 34 — Causation vs. Prediction →](34-causation-vs-prediction.md)
