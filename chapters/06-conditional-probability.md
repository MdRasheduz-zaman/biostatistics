# Chapter 6 — Conditional Probability

> **Part II — Probability**
> [← Chapter 5](05-probability-basics.md) · [Table of Contents](../README.md) · [Next: Chapter 7 — Bayesian Thinking →](07-bayesian-thinking.md)

---

This chapter changes how you think. Almost everyone understands *"what is the
probability of a positive test if you have the disease?"* Very few correctly
handle the reverse: *"what is the probability you have the disease if the test
is positive?"* **These are not the same**, and confusing them produces some of
the most consequential errors in medicine, journalism, and AI.

---

## 🎯 The Big Picture

"Conditional" means **given that something is already known.** Extra information
changes a probability.

- $P(\text{random person is a scientist}) \approx 5\%$.
- $P(\text{scientist} \mid \text{works at a research institute})$ is far higher.

We didn't change the person — we *conditioned* on new information, and the
probability moved. Conditional probability is simply **probability after you've
learned something.**

---

## 🧠 Core Intuition

### Notation

$$P(A \mid B) \quad=\quad \text{"probability of } A \text{ given } B \text{"}$$

For example $P(\text{disease} \mid \text{positive test})$ reads "probability of
disease given a positive test result."

### The one lesson that matters most: order is not symmetric

In general,

$$P(A \mid B) \;\neq\; P(B \mid A).$$

The classic illustration. Most professors hold PhDs, so:

$$P(\text{PhD} \mid \text{professor}) \approx 1 \quad\text{(very high)}$$

But most PhD-holders are *not* professors (many go to industry), so:

$$P(\text{professor} \mid \text{PhD}) \approx \text{small}$$

**Same two words, swapped order, completely different number.** Flipping the
condition changes *which group you're standing inside* — and therefore changes
the denominator.

### Why "changing the space" is the key image

Conditional probability **zooms into a subgroup**. Instead of looking at
everyone, you restrict attention to the subset where the condition holds, and
ask your question only within it:

```
ALL PEOPLE
┌─────────────────────────────┐
│   DISEASE GROUP             │
│   ┌───────────────┐         │   P(positive | disease) lives
│   │  test +       │         │   INSIDE the disease box:
│   │  (zoom here)  │         │   denominator = disease group
│   └───────────────┘         │
│                             │   P(disease | positive) lives
│   (positives also exist     │   inside the POSITIVE box:
│    among the healthy!)      │   denominator = all positives
└─────────────────────────────┘
```

Changing the conditioning event changes the **denominator** — the population you
divide by. That single sentence is the whole chapter.

---

## 🔬 Worked Examples

### Example 1 — a perfect test (warm-up)

1,000 people, 10% prevalence → 100 diseased, 900 healthy. Suppose every diseased
person tests positive:

$$P(\text{positive} \mid \text{disease}) = 100\%.$$

For a *perfect* test the reverse is also 100%. But real tests are imperfect — and
that's where conditional probability becomes powerful (and where
[Chapter 7](07-bayesian-thinking.md) delivers its shock).

### Example 2 — sequencing

Virus A is 70% of all reads, so $P(A) = 0.7$. Now condition on "this read is in
Family X," within which A is 80%:

$$P(A \mid \text{Family X}) = 0.8.$$

The extra information moved the probability from 0.7 to 0.8. That movement *is*
conditioning.

---

## 👁️ Translating English into notation

A reviewer's core skill is converting a sentence into the right conditional. The
trap is always *which event is the condition* (the "given"):

| English sentence | Correct notation |
|---|---|
| "90% of patients **with disease** test positive." | $P(\text{positive} \mid \text{disease}) = 0.90$ |
| "90% of people **with positive tests** actually have disease." | $P(\text{disease} \mid \text{positive}) = 0.90$ |
| "95% of **infected** individuals test positive." | $P(\text{positive} \mid \text{infected}) = 0.95$ |
| "95% of **positive tests** belong to infected individuals." | $P(\text{infected} \mid \text{positive}) = 0.95$ |

Read carefully: *the group you start from is the condition.* "95% of positive
tests are infected" starts from **positive tests**, so positive is the
condition.

---

## ⚠️ Common Misconceptions

- **The inverse-probability fallacy.** Assuming $P(A \mid B) = P(B \mid A)$. This
  is *the* error of this chapter — and it survives even when you understand the
  concept (see the assessment below).
- **"High sensitivity ⇒ a positive result is highly reliable."** No — reliability
  of a positive ($P(\text{disease} \mid \text{positive})$) also depends on
  **prevalence**, which sensitivity ignores entirely. Quantified next chapter.
- **Reading the sentence too fast.** The flip happens when you don't pin down
  which event follows "given." Slow down on the word *"of."*

---

## 🧬 Scientific Applications

- **Diagnostics & screening:** sensitivity is $P(+\mid\text{disease})$; what a
  patient actually wants is $P(\text{disease}\mid+)$. The gap between them is the
  entire reason screening rare conditions is hard.
- **Metagenomic classification:** "how often does the classifier call Virus X
  when the read truly is X?" ($P(\text{call} \mid X)$) is *not* "given a call of
  X, how often is it truly X?" ($P(X \mid \text{call})$). Precision vs. recall in
  [Chapter 24](24-classifier-evaluation.md) is exactly this distinction.
- **Forensics & law:** the "prosecutor's fallacy" — equating
  $P(\text{evidence}\mid\text{innocent})$ with $P(\text{innocent}\mid\text{evidence})$ —
  is this same error, and it has sent innocent people to prison.

---

## 🔎 The Reviewer's Perspective

A strong reviewer reads every reported percentage and asks: *which conditional is
this?* When a paper writes "test sensitivity is 95%, so positive results are
reliable," the reviewer immediately separates
$P(+\mid\text{disease})$ (what was measured) from
$P(\text{disease}\mid+)$ (what was claimed) and asks for the prevalence needed to
connect them.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "The test detects 99% of disease cases, therefore a positive
> result means a 99% chance the patient has the disease."

> **Evaluation (incorrect answer):** "The response confuses
> $P(\text{positive} \mid \text{disease})$ (sensitivity, 99%) with
> $P(\text{disease} \mid \text{positive})$ (the predictive value). These differ,
> often dramatically, and the latter depends on prevalence. This is the
> inverse-probability fallacy."

This is one of the most famous and most testable statistical errors — an
evaluator should catch it instantly.

---

## ✅ Check Your Understanding

**Q1.** Which is larger, $P(\text{professor} \mid \text{PhD})$ or
$P(\text{PhD} \mid \text{professor})$? Explain.
**Q2.** "95% of infected individuals test positive." Write it in notation.
**Q3.** "95% of positive tests belong to infected individuals." Write it in
notation.
**Q4.** Why is it dangerous to assume $P(A \mid B) = P(B \mid A)$?
**Q5.** *(AI evaluation)* AI writes: *"Because the test has 99% sensitivity, a
positive result means a 99% chance of disease."* What is the likely mistake?

---

## 📝 Sample Answers & Assessment

> **Q1 — Learner:** *"P(PhD|Professor) is higher, since professorship is earned
> after a PhD, postdoc, and many years. But a PhD doesn't always lead to
> professorship — someone might go to industry."*

**Assessment — 10/10.** Correct, and usually *much* higher. Of 1,000 PhD-holders
maybe 20 become professors, but nearly all professors hold PhDs, so
$P(\text{PhD}\mid\text{professor}) \approx 1$ while
$P(\text{professor}\mid\text{PhD})$ is small.

> **Q2 — Learner:** *"P(Positive | Disease) = 0.95."* — **10/10.** ✔

> **Q3 — Learner:** *"P(Positive | Infected) = 0.95."*

**Assessment — 5/10.** This is the flip. The sentence starts from **positive
tests** and asks what fraction are infected, so the condition is *positive*:

$$P(\text{Infected} \mid \text{Positive}) = 0.95.$$

The instructive part: the learner clearly *understood* the concept (Q1, Q4, Q5
are excellent) and **still** flipped the conditional here. That is precisely why
this topic is dangerous — comprehension does not make you immune. Slow reading of
the word "of" is the guardrail.

> **Q4 — Learner:** *"Flipping A and B completely changes the spaces and the
> meaning."* — **10/10.** "Changes the space" is exactly how statisticians think:
the conditioning event sets the denominator.

> **Q5 — Learner:** *"It flips the condition and the hypothesis.
> P(positive|disease) ≠ P(disease|positive)."* — **10/10.** Correctly names the
inverse-probability fallacy.

**Examiner's note.** A perfect demonstration of the chapter's lesson: you can
understand conditional probability and still accidentally invert it under mild
time pressure. The fix is mechanical — identify the group named *after* "of" or
"given," and make that the condition *before* you write the formula.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **$P(A\mid B)$** | Probability of $A$ given that $B$ is known. |
| **Order matters** | $P(A\mid B) \neq P(B\mid A)$ in general. |
| **Conditioning = zooming** | The condition sets the denominator (the subgroup you stand in). |
| **Inverse-probability fallacy** | Wrongly equating a conditional with its flip. |
| **Sensitivity ≠ predictive value** | $P(+\mid\text{disease})$ is not $P(\text{disease}\mid+)$. |

**Traps to remember:** the group after "given"/"of" is the condition · flipping
the condition changes the denominator · understanding the rule doesn't stop you
from flipping it — read slowly.

> **Next up:** we put numbers on the flip, and discover why a "99% accurate"
> test can be wrong most of the time — [Chapter 7 — Bayesian
> Thinking](07-bayesian-thinking.md).

---

[← Chapter 5](05-probability-basics.md) · [Table of Contents](../README.md) · [Next: Chapter 7 — Bayesian Thinking →](07-bayesian-thinking.md)
