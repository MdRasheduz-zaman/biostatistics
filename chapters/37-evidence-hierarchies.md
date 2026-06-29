# Chapter 37 — Evidence Hierarchies & Scientific Confidence

> **Part X — Scientific Reasoning & the Reviewer's Mind**
> [← Chapter 36](36-causal-tools.md) · [Table of Contents](../README.md) · [Next: Chapter 38 — Scientific Reasoning Failure Modes →](38-failure-modes.md)

---

Part X steps back from specific techniques to the broadest skill of all: judging
**how strong** a piece of evidence is. This is the daily work of reading papers,
reviewing manuscripts, evaluating AI answers, and making scientific decisions. The
central lesson is deceptively simple — *not all evidence is equally convincing* —
and internalizing it changes how you read everything.

---

## 🎯 The Big Picture

Two claims:

- **Person A:** "I saw this happen once."
- **Person B:** "I ran a randomized study with 10,000 subjects."

Should they count equally? Obviously not — yet people unconsciously weight them
the same all the time. Some forms of evidence are *structurally* stronger than
others.

> **A courtroom analogy:** "I have a feeling he did it" and "DNA + video +
> fingerprints + witnesses" are *both* evidence — but they carry wildly different
> weight. Science works the same way.

---

## 🧠 Core Intuition — the evidence pyramid

Strength of evidence generally increases as you climb:

```mermaid
flowchart TD
    M["Meta-analysis<br/>(combine studies statistically)"]
    S["Systematic review<br/>(synthesize all evidence)"]
    R["Randomized controlled trial<br/>(confounding controlled)"]
    O["Observational study<br/>(association, confounding possible)"]
    C["Case report<br/>(hypothesis-generating)"]
    E["Expert opinion<br/>(weakest)"]
    E --> C --> O --> R --> S --> M
    style M fill:#eafbea,stroke:#33aa55
    style E fill:#fde8e8,stroke:#cc5555
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Weakest → strongest (the evidence pyramid, bottom to top):
Expert opinion              (weakest)
Case report                 (hypothesis-generating)
Observational study         (association; confounding possible)
Randomized controlled trial (confounding controlled)
Systematic review           (synthesize all evidence)
Meta-analysis               (combine studies statistically — strongest)
```

</details>

| Level | What it is | Strength |
|---|---|---|
| **Expert opinion** | "Professor Smith thinks X works." | weak — experts can be wrong |
| **Case report** | One patient improved after treatment. | hypothesis-generating, not proof |
| **Observational study** | 1,000 animals; virus associated with disease. | stronger, but confounding possible |
| **RCT** | Random assignment to treatment/control. | strong — confounding controlled |
| **Systematic review** | All relevant studies synthesized. | stronger — the whole landscape |
| **Meta-analysis** | Studies combined statistically. | often the strongest available |

### Why bigger isn't always better

> **Crucial caveat:** the hierarchy is about **design quality**, not just size. A
> study with $n = 100{,}000$ riddled with batch effects, confounding, selection
> bias, or leakage can still mislead. *Large bad studies are still bad studies.*

### Confidence vs. certainty — and the Bayesian connection

Scientists rarely reach 100% certainty. Instead confidence **accumulates** as
evidence stacks up — which is exactly Bayesian updating
([Chapter 7](07-bayesian-thinking.md)) meeting the evidence hierarchy. A
metagenomics example:

```
Kraken2 hit          → low confidence
+ BLAST confirmation → higher
+ assembly support   → higher still
+ independent PCR    → high confidence
```

Each *independent* line of evidence pointing the same way makes alternative
explanations less plausible. The deep reframe:

> **Don't ask "Is this true?" Ask "How strong is the evidence for this claim?"**

That single shift dramatically improves how you evaluate papers and AI reasoning.

---

## ⚠️ Common Misconceptions

- **"A published study proves it."** Publication level and design quality vary
  enormously; locate the claim on the pyramid.
- **"Bigger sample = more trustworthy."** Only if the design is sound; size doesn't
  fix bias ([Chapter 38](38-failure-modes.md)).
- **"Expert says so, therefore true."** Expert opinion is the *base* of the
  pyramid, not the top.
- **"One confirmatory method is enough."** *Independent, convergent* lines of
  evidence are what build real confidence.

---

## 🧬 Scientific Applications

- **Metagenomic virus discovery:** a single classifier hit is weak; orthogonal
  confirmation (BLAST, assembly, PCR, replication across samples) is what earns a
  discovery claim ([Chapter 40](40-ai-evaluator.md)).
- **Clinical decisions:** evidence-based medicine *is* the pyramid — guidelines
  weight RCTs and meta-analyses above case series.
- **Genomics causal claims:** "Gene X causes disease" gains credibility through
  multiple cohorts + functional validation + intervention + replication +
  meta-analysis.

---

## 🔎 The Reviewer's Perspective

A reviewer instinctively asks of any claim: *What level of evidence supports this,
and does the strength of the claim match the strength of the evidence?* A causal
verb backed only by a single observational correlation is over-claiming; a
hedged, well-replicated finding is appropriately calibrated. Mismatch between
claim strength and evidence strength is the most common thing to flag.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Gene X causes disease Y (a 2019 study found a correlation)."

> **Evaluation:** "The evidence cited — a single observational correlation — sits low
> on the evidence hierarchy and does not support a causal claim. Stronger support
> would require multiple cohorts, functional validation, experimental intervention,
> replication, or meta-analysis. The claim's confidence should be downgraded to
> match the evidence."

The evaluator's core move: **match the confidence of the answer to the strength of
its evidence** — the same calibration lesson from [Chapter 25](25-calibration.md).

---

## ✅ Check Your Understanding

**Q1.** Why is a case report useful but insufficient for strong causal claims?

**Q2.** Why are randomized trials generally stronger than observational studies?

**Q3.** A study reports $n = 1{,}000{,}000$. Does that automatically make it
trustworthy? Why or why not?

**Q4.** What is the difference between a systematic review and a meta-analysis?

**Q5.** Kraken2 hit → BLAST confirmation → assembly support → PCR validation. Why
should confidence increase versus Kraken2 alone?

---

## 📝 Sample Answers & Assessment

Try each question yourself first, then compare with these model answers and the notes on what earns full marks.

**Q1 — Sample answer.** A case report has **no control group, no replication**, and
**coincidence/confounding** are possible (spontaneous recovery, measurement error).
It's excellent for *generating* hypotheses, poor for *proving* them.

**Q2 — Sample answer.** **Randomization balances confounders** (measured and unmeasured)
across groups, so a difference is attributable to the treatment. Observational
studies leave confounding on the table ([Chapter 36](36-causal-tools.md)).

**Q3 — Sample answer.** **No.** A large *bad* study is still bad. Confounding, leakage,
batch effects, and selection bias all survive a huge $n$ — you just become more
confident in a possibly wrong answer.

**Q4 — Sample answer.** A **systematic review** collects and critically evaluates *all*
relevant studies; a **meta-analysis** goes further and **statistically combines**
their results into an overall estimate. A meta-analysis is often conducted *within*
a systematic review.

**Q5 — Sample answer.** Because **multiple independent lines of evidence** converge on
the same conclusion. Each method has different failure modes; when BLAST, assembly,
and PCR all agree with the Kraken2 call, alternative explanations (misclassification,
contamination, artifact) become far less plausible — Bayesian updating in action.

**Takeaway.** The mindset to carry into every paper and AI answer: replace
*"Is this true?"* with *"How strong is the evidence, and does the claim's confidence
match it?"* Convergent independent evidence — not any single spectacular result — is
what should move your belief.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Evidence hierarchy** | Expert opinion < case report < observational < RCT < review < meta-analysis. |
| **Design > size** | A large, poorly-designed study can still mislead. |
| **Confidence vs. certainty** | Belief accumulates with evidence; 100% certainty is rare. |
| **Convergence** | Independent lines agreeing strengthen a claim (Bayesian updating). |
| **The reframe** | Ask "how strong is the evidence?", not "is it true?" |

**Traps to remember:** publication ≠ proof · big $n$ doesn't fix bias · expert
opinion is the *base* of the pyramid · match claim strength to evidence strength.

> **Next up:** the specific reasoning errors that sink studies regardless of their
> evidence level — biases, *p*-hacking, HARKing, Goodhart, and more:
> [Chapter 38 — Scientific Reasoning Failure Modes](38-failure-modes.md).

---

[← Chapter 36](36-causal-tools.md) · [Table of Contents](../README.md) · [Next: Chapter 38 — Scientific Reasoning Failure Modes →](38-failure-modes.md)
