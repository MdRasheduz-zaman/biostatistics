# Chapter 8 — Hypothesis Testing and *p*-values

> **Part III — Statistical Inference**
> [← Chapter 7](07-bayesian-thinking.md) · [Table of Contents](../README.md) · [Next: Chapter 9 — Errors & Power →](09-errors-and-power.md)

---

This is the most used — and most misused — tool in all of science. Hypothesis
testing is how researchers ask: *is the difference I observed real, or just
random sampling noise?* The *p*-value is the number that answers it, and almost
everyone gets its definition slightly wrong. Getting it exactly right is the
core of this chapter.

---

## 🎯 The Big Picture

You want to know things like: *Is the treatment effective? Is gene expression
different between groups? Is a pathogen more prevalent here than there?* In every
case the enemy is **sampling variability** ([Chapter 1](01-what-is-statistics.md)):
two groups will differ a little *even when nothing is going on*, simply because
samples differ. Hypothesis testing is a structured way to decide whether the
difference is **surprising enough** to take seriously.

---

## 🧠 Core Intuition

### The null and alternative hypotheses

Science starts from skepticism. Before believing "Treatment A works," statistics
assumes the opposite:

| Hypothesis | Symbol | Meaning |
|---|---|---|
| **Null** | $H_0$ | No effect / no difference (the "nothing is happening" world) |
| **Alternative** | $H_A$ (or $H_1$) | There is a real effect / difference |

For "a new protocol produces longer reads":

$$H_0: \mu_{\text{new}} = \mu_{\text{current}} \qquad H_A: \mu_{\text{new}} > \mu_{\text{current}}$$

The whole procedure asks one question: **is the observed evidence surprising
enough, under $H_0$, that we should abandon $H_0$?**

### Why a difference alone proves nothing

Compare two library-prep protocols:

| Protocol | Mean read length |
|---|---|
| Current | 12 kb |
| New | 13 kb |

Does 13 > 12 prove the new one is better? No — repeat the experiment and you
might see 11.8 vs. 12.9, or 12.2 vs. 13.1, or 12.1 vs. 12.7. Some difference
appears *every time*, by chance. The question is whether **1 kb** is more than
chance would typically produce.

### The *p*-value, defined precisely

> **The *p*-value is the probability of observing data *at least this extreme*,
> *if the null hypothesis were true*.**

$$p = P(\text{data this extreme or more} \mid H_0)$$

Read that notation carefully. It is $P(\text{data} \mid H_0)$ — **not**
$P(H_0 \mid \text{data})$. This is the same inverse-probability trap from
[Chapter 6](06-conditional-probability.md), and it is the single most
misunderstood idea in science.

| If you observe… | Interpretation |
|---|---|
| $p = 0.80$ | Data are very compatible with $H_0$ → do **not** reject $H_0$ |
| $p = 0.001$ | Data would be very unusual under $H_0$ → we may reject $H_0$ |

A small *p* says "this data would be weird if nothing were going on." It does
**not** say "the hypothesis is 99.9% true."

---

## 👁️ Visual Intuition — surprise under the null

Picture the distribution of differences you'd expect **if $H_0$ were true** (no
real effect). The *p*-value is the area in the tail beyond what you observed:

```
        distribution of results IF H0 is true
                  ╱▔▔▔▔▔╲
                 ╱        ╲
        ________╱          ╲________
       ─────────────────────────●────────►  observed difference
                                 └──┬──┘
                          p = area out here
                    ("how often would chance alone
                     give a result this extreme?")
```

A result near the center → large *p* → unsurprising. A result far in the tail →
small *p* → surprising under $H_0$.

---

## ⚠️ Common Misconceptions

These are the errors that fill published papers and AI answers alike:

| Wrong statement | Why it's wrong |
|---|---|
| "$p < 0.05$ **proves** the hypothesis." | Statistics never *proves*; it weighs evidence. |
| "$p = 0.04$ → 96% chance the result is true." | Confuses $P(\text{data}\mid H_0)$ with $P(H_0\mid\text{data})$. |
| "Non-significant ($p = 0.20$) → **no effect exists**." | Absence of evidence ≠ evidence of absence; may just be low power ([Chapter 9](09-errors-and-power.md)). |
| "$p = 0.000001$ → important finding." | A tiny *p* can come from a trivial effect measured in a huge sample. |

The last one is the deepest: a *p*-value answers "is there *an* effect?", **not**
"is the effect *big* or *important*?" That second question needs **effect size**
([Chapter 11](11-effect-size.md)).

---

## 🧬 Scientific Applications

- **Differential expression / metagenomics:** comparing viral abundance between
  mosquito species A and B and getting $p = 0.02$ means "if the species truly
  didn't differ, data this extreme would occur ~2% of the time" — not "98% chance
  they differ."
- **Clinical trials:** the *p*-value gatekeeps approval decisions, which is
  exactly why misinterpreting it has real consequences.
- **The replication crisis:** widespread *p*-value misuse (and *p*-hacking,
  [Chapter 38](38-failure-modes.md)) is a primary driver of irreproducible
  results across biology, psychology, and medicine.

---

## 🔎 The Reviewer's Perspective

When a reviewer sees a *p*-value — especially a spectacular one like
$p = 0.000001$ — they immediately ask four questions:

1. **What is the effect size?** (Is it biologically meaningful?)
2. **What is the sample size?** (Did a huge $n$ manufacture significance?)
3. **Were the test's assumptions met?**
4. **How many tests were run?** (One significant result out of hundreds is
   expected by chance — [Chapter 26](26-multiple-testing.md).)

A *p*-value never travels alone in a careful review.

---

## 🤖 The AI-Evaluation Perspective

AI systems reproduce the textbook *p*-value errors constantly. An evaluator
should flag each:

> ❌ "p < 0.05 proves the hypothesis." → Statistics doesn't prove.
> ❌ "p = 0.04 means a 96% chance the result is real." → Inverse-probability error.
> ❌ "The result was non-significant, so there is no effect." → Could be
> underpowered.

The competent evaluation names *which* error and supplies the correct reading:
the *p*-value is $P(\text{data}\mid H_0)$, a measure of compatibility with the
null — nothing more.

---

## ✅ Check Your Understanding

**Q1.** A *p*-value of 0.80 suggests: (A) strong evidence against $H_0$;
(B) data are compatible with $H_0$; (C) $H_0$ is definitely true.
**Q2.** A *p*-value of 0.001 suggests: (A) data would be unusual if $H_0$ were
true; (B) the hypothesis is proven; (C) 99.9% chance the hypothesis is true.
**Q3.** True or false: *"A p-value is the probability that the null hypothesis is
true."*
**Q4.** A paper reports $p = 0.20$. Can the authors conclude "there is no effect"?
Why or why not?
**Q5.** *(Reviewer)* Which is more concerning? **Study A:** $p = 0.000001$, effect
size tiny. **Study B:** $p = 0.04$, effect size very large. Explain.

---

## 📝 Sample Answers & Assessment

> **Q1 — Learner:** *"B."* — **10/10.** ✔ $p=0.80$ means the result is very
plausible under the null.

> **Q2 — Learner:** *"A."* — **10/10.** ✔ And note (B) and (C) are both the
inverse-probability error.

> **Q3 — Learner:** *"False."* — **10/10.** ✔ A *p*-value is **not**
$P(H_0\mid\text{data})$.

> **Q4 — Learner:** *"P-value doesn't indicate effect size. It just means how
> likely it is to see data this extreme assuming the null is true. So the author
> can't conclude there is no effect."*

**Assessment — 8.5/10.** Correct direction, but tighten the logic. $p = 0.20$
means the data are *not unusual* under $H_0$ — but that is **not** positive
evidence *for* $H_0$. The precise statement:

> "The study **fails to reject** $H_0$, but this is not evidence that $H_0$ is
> true; it may reflect low power, high variance, or a small sample."

> **Q5 — Learner:** *"Study B is more concerning because the effect size is very
> large. Biologically, effect size matters, so a comparatively bigger p-value
> than Study A is fine here."*

**Assessment — 6/10, and worth a careful, critical discussion.** The learner's
biological instinct (effect size matters) is *right*, but the question is really
testing a statistical-prioritization point, and the word **"concerning" is
genuinely ambiguous** — so let's separate the two readings honestly:

- **Scientific importance:** Study B wins. A large effect with $p = 0.04$ is
  meaningful and likely worth following up (possibly underpowered — a larger
  sample would sharpen it).
- **"Concerning" in the sense of *misleading in the literature*:** Study A is the
  trap. A microscopic effect with $p = 0.000001$ is **statistically undeniable
  but biologically trivial** — the classic "significant but irrelevant" result,
  usually a symptom of a very large sample. Readers who equate a tiny *p* with
  importance get fooled.

The intended answer was **Study A**, because the exercise targets the
*significance ≠ importance* trap. But a fair grader should acknowledge that the
learner answered a slightly different (and legitimate) question. The real lesson
is that **you need both numbers**: a *p*-value for "is there an effect?" and an
effect size for "does it matter?"

**Examiner's note.** Three dimensions live behind every result: **statistical
significance** (is it likely under $H_0$?), **effect size** (is it big?), and
**practical importance** (does it matter in the real system?). The learner
mastered the *p*-value mechanics and correctly championed effect size — the
growth edge is recognizing that a tiny *p* with a trivial effect is its own kind
of red flag.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **$H_0$ / $H_A$** | The "no effect" default vs. the "real effect" alternative. |
| **p-value** | $P(\text{data this extreme} \mid H_0)$ — compatibility with the null. |
| **Not** $P(H_0\mid\text{data})$ | The *p*-value is not the probability the hypothesis is true. |
| **Fail to reject ≠ accept** | Non-significance is not proof of no effect. |
| **Significance ≠ importance** | A tiny *p* can hide a trivial effect (large $n$). |

**Traps to remember:** statistics doesn't *prove* · $p$ is $P(\text{data}\mid
H_0)$, never the reverse · non-significant may mean underpowered · always pair a
*p*-value with an effect size and sample size.

> **Next up:** if a test can be wrong, *how* can it be wrong — and how often?
> [Chapter 9 — Type I & Type II Errors and Power](09-errors-and-power.md).

---

[← Chapter 7](07-bayesian-thinking.md) · [Table of Contents](../README.md) · [Next: Chapter 9 — Errors & Power →](09-errors-and-power.md)
