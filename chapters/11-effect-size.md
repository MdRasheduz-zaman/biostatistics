# Chapter 11 — Effect Size & Practical Significance

> **Part III — Statistical Inference**
> [← Chapter 10](10-confidence-intervals.md) · [Table of Contents](../README.md) · [Next: Chapter 12 — *t*-tests →](12-t-tests.md)

---

This chapter confronts one of the biggest misunderstandings in all of science:
the belief that **statistically significant = important.** It is not. A *p*-value
tells you whether an effect is *detectable*; it says nothing about whether the
effect is *big enough to matter*. Separating those two questions is the
difference between a careful scientist and a press release.

---

## 🎯 The Big Picture

Three different questions hide behind every result, and they require three
different tools:

| Question | Tool |
|---|---|
| **Can I detect a difference?** | *p*-value ([Chapter 8](08-hypothesis-testing.md)) |
| **How big is the difference?** | **Effect size** (this chapter) |
| **How certain am I about its size?** | Confidence interval ([Chapter 10](10-confidence-intervals.md)) |

Most disputes about a finding come from answering one of these and pretending
you've answered all three.

---

## 🧠 Core Intuition

### The decoupling of significance and importance

Two facts that, together, dismantle "significant = important":

> **A tiny effect can be highly significant** (just use a huge sample).
> **A large effect can be non-significant** (just use a tiny sample).

Concretely: Treatment A mean = 100.0, Treatment B mean = 100.2, difference =
**0.2**. With $n = 1{,}000{,}000$ you might get $p < 0.0000001$ — overwhelmingly
"significant," and biologically meaningless. The *p*-value detected the
difference; it never claimed the difference mattered.

### What effect size measures

Effect size asks **"how large is the effect?"** instead of **"is the effect
detectable?"** Compare:

| | Control | Treatment | Difference |
|---|:---:|:---:|:---:|
| Study A | 100 | 101 | **1** |
| Study B | 100 | 150 | **50** |

Study B has a far larger effect — independent of any *p*-value. Common effect-size
measures include the **raw difference**, the **fold change** (genomics), the
**relative risk / odds ratio** (epidemiology), and a **standardized** measure
that puts the effect in units of variability:

### Cohen's *d* — a standardized effect size

For comparing two group means:

$$d = \frac{\text{difference in means}}{\text{standard deviation}}$$

It expresses the gap between groups in units of "how spread out the data are," so
it's comparable across studies and scales. Rough rules of thumb (Cohen's, *not*
laws):

| Cohen's *d* | Interpretation |
|:---:|---|
| 0.2 | Small |
| 0.5 | Medium |
| 0.8 | Large |

**Worked example.** Two groups differ in mean by 4 units, with a pooled SD of 8.
Then $d = 4/8 = 0.5$ — a "medium" effect: the groups are separated by half a
standard deviation. If instead the SD were 2, the same 4-unit gap gives $d = 2.0$
— a *huge* separation. The raw difference is identical; the *standardized* effect
is wildly different because spread matters.

---

## 👁️ Visual Intuition — same difference, different stories

The confidence interval ([Chapter 10](10-confidence-intervals.md)) is the perfect
vehicle for effect size, because it shows magnitude *and* uncertainty at once:

| Study | Estimate | 95% CI | Reading |
|---|:---:|:---:|---|
| A | 10 | [9, 11] | Large effect, **precise** → convincing |
| B | 10 | [−20, 40] | Same point estimate, **useless precision** → inconclusive |

Same estimated effect of 10, opposite conclusions. A wide interval usually means
a **small sample or high variability**; a narrow one means the opposite. The
estimate alone is never the whole story — the width is half the message.

---

## ⚠️ Common Misconceptions

- **"$p = 0.03$, therefore important."** The reviewer's instant reply: *"How large
  is the effect?"* — a harder and more important question.
- **"Significant fold change."** A gene with $p = 10^{-6}$ but **fold change
  1.01** changed by 1% — statistically undeniable, biologically trivial. A gene
  with $p = 0.04$ and **fold change 10** is likely the real story.
- **"Bigger sample = better science."** Bigger samples make *everything*
  significant, which makes significance *less* informative and effect size *more*
  so.
- **"Effect size is the whole answer."** No — an effect size without a CI hides
  its uncertainty. You need both.

---

## 🧬 Scientific Applications

- **RNA-seq / omics:** with thousands of features and millions of reads, *almost
  everything* reaches significance. This is precisely why differential-expression
  tools rank by **fold change *and* adjusted *p*-value**
  ([Chapter 20](20-count-data.md), [Chapter 28](28-fdr.md)), and why volcano plots
  put effect size on one axis and significance on the other.
- **Metagenomics:** Virus X abundance 100 (healthy) vs. 101 (diseased) with
  $p < 0.001$ from a huge sample — nobody should build a disease story on a 1%
  difference. Report the effect, not just the star.
- **Clinical medicine:** "statistically significant blood-pressure reduction of 1
  mmHg" can be real and clinically worthless. The "minimal clinically important
  difference" exists exactly to set an effect-size floor.

---

## 🔎 The Reviewer's Perspective

A strong reviewer runs a four-step hierarchy, and the *p*-value is only part of
step 1:

1. **Is the effect real?** (significance + multiple-testing control)
2. **How large is it?** (effect size)
3. **How precise is the estimate?** (confidence interval)
4. **Is it biologically meaningful?** (domain judgment)

The classic exchange: *Student:* "$p = 0.03$, so it's important." *Reviewer:* "How
big is the effect, with what confidence interval, and does that magnitude matter
in this system?"

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The difference was statistically significant ($p < 0.001$),
> demonstrating an important biological effect."

> **Evaluation:** "The response conflates **significance** with **importance**.
> $p < 0.001$ establishes detectability, not magnitude — especially with a large
> sample, where trivial effects reach significance routinely. A calibrated answer
> would report the **effect size** (e.g., fold change or Cohen's *d*) and its
> **confidence interval** before claiming biological importance."

The evaluator's reflex: a significance claim unaccompanied by an effect size is
incomplete, and on big data it is often misleading.

---

## ✅ Check Your Understanding

**Q1.** Can a tiny effect become statistically significant?
**Q2.** Can a large effect fail to reach significance?
**Q3.** Which provides more information: a *p*-value, or a confidence interval?
**Q4.** What does a very wide confidence interval suggest?
**Q5.** In genomics, why should effect sizes be reported alongside *p*-values?

---

## 📝 Sample Answers & Assessment

> **Note:** at this point the learner paused the quizzes to request a manuscript
> export, so no graded attempt exists for this chapter. Below are **reference
> answers** at the target standard — attempt them yourself first.

**Q1 — reference.** **Yes.** With a large enough sample, even a trivially small
difference (e.g., 0.2 units) yields a tiny *p*-value. Significance reflects
*detectability*, which sample size inflates.

**Q2 — reference.** **Yes.** A genuinely large effect can fail to reach
significance in a **small or noisy** sample, because there isn't enough data to
rule out chance — i.e., the study is **underpowered**
([Chapter 9](09-errors-and-power.md)).

**Q3 — reference.** The **confidence interval**. A *p*-value returns a binary
significant/not-significant verdict; a CI delivers **effect size + uncertainty**
in one object, which is strictly more informative.

**Q4 — reference.** A very wide CI signals an **imprecise, uncertain estimate** —
typically caused by a small sample size and/or high variability. The data are
compatible with a broad range of effects, so the magnitude is essentially
unresolved.

**Q5 — reference.** Because genomics datasets are so large that **nearly
everything becomes statistically significant**; significance alone stops
discriminating between findings. Effect sizes (fold changes) separate the
biologically meaningful hits from the trivially-detectable noise.

**Examiner's note.** When you return to this, anchor everything to one sentence:
*significance is about **detectability**, effect size is about **magnitude**, and
the confidence interval is about **certainty of the magnitude**.* Those three —
never one alone — are what a finding actually requires.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Significance ≠ importance** | A tiny effect can be significant; a large one can be non-significant. |
| **Effect size** | *How big* is the effect (raw difference, fold change, Cohen's *d*, odds ratio). |
| **Cohen's *d*** | Difference in means ÷ SD; ~0.2 small, 0.5 medium, 0.8 large (rules of thumb). |
| **CI for effect size** | Shows magnitude *and* precision together. |
| **Big-data caveat** | Huge $n$ makes everything significant → effect size matters more. |
| **Reviewer hierarchy** | Real? → How big? → How precise? → Does it matter? |

**Traps to remember:** a significant fold change of 1.01 is still trivial · wide
CI = small/noisy sample · effect size without a CI hides uncertainty · always
report effect size beside the *p*-value on large datasets.

> **End of Part III.** You can now make decisions from data *and* judge whether
> they matter. Next we get concrete about the actual tests — starting with the
> workhorse comparison of two groups: [Chapter 12 — *t*-tests and Nonparametric
> Alternatives](12-t-tests.md).

---

[← Chapter 10](10-confidence-intervals.md) · [Table of Contents](../README.md) · [Next: Chapter 12 — *t*-tests →](12-t-tests.md)
