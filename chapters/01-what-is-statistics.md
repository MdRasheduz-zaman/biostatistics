# Chapter 1 — What Is Statistics?

> **Part I — Foundations of Statistical Thinking**
> [← Back to Table of Contents](../README.md) · [Next: Chapter 2 — Types of Data →](02-types-of-data.md)

---

This is the most important chapter in the course — not because the mathematics
is hard (there is almost none), but because **nearly every misunderstanding in
statistics traces back to not understanding what statistics is actually trying
to do.** Get this chapter right and the rest of the book becomes a series of
tools for one clear job. Get it wrong and every later formula will feel
arbitrary.

---

## 🎯 The Big Picture

Imagine you want to answer a simple question:

> **What is the average height of adults in Germany?**

There are roughly 84 million of them. Can you measure everyone? No. So you
measure **1,000 people** and find their average height is **178 cm**.

Now the real question appears — and it is a statistical one:

> **How close is my 178 cm to the *true* average height of all 84 million
> adults?**

That single question gives birth to the entire field. Statistics exists
because:

> We want to learn about **large populations**
> using **limited samples**,
> while **honestly quantifying our uncertainty**.

Every technique in this book — *t*-tests, confidence intervals, regression,
FDR, mixed models — is ultimately a refinement of that one sentence.

---

## 🧠 Core Intuition

Four words carry the whole chapter. Learn to tell them apart and you are ahead
of most working scientists.

### Population vs. Sample

| Term | Meaning | Examples |
|---|---|---|
| **Population** | The *entire* group you actually care about | All adults in Germany · all viral particles in a swab · all COVID patients · the true microbial community in a gut |
| **Sample** | The subset you actually observed | 1,000 measured Germans · 100,000 sequencing reads · 500 enrolled patients |

The single most useful sentence in this chapter:

> **You never observe the population directly. You only ever observe a sample.**

This is true of almost all science. You do not see "all the virus" — you see
the reads that happened to be sequenced. You do not see "all hypertension
patients" — you see the ones who enrolled in your trial.

### Parameter vs. Statistic

These mirror the previous pair, one level up:

| Term | Belongs to | Known? | Example |
|---|---|---|---|
| **Parameter** | the **population** | usually **unknown** | true mean height = 177.4 cm |
| **Statistic** | the **sample** | **computed** by you | sample mean height = 178.1 cm |

> The goal of statistics, in one line: **use a *statistic* (which you have) to
> estimate a *parameter* (which you want).**

A memory hook: **P**arameter ↔ **P**opulation, **S**tatistic ↔ **S**ample.

---

## 👁️ Visual Intuition

The whole enterprise is a loop. We reach into an unobservable population, pull
out a sample, compute a statistic, and use it to *infer* the parameter we can
never see directly:

```mermaid
flowchart LR
    A["POPULATION<br/>(all of it · unobservable)<br/>parameter μ = ???"]
    B["SAMPLE<br/>(what we measured)<br/>statistic x̄ = 178 cm"]
    A -- "sampling" --> B
    B -. "inference<br/>(with uncertainty)" .-> A
    style A fill:#eef3ff,stroke:#5577cc
    style B fill:#eafbea,stroke:#33aa55
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
POPULATION  (all of it, unobservable; parameter μ = ???)
     │  sampling
     ▼
SAMPLE      (what we measured; statistic x̄ = 178 cm)
     ╰┈┈ inference, with uncertainty ┈┈▶ back to POPULATION
```

</details>

A sample is a tiny scoop from a vast pool. Picture the population as a dense
cloud of points and the sample as a handful pulled at random:

```
POPULATION                          SAMPLE (n = 5)
+-----------------------------+
| o o o o o o o o o o o o o o  |          o
| o o o o o o o o o o o o o o  |     o
| o o o o o o o o o o o o o o  |              o
| o o o o o o o o o o o o o o  |        o
| o o o o o o o o o o o o o o  |   o
+-----------------------------+
```

Because the scoop is random, **two honest scientists scooping from the same
pool will get slightly different numbers.** That is not a bug. It is the
central fact we must learn to manage.

---

## 🔬 Worked Examples

### Example 1 — Sampling variability is normal, not error

Suppose the *true* average height is **177 cm**. Three researchers each measure
1,000 different people:

| Researcher | Sample mean |
|---|---|
| You | 177.8 cm |
| Friend A | 176.5 cm |
| Friend B | 177.2 cm |

**Who is right?** Possibly all of them. None hit 177.0 exactly, and none should
be expected to. Different random samples produce different estimates even when
nothing went wrong. This phenomenon has a name we will use constantly:

> **Sampling variability** — different samples from the *same* population yield
> different statistics.

### Example 2 — The metagenomics version

Suppose a biological sample truly contains:

| Virus | True abundance (parameter) |
|---|---|
| A | 70% |
| B | 20% |
| C | 10% |

You sequence 100 reads, three separate times:

| Virus | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| A | 68 | 72 | 69 |
| B | 25 | 18 | 21 |
| C | 7 | 10 | 10 |

Three different answers from one sample. **Not contamination, not a pipeline
bug — just sampling variability.** Recognizing this prevents you from
"explaining" noise with a biological story that isn't there.

### Example 3 — Why larger samples help

Estimate the same 177 cm average with two sample sizes:

| Sample size | Typical estimates you'd see |
|---|---|
| $n = 10$ | 170, 181, 176, 183 cm — wildly scattered |
| $n = 10{,}000$ | 176.9, 177.1, 177.0, 177.2 cm — tightly clustered |

Why does the big sample behave? **Random highs and lows cancel out as $n$
grows.** This single intuition is the seed of three later ideas:

- the **standard error** (Chapter 33),
- the **confidence interval** (Chapter 10), and
- the **Central Limit Theorem**.

We will make it quantitative later. For now, hold onto the picture: *more data
→ random fluctuations average away → estimate stabilizes.*

---

## ⚠️ Common Misconceptions

**"Statistics creates uncertainty."**
No — statistics **measures** uncertainty that already exists. The moment you
chose to sequence 100,000 reads instead of every molecule, uncertainty was
born. Statistics just makes it explicit and honest.

**"Error and uncertainty are the same thing."**
They are not, and conflating them is a classic mistake:

| | **Error** | **Uncertainty** |
|---|---|---|
| What it is | A *mistake* | A *natural limitation of sampling* |
| Examples | Wrong pipetting, contamination, a bug in your code, a mislabeled tube | Measuring 1,000 people out of 84 million |
| Avoidable? | Yes — fix the mistake | No — it is intrinsic to sampling |

You can eliminate error with care. You can only *quantify and shrink*
uncertainty (mostly by collecting more data).

**"Different results mean someone messed up."**
Often they just mean two samples were drawn. Before alleging a flaw, ask
whether ordinary sampling variability already explains the gap.

---

## 🧬 Scientific Applications

The population/sample distinction reframes whole fields:

- **Metagenomics:** the population is the *true community* of organisms in the
  sample (or all nucleic-acid molecules in it); your reads are the sample. Read
  counts estimate true abundances — with uncertainty that depends on
  sequencing depth.
- **Epidemiology:** the population is everyone with the condition; the sample is
  the enrolled cohort. Prevalence in your cohort estimates true prevalence.
- **Genomics / GWAS:** allele frequencies in your genotyped individuals
  estimate the frequencies in the source population.
- **Machine learning:** your training set is a *sample* from the distribution of
  all possible inputs. Test accuracy estimates true performance on unseen data —
  a theme that returns in Chapters 22–24.

In every case the move is identical: *observe a sample, compute a statistic,
infer a parameter, report the uncertainty.*

---

## 🔎 The Reviewer's Perspective

A manuscript states:

> "We sequenced 10 reads and observed no virus. **Conclusion: the virus is
> absent.**"

Would you accept it? **No.** Ten reads is a vanishingly small sample. Failing to
*observe* the virus is not the same as the virus being *absent* — it may simply
never have been scooped into your tiny sample. The detection probability
depends on the virus's true abundance, the sequencing depth, and the assay's
sensitivity.

That reflex — *"is the sample large enough to support the claim being made?"* —
is statistical thinking in action, and it is exactly what a good reviewer does
on the first read.

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Since no virus was detected, the virus is absent."

How should an evaluator score this? **Low.** The answer is *overconfident*: it
converts absence of evidence into evidence of absence. A strong evaluation
names the flaw precisely:

> "The response overstates certainty. Failure to detect a virus does not
> demonstrate absence; detection depends on sampling depth, assay sensitivity,
> and true abundance. A calibrated answer would report *non-detection* and the
> conditions under which the virus could still be present."

Notice the pattern that will recur throughout this book: **the better answer is
not the more confident one — it is the one whose confidence matches the
evidence.**

---

## ✅ Check Your Understanding

Try these before reading the assessment. Answer from memory.

**Q1.** A researcher sequences 50,000 reads from a metagenomic sample. What is
the **population**? What is the **sample**?

**Q2.** A study estimates disease prevalence in Germany by testing 5,000
people. Which quantity is the **parameter** and which is the **statistic**?

**Q3.** Two researchers each sample 1,000 people from the same population. One
estimates 12% prevalence, the other 14%. Must one of them be **wrong**? Why or
why not?

**Q4.** A paper concludes: *"No pathogen was detected in 20 sequencing reads;
therefore the pathogen is absent."* What is the main **statistical** problem
with this conclusion?

---

## 📝 Sample Answers & Assessment

Try each question yourself first, then compare with these **model answers** and
the assessment notes. Q1 hides a subtle slip worth catching before you read on —
spotting it is the whole point.

> **Q1 — Sample answer:** *"All 50,000 reads is the population, and any
> number of reads drawn from these reads will be a sample."*

**Assessment.** This is the one answer to flag. The 50,000 reads are
themselves **the sample**, not the population. The population is the thing you
truly care about — *all* the nucleic-acid molecules (or all the organisms) in
the original biological specimen. The 50,000 reads are merely observations
drawn from that larger, unobservable whole.

> **Better answer.** Population: *all DNA/RNA molecules (or all organisms)
> present in the original sample.* Sample: *the 50,000 reads that were
> sequenced.*

This is an extremely common mistake, even among experienced researchers, and it
matters enormously once we start doing inference — so it is worth burning in
now.

---

> **Q2 — Sample answer:** *"Parameter is the prevalence in the whole German
> population, which is not measured here. Statistic is the prevalence in the
> sample of 5,000 people."*

**Assessment.** Exactly right. In reviewer-grade wording: the
**parameter** is the true prevalence among all Germans; the **statistic** is
the prevalence *estimated* from the 5,000 sampled individuals.

---

> **Q3 — Sample answer:** *"Not necessarily. A sample can give us a different
> result. Sampling from a population provides variable observations and that is
> natural."*

**Assessment.** This is precisely **sampling variability**. The instinct
many people have — *"different answers mean one study is flawed"* — is wrong.
Two honest samples routinely disagree.

---

> **Q4 — Sample answer:** *"The problem is the number of reads. 20 reads is
> too small to make a claim."*

**Assessment.** Correct, and worth sharpening by one notch. Rather than
attacking only the *sample size*, attack the *reasoning*:

> "The conclusion ignores sampling uncertainty. Failure to detect a pathogen in
> only 20 reads is not strong evidence that the pathogen is absent."

Same idea, but it targets the logical error (absence of evidence ≠ evidence of
absence), which is the more powerful critique.

**Takeaway.** A very strong start. The single conceptual gap to close is
the difference between *what you observed* (the sample/reads) and *what actually
exists* (the population/community). That distinction will reappear in nearly
every chapter — keep it sharp.

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Population** | The entire group you care about — usually unobservable. |
| **Sample** | The subset you actually measured. |
| **Parameter** | A true (unknown) property of the population. |
| **Statistic** | A quantity computed from the sample to estimate a parameter. |
| **Sampling variability** | Different samples give different statistics — by nature, not by error. |
| **Error vs. uncertainty** | Error is a fixable mistake; uncertainty is the intrinsic cost of sampling. |
| **Larger samples** | Average random fluctuations away, stabilizing the estimate. |
| **Goal of statistics** | Use samples to learn about populations *while quantifying uncertainty.* |

**Traps to remember:** statistics measures uncertainty, it doesn't create it ·
your sequenced reads are a *sample*, not the population · non-detection in a
tiny sample is not proof of absence.

> **Next up:** before we can choose the *right* tool for a question, we have to
> know what *kind* of data we're holding. That's [Chapter 2 — Types of
> Data](02-types-of-data.md).

---

[← Back to Table of Contents](../README.md) · [Next: Chapter 2 — Types of Data →](02-types-of-data.md)
