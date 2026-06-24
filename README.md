# Statistics for Biologists — Thinking Like a Scientific Reviewer

> A from-first-principles course in statistics, scientific reasoning, and
> machine-learning evaluation, written for biologists, bioinformaticians, and
> anyone who wants their data conclusions to survive a hostile reviewer.

[![Made with Markdown](https://img.shields.io/badge/made%20with-markdown-1f425f.svg)](https://commonmark.org)
[![Renders on GitHub](https://img.shields.io/badge/math%20%26%20mermaid-GitHub--native-2ea44f.svg)](#how-this-book-renders)
![Status: complete](https://img.shields.io/badge/status-40%20chapters%20complete-brightgreen.svg)

---

## Why this book exists

Most biologists learn statistics as a **menu of tests**: "two groups, normal
data → *t*-test; counts → chi-square." That works until a reviewer — or an
incorrect AI answer, or your own pipeline — produces a number that is
technically computed correctly and scientifically meaningless.

This course takes the opposite approach. It teaches the **reasoning underneath
the tests**, so that you can:

- estimate things you cannot fully observe (a whole microbial community from a
  few hundred thousand reads),
- attach honest **uncertainty** to every claim,
- tell **correlation** from **causation** from **confounding**,
- recognize when a *p*-value, an accuracy score, or a fold-change is lying to
  you, and
- evaluate a scientific argument — human or machine-generated — the way an
  expert peer reviewer does.

The biology is not decorative. Every concept is anchored in real examples from
genomics, metagenomics, RNA-seq, GWAS, breeding, and epidemiology, with side
trips into machine learning, medicine, and everyday reasoning.

## Who it is for

- **Wet-lab and computational biologists** who were never taught *why* the tests
  work.
- **Bioinformaticians** building or evaluating classifiers and pipelines.
- **Aspiring scientific reviewers and AI evaluators** who must judge whether an
  argument is *correct*, not just whether it *sounds* correct.
- **Self-learners** who want a single, coherent path from "what is an average?"
  to mixed models, FDR, causal inference, and calibration.

**Prerequisites:** high-school algebra and curiosity. No prior statistics
assumed. Some examples reference biological techniques (sequencing, gene
expression); these are explained as they appear.

## How this book works

Every chapter follows the same rhythm, so you always know where you are:

| Section | What it does |
|---|---|
| 🎯 **The Big Picture** | Why the topic exists and what problem it solves |
| 🧠 **Core Intuition** | The idea in plain language, through stories and analogies |
| 👁️ **Visual Intuition** | Diagrams, tables, and Mermaid figures |
| 🔬 **Worked Examples** | Step-by-step math, from toy numbers to real biology |
| ⚠️ **Common Misconceptions** | The traps — and why smart people fall into them |
| 🧬 **Scientific Applications** | How it shows up in real papers and pipelines |
| 🔎 **The Reviewer's Perspective** | How an expert judges a claim using this idea |
| 🤖 **The AI-Evaluation Perspective** | Scoring good, bad, and hallucinated answers |
| ✅ **Check Your Understanding** | A short quiz — try it before reading on |
| 📝 **Sample Answers & Assessment** | A learner's real answers, graded honestly |
| 🧾 **Chapter Summary** | The key ideas and traps on one screen |

### A note on the "Sample Answers & Assessment" sections

This book grew out of a real tutoring dialogue. The quiz answers you'll see are
a **learner's genuine attempts** — sometimes fully right, sometimes subtly
wrong — followed by an honest, scored assessment that shows *exactly where the
reasoning held up and where it slipped*. Watching a good answer get marked
`7/10` and learning **why** is often more instructive than reading a perfect
solution. Treat the sample answers as a sparring partner, not an answer key.

## How this book renders

Everything is plain Markdown that GitHub displays natively — **no build step, no
images to download**:

- **Math** uses GitHub's LaTeX support: inline $\text{Sensitivity} = \frac{TP}{TP+FN}$
  and display equations both render in the browser.
- **Diagrams** use [Mermaid](https://mermaid.js.org/), which GitHub renders
  inline (DAGs, decision trees, distribution sketches).
- **Everything else** is tables and fenced code.

If you are reading this on a mirror that does *not* render LaTeX/Mermaid, the
raw source is still readable as text.

---

## Table of Contents

> All 40 chapters across 10 parts are complete. ✅

### Part I — Foundations of Statistical Thinking
- ✅ [Chapter 1 — What Is Statistics?](chapters/01-what-is-statistics.md)
- ✅ [Chapter 2 — Types of Data](chapters/02-types-of-data.md)
- ✅ [Chapter 3 — Describing Data](chapters/03-describing-data.md)
- ✅ [Chapter 4 — Data Visualization](chapters/04-data-visualization.md)

### Part II — Probability
- ✅ [Chapter 5 — Probability Basics](chapters/05-probability-basics.md)
- ✅ [Chapter 6 — Conditional Probability](chapters/06-conditional-probability.md)
- ✅ [Chapter 7 — Bayesian Thinking](chapters/07-bayesian-thinking.md)

### Part III — Statistical Inference
- ✅ [Chapter 8 — Hypothesis Testing and *p*-values](chapters/08-hypothesis-testing.md)
- ✅ [Chapter 9 — Type I & Type II Errors and Power](chapters/09-errors-and-power.md)
- ✅ [Chapter 10 — Confidence Intervals](chapters/10-confidence-intervals.md)
- ✅ [Chapter 11 — Effect Size & Practical Significance](chapters/11-effect-size.md)

### Part IV — Comparing Groups & Relationships
- ✅ [Chapter 12 — *t*-tests and Nonparametric Alternatives](chapters/12-t-tests.md)
- ✅ [Chapter 13 — ANOVA](chapters/13-anova.md)
- ✅ [Chapter 14 — Chi-Square & Fisher's Exact Test](chapters/14-chi-square.md)
- ✅ [Chapter 15 — Correlation, Causation, and Confounding](chapters/15-correlation-causation.md)

### Part V — Regression & Predictive Modeling
- ✅ [Chapter 16 — Linear Regression](chapters/16-linear-regression.md)
- ✅ [Chapter 17 — Logistic Regression](chapters/17-logistic-regression.md)
- ✅ [Chapter 18 — Generalized Linear Models](chapters/18-glms.md)
- ✅ [Chapter 19 — Maximum Likelihood Estimation](chapters/19-mle.md)
- ✅ [Chapter 20 — Count Data Models (Poisson & Negative Binomial)](chapters/20-count-data.md)

### Part VI — Machine Learning Statistics
- ✅ [Chapter 21 — Overfitting, Regularization & the Bias–Variance Tradeoff](chapters/21-bias-variance.md)
- ✅ [Chapter 22 — Cross-Validation](chapters/22-cross-validation.md)
- ✅ [Chapter 23 — Data Leakage](chapters/23-data-leakage.md)
- ✅ [Chapter 24 — Evaluating Classifiers (ROC, PR, Thresholds, F1)](chapters/24-classifier-evaluation.md)
- ✅ [Chapter 25 — Calibration & Uncertainty Quantification](chapters/25-calibration.md)

### Part VII — Omics & High-Dimensional Statistics
- ✅ [Chapter 26 — Multiple Testing & the Family-Wise Error Rate](chapters/26-multiple-testing.md)
- ✅ [Chapter 27 — The Bonferroni Correction](chapters/27-bonferroni.md)
- ✅ [Chapter 28 — False Discovery Rate & Benjamini–Hochberg](chapters/28-fdr.md)
- ✅ [Chapter 29 — Batch Effects & Signal vs. Noise](chapters/29-batch-effects.md)

### Part VIII — Experimental Design
- ✅ [Chapter 30 — Principles of Experimental Design & Power](chapters/30-experimental-design.md)
- ✅ [Chapter 31 — Biological vs. Technical Replicates](chapters/31-replicates.md)
- ✅ [Chapter 32 — Pseudoreplication](chapters/32-pseudoreplication.md)
- ✅ [Chapter 33 — Hierarchical & Nested Designs (Mixed Models)](chapters/33-hierarchical-mixed-models.md)

### Part IX — Causal Inference
- ✅ [Chapter 34 — Causation vs. Prediction](chapters/34-causation-vs-prediction.md)
- ✅ [Chapter 35 — Confounding, DAGs & Simpson's Paradox](chapters/35-dags-simpsons.md)
- ✅ [Chapter 36 — Causal Inference Tools & Population Structure](chapters/36-causal-tools.md)

### Part X — Scientific Reasoning & the Reviewer's Mind
- ✅ [Chapter 37 — Evidence Hierarchies & Scientific Confidence](chapters/37-evidence-hierarchies.md)
- ✅ [Chapter 38 — Scientific Reasoning Failure Modes](chapters/38-failure-modes.md)
- ✅ [Chapter 39 — Survival Analysis](chapters/39-survival-analysis.md)
- ✅ [Chapter 40 — Thinking Like an AI Evaluator](chapters/40-ai-evaluator.md)

---

## Suggested reading order

The chapters are written to be read in order — each Part builds on the last.
If you need something specific:

- **"I just need to not embarrass myself in a paper":** Parts I–III.
- **"I build classifiers":** Parts I–III, then V–VI.
- **"I do omics / differential expression":** Parts I–III, V, then VII.
- **"I design experiments":** Parts I–III, then VIII–IX.

## Repository layout

```
.
├── README.md            ← you are here
├── chapters/            ← the book, one file per chapter
```

## Contributing & corrections

Statistics is unforgiving and this book aims to be *correct*, not just
readable. If you spot an error — a wrong formula, a misleading example, a claim
that wouldn't survive review — please open an issue or a pull request. Cite a
source where you can.

## License

Unless noted otherwise, the prose and figures in this repository are released
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); any code
snippets are released under the MIT License. You are free to share and adapt
with attribution.

---

*This course began as a one-on-one tutoring dialogue and has been edited into a
structured, self-contained book. The Socratic back-and-forth is preserved
deliberately in the "Sample Answers & Assessment" sections — because seeing
reasoning corrected in real time is how the skill is actually learned.*
