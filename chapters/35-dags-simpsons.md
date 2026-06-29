# Chapter 35 — Confounding, DAGs & Simpson's Paradox

> **Part IX — Causal Inference**
> [← Chapter 34](34-causation-vs-prediction.md) · [Table of Contents](../README.md) · [Next: Chapter 36 — Causal Inference Tools →](36-causal-tools.md)

---

If causation is the goal ([Chapter 34](34-causation-vs-prediction.md)), then
**confounding is the enemy** and the **DAG** (directed acyclic graph) is the map
that tells you what to control for — and, just as importantly, what *not* to. This
chapter ends with Simpson's Paradox, the famous reversal that makes aggregated data
lie, and which has fooled many experienced researchers.

---

## 🎯 The Big Picture

A **confounder** is a hidden variable that affects *both* the cause and the effect,
manufacturing an association between them. In metagenomics:

- $X$ = bacterial abundance, $Y$ = disease severity, **Z = immune status.**

Immune status shapes *both* the microbiome *and* disease severity — so $X$ and $Y$
look related even if neither causes the other. To reason about this cleanly, we
draw the causal structure.

---

## 🧠 Core Intuition — DAGs

A **directed acyclic graph** draws variables as nodes and causal arrows between
them. The confounding case:

```mermaid
flowchart TD
    Z["Z: immune status<br/>(confounder)"] --> X["X: bacterial abundance"]
    Z --> Y["Y: disease severity"]
    X -. "is X → Y real?" .-> Y
    style Z fill:#fde8e8,stroke:#cc5555
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Z: immune status (confounder) → X: bacterial abundance
Z: immune status (confounder) → Y: disease severity
X ┈ is X → Y real? ┈ Y
```

</details>

The DAG makes the situation legible: the $X$–$Y$ correlation may be **entirely**
due to $Z$. DAGs help you decide:

- **what to control for** (block the confounding path through $Z$ by adjusting for
  $Z$), and
- **what *not* to control for** — the subtle, crucial part.

> **The trap reviewers love: over-adjustment / collider bias.** Controlling for
> *more* variables is not always better. If a variable lies *on the causal pathway*
> (a mediator) or is a *collider*, adjusting for it **introduces** bias. Example:
> `Mutation → Drug Response → Survival`. To study `Mutation → Survival`, controlling
> for *Drug Response* blocks part of the real causal pathway — you'd erase the very
> effect you're measuring. The DAG tells you to leave it alone. (More in
> [Chapter 36](36-causal-tools.md) and [Chapter 38](38-failure-modes.md).)

---

## 🔬 Worked Example — Simpson's Paradox

Simpson's Paradox: **a pattern reverses when you account for a subgroup.** Two
treatments:

| | Treatment A | Treatment B |
|---|:---:|:---:|
| **Overall** | 90% (90/100) | 80% (80/100) |

A looks better. But split by severity:

| Subgroup | Treatment A | Treatment B |
|---|:---:|:---:|
| Mild cases | 90% (81/90) | 90% (72/80) |
| Severe cases | 90% (9/10) | **40% (8/20)** |

Now look at the **classic reversing version** — two hospitals:

- Hospital A takes **mostly severe** cases; Hospital B **mostly mild** cases.
- **Within every severity category, Hospital A does better.**
- **Combined, Hospital B looks better** — because A's patients were sicker to begin
  with.

The aggregate number mixes the *treatment effect* with the *subgroup composition*,
and the conclusion flips. A foot-race intuition: Team A beats Team B among adults
*and* among children, but Team A is mostly children and Team B mostly adults, so
**overall** Team B's average time looks faster. The subgroup structure created the
illusion.

```mermaid
flowchart LR
    A["Within each subgroup:<br/>A &gt; B"] -->|"but mix subgroups<br/>unevenly"| B["Aggregate:<br/>B &gt; A"]
    style A fill:#eafbea,stroke:#33aa55
    style B fill:#fde8e8,stroke:#cc5555
```

<details>
<summary>📱 <b>Text version</b> (tap if the diagram above doesn't render)</summary>

```text
Within each subgroup:  A > B
   → (but mix the subgroups unevenly) →
Aggregate:             B > A
```

</details>

---

## 👁️ Visual Intuition — always ask for the stratified view

The defense against Simpson's Paradox is a reflex: whenever you see an **overall
average**, ask *"does the pattern hold within important subgroups?"* Subgroups that
commonly drive reversals:

| Domain | Lurking subgroup variable |
|---|---|
| Medicine | disease severity, age, sex |
| Genomics | sequencing batch, platform, sample prep |
| Microbiome | study site, country, diet |
| AI evaluation | question difficulty, topic, language |

---

## ⚠️ Common Misconceptions

- **"Adjust for everything to be safe."** Adjusting for mediators or colliders
  *creates* bias (over-adjustment). The DAG decides what to control.
- **"Simpson's Paradox just hides a trend."** It can outright **reverse** the
  direction of the association — stronger than hiding.
- **"The overall average is the truth."** Sometimes it is; sometimes it's a
  composition artifact. You can't know without stratifying.
- **"A confounder is any correlated variable."** It must causally affect *both* $X$
  and $Y$ — that's what distinguishes it from a mediator or collider.

---

## 🧬 Scientific Applications

- **Multi-batch sequencing:** batch composition differing across conditions can
  reverse an apparent effect — a Simpson's Paradox in disguise
  ([Chapter 29](29-batch-effects.md)).
- **Population genetics / GWAS:** ancestry as a confounder produces spurious SNP
  associations; failing to stratify by population is a classic error
  ([Chapter 36](36-causal-tools.md)).
- **Multi-site microbiome studies:** site/country can drive reversals when pooled
  naïvely.
- **AI/LLM benchmarking:** a model can win on easy *and* hard questions yet lose on
  the aggregate if test composition differs — stratify by difficulty.

---

## 🔎 The Reviewer's Perspective

A reviewer's two reflexes here: (1) *"What's the DAG — is there a confounder, and is
the adjustment set right (no mediators/colliders)?"* and (2) on seeing any pooled
average, *"Show me the stratified analysis."* When a result reverses across
subgroups, the correct response is **not** "the treatment is bad" — it's *"the
aggregate conclusion is untrustworthy until I understand the subgroup structure."*

---

## 🤖 The AI-Evaluation Perspective

> **AI response:** "Overall, Treatment A had a higher success rate, so A is the
> better treatment."

> **Evaluation:** "The conclusion ignores possible confounding by case mix (Simpson's
> Paradox). If A was given disproportionately to one severity group, the aggregate
> can reverse the within-subgroup truth. A valid claim requires the *stratified*
> success rates and a causal model of how patients were assigned to treatments."

The evaluator demands the subgroup breakdown before accepting any aggregate
comparison.

---

## ✅ Check Your Understanding

**Q1.** What is Simpson's Paradox?

**Q2.** How can an overall conclusion differ from subgroup conclusions?

**Q3.** Name two biological variables that could create Simpson's Paradox.

**Q4.** Why should researchers inspect stratified analyses instead of only overall
averages?

**Q5.** A treatment appears superior overall but inferior within every age group.
What should your immediate reaction be?

---

## 📝 Sample Answers & Assessment

> **Q1 — Sample answer:** *"Overall trend hides sub-group trend."*

**Assessment — ✔ Correct, but strengthen it.** Simpson's Paradox is more than
hiding — it's **reversal**. The complete definition: *the direction of an
association in the combined data differs from (reverses) its direction within
subgroups.* The key word is **reversal**, not merely concealment.

> **Q2 — Sample answer:** *"Combining all subgroup effects into one number can flip the
> conclusion completely."* — **✔ Excellent.** That flip is the heart of the paradox.

> **Q3 — Sample answer:** *"Disease severity, batch."* — **✔ Excellent biological
> examples.** (Also: age, sex, species, country, sequencing platform, sample prep.)

> **Q4 — Sample answer:** *"Overall averages hide subtle structure, so biologists should
> care about subgroup-level analysis."* — **✔ Correct.** This is why experienced
researchers reflexively say "show me the stratified analysis."

> **Q5 — Sample answer:** *"The treatment is not that great as it appears."*

**Assessment — ⚠ Partially correct.** The sharper reaction: *"Stop — there is likely
a confounding variable affecting the aggregate. I need to investigate the subgroup
structure before drawing **any** conclusion."* The problem isn't necessarily that
the treatment is bad; it's that **the current conclusion is not trustworthy.** That
distinction — suspending judgment vs. concluding "it's worse" — is the reviewer-grade
response.

**Takeaway.** Two refinements turn good answers into reviewer answers:
(1) Simpson's Paradox is **reversal**, not just hidden structure; (2) when a result
reverses across subgroups, **withhold judgment and investigate the confounder** —
don't immediately re-rank the treatments. The data are telling you the *aggregate*
is untrustworthy, which is a different (and more disciplined) statement than "the
treatment is worse."

---

## 🧾 Chapter Summary

| Concept | One-line takeaway |
|---|---|
| **Confounder** | A variable causally affecting both $X$ and $Y$. |
| **DAG** | A causal map showing what to control for — and what not to. |
| **Over-adjustment** | Controlling for mediators/colliders *introduces* bias. |
| **Simpson's Paradox** | An association *reverses* when you account for a subgroup. |
| **The reflex** | For any aggregate, demand the stratified analysis. |

**Traps to remember:** more adjustment isn't always better · Simpson's is reversal,
not concealment · a reversed result means "investigate the confounder," not "the
treatment is bad" · the DAG, not intuition, picks the adjustment set.

> **Next up:** the actual toolkit for extracting causation from data — randomization,
> matching, regression adjustment, and instrumental variables (incl. Mendelian
> randomization): [Chapter 36 — Causal Inference Tools & Population
> Structure](36-causal-tools.md).

---

[← Chapter 34](34-causation-vs-prediction.md) · [Table of Contents](../README.md) · [Next: Chapter 36 — Causal Inference Tools →](36-causal-tools.md)
