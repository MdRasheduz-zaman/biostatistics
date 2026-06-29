# Chapter 24 — Evaluating Classifiers (ROC, PR, Thresholds, F1)

> **Part VI — Machine Learning Statistics**
> [← Chapter 23](23-data-leakage.md) · [Table of Contents](../README.md) · [Next: Chapter 25 — Calibration & Uncertainty →](25-calibration.md)

---

This is where classification models stop being "accuracy numbers" and become
**decision systems under uncertainty.** Understanding the confusion matrix,
thresholds, ROC, precision–recall, and F1 — and *when each metric lies* — puts you
ahead of most applied bioinformatics practitioners. It's also the chapter that
explains why a "98% AUC" model can be worthless.

---

<details>
<summary>🧬 <b>Biology primer</b> — what a pathogen classifier actually does (new to the biology? expand this)</summary>

- **Metagenomic / diagnostic classifier.** Software (or a model) that takes a sequencing **read** — a short DNA/RNA string — and decides *which organism it came from*: human, a known virus, bacteria, or "unknown."
- **Positive vs. negative.** Here "positive" usually means "this read (or sample) contains pathogen X." A **false positive** = calling a pathogen that isn't there (often contamination); a **false negative** = missing a pathogen that is.
- **Class imbalance is the norm.** In a real sample, the vast majority of reads are host or harmless; true pathogen reads can be 1 in a million. That rarity is why plain "accuracy" is misleading and why precision/recall matter.
- **Why the cost is asymmetric.** Missing a real pathogen (clinical danger) and raising a false alarm (wasted follow-up, unnecessary treatment) carry very different costs — which is what choosing a threshold is really about.

</details>

---

## 🎯 The Big Picture

A classifier doesn't really output "Yes/No." It outputs a **probability**, and
*you* choose a **threshold** to convert it into a decision:

| Read | P(virus) |
|---|:---:|
| r1 | 0.95 |
| r2 | 0.60 |
| r3 | 0.40 |
| r4 | 0.10 |

At threshold 0.5, r1 and r2 are positive. At 0.3, r3 joins them — more true
positives caught, but more false positives too. **The threshold is a hidden
control knob**, and almost every classification trade-off flows from it.

---

## 🧠 Core Intuition

### The confusion matrix — source of all metrics

|  | Predicted + | Predicted − |
|---|:---:|:---:|
| **Actual +** | TP | FN |
| **Actual −** | FP | TN |

Every metric below is just a different ratio pulled from these four cells.

| Metric | Formula | Plain meaning |
|---|---|---|
| **Sensitivity / Recall / TPR** | $\dfrac{TP}{TP+FN}$ | Of real positives, how many did I catch? |
| **Specificity** | $\dfrac{TN}{TN+FP}$ | Of real negatives, how many did I clear? |
| **Precision (PPV)** | $\dfrac{TP}{TP+FP}$ | Of my positive *calls*, how many are right? |
| **FPR** | $\dfrac{FP}{FP+TN}$ | Of real negatives, how many did I falsely flag? |
| **F1** | $\dfrac{2 \cdot P \cdot R}{P + R}$ | Harmonic mean of precision & recall |

### ROC and AUC

The **ROC curve** plots TPR vs. FPR as the threshold sweeps from strict to loose.
The **AUC** (area under it) summarizes the curve:

| AUC | Meaning |
|:---:|---|
| 1.0 | perfect classifier |
| 0.5 | random guessing (the diagonal) |
| < 0.5 | worse than random |

```
TPR ▲
  1 │         ╱▔▔▔● perfect (top-left)
    │      ╱▔
    │   ╱▔        ← good classifier bows toward top-left
    │ ╱     ╱ ╱ ╱  diagonal = random
  0 │╱ ╱ ╱ ╱
    └─────────────►  FPR
     0           1
```

### Why ROC-AUC can lie on imbalanced data

> **The critical caveat.** With 99.9% healthy and 0.1% infected, a model that
> *always predicts "healthy"* has a tiny FPR and a flattering ROC-AUC — yet it is
> **useless** for the rare class. FPR has the enormous **TN count in its
> denominator**, so it stays artificially small even amid many false positives.

### Precision–Recall — the rare-class metric

The **PR curve** focuses on the **positive (rare) class** and ignores the easy
negatives. It exposes exactly what ROC hides. The killer example:

| Quantity | Value |
|---|:---:|
| True virus reads | 100 |
| Predicted virus reads | 1000 |
| Correct predictions | 80 |

$$\text{Precision} = \frac{80}{1000} = 0.08$$

Even with high recall (80 of 100 caught), **precision is terrible** — most positive
calls are wrong. ROC-AUC could still look great here; PR tells the truth.

| Dataset | Preferred metric |
|---|---|
| Balanced | ROC-AUC |
| **Imbalanced** (rare positives) | **PR-AUC** |

### The threshold is a decision, not a default

The 0.5 threshold is almost always wrong for real systems. Choose it by the
**cost of errors**:

| Setting | Costlier error | Threshold |
|---|---|---|
| Disease screening | missing disease (FN) | **lower** (favor recall) |
| Metagenomic pathogen calls | false detection (FP) | **higher** (favor precision) |

High threshold → fewer positives → high precision, low recall. Low threshold → the
reverse. There is no free lunch — only a choice matched to consequences.

---

## ⚠️ Common Misconceptions

- **"Accuracy is the headline metric."** On imbalanced data, "always predict the
  majority" scores high accuracy and high AUC while being useless. Always check
  precision/recall for the rare class.
- **"A high AUC means a good model."** ROC-AUC can hide catastrophic precision —
  the 0.98-AUC / 0.10-precision case below.
- **"0.5 is the natural threshold."** It's arbitrary; tune it to error costs.
- **"Precision and recall move together."** They trade off via the threshold —
  raising one usually lowers the other (F1 balances them).

---

## 🧬 Scientific Applications

- **Metagenomic pathogen detection:** rare positives → **PR-AUC** and precision
  matter most; a flood of false virus calls poisons downstream analysis. Threshold
  choice directly controls false pathogen calls and publication validity.
- **Kraken2 / classifier benchmarking:** report confusion-matrix-derived metrics
  and validate against ground truth (BLAST, curated references), not a single AUC.
- **Clinical screening vs. confirmation:** screening favors recall (catch
  everyone); confirmation favors precision (don't alarm the healthy) — two
  thresholds for two jobs.

---

## 🔎 The Reviewer's Perspective

Seeing ROC/PR curves, the reviewer asks:

1. Is the dataset **imbalanced**? If so, **why ROC instead of PR**?
2. What **threshold** is actually used in practice?
3. Is the **AUC hiding poor precision**?
4. Are results **validated externally** (BLAST, ground truth)?

A single AUC with no precision/recall, no threshold, and no external check is an
incomplete evaluation.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The model achieved ROC-AUC = 0.98, so it is an excellent
> pathogen detector."

> **Evaluation:** "On an imbalanced detection task, ROC-AUC is misleading. If
> precision is, say, 0.10, then 90% of positive calls are false — useless despite
> the 0.98 AUC, because FPR's huge TN denominator masks the false positives. The
> answer should report **PR-AUC, precision, and recall** at the operating
> threshold, and validate against ground truth."

This is the chapter's signature exercise: **ROC-AUC = 0.98 with precision = 0.10 is
a *bad* model** for rare-event detection. The evaluator refuses to be dazzled by a
single number.

---

## ✅ Check Your Understanding

**Q1.** If you increase the threshold, what happens to precision and recall?

**Q2.** Why is ROC-AUC misleading on imbalanced datasets?

**Q3.** In pathogen detection, which is usually more important — precision or
recall? Why?

**Q4.** What does a PR curve emphasize that ROC does not?

**Q5.** A model has ROC-AUC = 0.98 but precision = 0.10. Is it a good model?

---

## 📝 Sample Answers & Assessment

Try each question yourself first, then compare with these model answers and the notes on what earns full marks.

**Q1 — Sample answer.** **Precision increases, recall decreases.** A higher bar means
fewer positive calls → fewer false positives (precision↑) but more missed true
positives (recall↓).

**Q2 — Sample answer.** Because **FPR has the (huge) TN count in its denominator.** With
a massive negative class, FPR stays tiny even with many false positives, so ROC-AUC
looks good while the model fails on the rare positive class.

**Q3 — Sample answer.** Usually **recall** — missing a real pathogen (FN) can be
clinically or biologically critical. But it depends on the **cost of error**: in
contamination-heavy pipelines, precision may be prioritized to avoid false
detections. Biology's default leans recall-first for detection.

**Q4 — Sample answer.** PR emphasizes performance on the **positive (rare) class**:
"when I predict positive, am I right?" and "am I missing true positives?" ROC mixes
performance over the (often dominant) negatives, masking poor positive-class
behavior.

**Q5 — Sample answer.** **No.** Precision 0.10 means 90% of positive calls are wrong —
the model floods you with false positives. The 0.98 ROC-AUC is inflated by the easy
negatives; for rare-event detection this is a **poor** model. PR-AUC and precision
would have revealed it.

**Takeaway.** The single most valuable instinct from this chapter:
**translate every headline metric back to the confusion matrix and the rare
class.** A 0.98 AUC that hides 0.10 precision is the canonical trap — and catching
it is exactly what separates a real evaluator from a metric-quoter.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Confusion matrix** | TP/FP/FN/TN — the source of every metric. |
| **Threshold** | A tunable knob set by error costs, not fixed at 0.5. |
| **ROC / AUC** | TPR vs. FPR; AUC 1 = perfect, 0.5 = random. |
| **ROC's blind spot** | FPR's TN denominator hides false positives on imbalanced data. |
| **Precision–Recall** | Focuses on the rare positive class; use PR-AUC when imbalanced. |
| **F1** | Harmonic mean of precision and recall. |

**Traps to remember:** accuracy lies on imbalanced data · high AUC can hide awful
precision · 0.5 is not sacred · for rare-event detection, look at PR/precision and
validate against ground truth.

> **Next up:** even a *correct* prediction can have an *untrustworthy* probability.
> Meet calibration — and the honest quantification of uncertainty:
> [Chapter 25 — Calibration & Uncertainty Quantification](25-calibration.md).

---

[← Chapter 23](23-data-leakage.md) · [Table of Contents](../README.md) · [Next: Chapter 25 — Calibration & Uncertainty →](25-calibration.md)
