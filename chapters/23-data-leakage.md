# Chapter 23 — Data Leakage

> **Part VI — Machine Learning Statistics**
> [← Chapter 22](22-cross-validation.md) · [Table of Contents](../README.md) · [Next: Chapter 24 — Evaluating Classifiers →](24-classifier-evaluation.md)

---

Data leakage is the silent killer of machine learning — the reason many
impressive published models fail when someone else runs them. It's where
good-looking models collapse under scrutiny, and where reviewers become
ruthless. Critically, it is **not** fixed by cross-validation
([Chapter 22](22-cross-validation.md)); it has to be designed out from the start.

---

## 🎯 The Big Picture

**Data leakage** happens when information from the test set sneaks into the
training process, producing **fake performance inflation**:

> The model is secretly "studying for the exam" with the answer key. Test
> performance looks brilliant; real-world performance is poor.

The whole point of a held-out test set is to simulate *unseen* data. Leakage
quietly makes the test set *seen* — and every metric computed on it becomes a
fiction.

---

## 🧠 Core Intuition

### The classic genomics example

You have reads from two genomes:

```
Genome A → reads 1…1000
Genome B → reads 1…1000
```

If you **randomly split the reads**, training gets *some* of Genome A's reads and
the test set gets *others from the same Genome A.* The model memorizes Genome A's
signature and recognizes it at test time:

> **Result:** inflated accuracy in the paper, failure on genuinely new genomes.

The fix is to split by **biological unit, not by individual reads** — by genome,
patient, sample, or sequencing batch.

### The three flavors of leakage

| Type | What happens | Example |
|---|---|---|
| **Sample leakage** | The same entity appears in train *and* test | reads/measurements from one patient or genome on both sides |
| **Feature leakage** | A feature secretly encodes the answer | using a post-diagnosis value to "predict" diagnosis; using the future to predict the past |
| **Preprocessing leakage** | A transform is fit on the *whole* dataset before splitting | normalizing or selecting features using test-set statistics |

### The correct pipeline order

Leakage is mostly an *ordering* problem. The safe sequence:

```mermaid
flowchart LR
    A["1 - Split data<br/>(by biological unit)"] --> B["2 - Fit preprocessing<br/>on TRAIN only"]
    B --> C["3 - Apply that transform<br/>to the TEST set"]
    C --> D["4 - Train model"]
    D --> E["5 - Evaluate on test"]
    style A fill:#eef3ff,stroke:#5577cc
    style E fill:#eafbea,stroke:#33aa55
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
1. Split data (by biological unit)
2. Fit preprocessing on TRAIN only
3. Apply that transform to the TEST set
4. Train model
5. Evaluate on test
```

</details>

> **The rule that prevents most leakage:** *split first, then preprocess — fit
> every transform (scaling, normalization, feature selection, imputation) on the
> training data only, then apply it to the test set.* Compute even one summary
> statistic on the full dataset and the test set is no longer unseen.

---

## ⚠️ Common Misconceptions

- **"Cross-validation prevents leakage."** No — CV over a leaky split repeats the
  leak in every fold ([Chapter 22](22-cross-validation.md)).
- **"Normalizing the whole dataset first is just tidy preprocessing."** It's
  leakage: test-set statistics influence the training pipeline.
- **"A random split is the fair, unbiased default."** For structured biological
  data, a *random read-level* split is the most common leakage source.
- **"High accuracy means no leakage."** Suspiciously high accuracy is often the
  *signature* of leakage.

---

## 🧬 Scientific Applications

- **Metagenomic classifiers:** randomly splitting reads makes the model learn
  **sample-specific sequencing noise**; split by sample or run instead.
- **Duplicate / near-duplicate samples:** the same specimen sequenced twice, or
  technical replicates, landing in train and test — a subtle sample leak.
- **Batch effects as leakage's cousin:** if batch correlates with the label and
  isn't handled, the model can learn the *batch* rather than the biology
  ([Chapter 29](29-batch-effects.md)).
- **The reviewer's red flags:** no mention of leakage control, random splits of
  biological replicates, preprocessing before splitting, and no external
  validation — any one warrants rejection.

---

## 🔎 The Reviewer's Perspective

A reviewer's leakage checklist:

1. **How was splitting done** — and are biological replicates separated?
2. Any **preprocessing leakage** (transforms fit before the split)?
3. **CV or external validation** — and is the external set truly independent?
4. Could any **feature encode the outcome** through the back door?

External validation (train on study A, test on study B) is the strongest defense,
because an independent dataset cannot share leaked information.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "We standardized all features across the full dataset, then
> split 80/20 and achieved 97% accuracy."

> **Evaluation:** "Preprocessing leakage. Standardizing across the *full* dataset
> uses test-set statistics during training, so the 80/20 test set is no longer
> unseen and 97% is inflated. The correct order is split → fit the scaler on
> train → apply to test. The result should be recomputed with leakage removed."

The evaluator inspects the **pipeline order** and the **splitting unit**, not just
the headline metric.

---

## ✅ Check Your Understanding

**Q1.** Why is a random split of reads dangerous in genomics?

**Q2.** What is the correct unit of splitting in metagenomics?

**Q3.** Why must preprocessing (scaling, normalization, feature selection) be done
*after* splitting?

**Q4.** Name the three main types of leakage.

---

## 📝 Sample Answers & Assessment

Try each question yourself first, then compare with these model answers and the notes on what earns full marks.

**Q1 — Sample answer.** Because reads from the same biological source (genome/sample)
end up in both train and test. The model memorizes sample-specific signatures and
effectively "sees" test information during training, **overestimating
performance.**

**Q2 — Sample answer.** A **biological unit** — sample, patient, sequencing run, or
genome (task-dependent) — **not individual reads.** This keeps any single source
entirely on one side of the split.

**Q3 — Sample answer.** Because fitting scaling, normalization, or feature selection on
the **full dataset** uses test-set information, contaminating the test set so it's
no longer "unseen." Fit transforms on **train only**, then apply to test.

**Q4 — Sample answer.** **Sample leakage** (same entity in train and test),
**feature leakage** (a feature encodes the answer, e.g., using future information),
and **preprocessing leakage** (transforms fit before the split).

**Takeaway.** Leakage is the great humbler of ML: it makes wrong models look
perfect. The durable habit is mechanical — **split first (by biological unit),
preprocess second (on train only), and prefer an independent external test set.**
When a result looks too good, suspect leakage before celebrating.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Data leakage** | Test information bleeds into training → fake high performance. |
| **Sample leakage** | Same entity (genome/patient) on both sides of the split. |
| **Feature leakage** | A feature secretly encodes the outcome (e.g., the future). |
| **Preprocessing leakage** | Transforms fit on the whole dataset before splitting. |
| **Correct order** | Split → fit preprocessing on train → apply to test → train → evaluate. |
| **Best defense** | Split by biological unit + external validation. |

**Traps to remember:** CV doesn't fix leakage · normalize after splitting, on train
only · random read-level splits leak · suspiciously high accuracy ≈ leakage until
proven otherwise.

> **Next up:** once a model is honestly validated, how do we *measure* it — and why
> can a "98% AUC" model still be useless? [Chapter 24 — Evaluating Classifiers
> (ROC, PR, Thresholds, F1)](24-classifier-evaluation.md).

---

[← Chapter 22](22-cross-validation.md) · [Table of Contents](../README.md) · [Next: Chapter 24 — Evaluating Classifiers →](24-classifier-evaluation.md)
