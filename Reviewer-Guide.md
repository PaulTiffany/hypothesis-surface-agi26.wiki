# Reviewer Guide

> **Quick Scan**
> **Purpose**: Surface the paper's claims, evidence hooks, and likely review questions.
> **Use when**: You are assessing novelty, rigor, implementation fit, or falsifiability.
> **Best companion pages**: [[Mathematics]], [[Worked-Examples]], [[Implementation-Notes]].

---

## What To Check First

```mermaid
flowchart LR
    C[Core claim] --> E[Evidence hook]
    E --> S[Source page]
    S --> R[Review question]
    R --> F[Falsification hook]
```

| Review question | Where to inspect |
|-----------------|------------------|
| What is the contribution? | [[Home#what-this-wiki-does]], [[Mathematics#what-this-section-covers]] |
| What are the load-bearing invariants? | [[Hypothesis-Surface-Basics#the-three-invariants]] |
| Why is integration forced? | [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]] |
| What exactly is measured? | [[Implementation-Notes#diagnostics]], [[Glossary#diagnostics]] |
| Are formulas sourced? | [[Wiki-Index#formula-index]] |
| What examples make the math concrete? | [[Worked-Examples]] |
| What could falsify the story? | [[Implementation-Notes#falsification-hooks]] |

---

## Core Claims

1. A resource-bounded agent faces a feasibility cliff when claim interactions become too conflict-dense.
2. The Hypothesis Surface is a typed workspace that separates claims from evidential fibers.
3. No bare claims, anti-masking, and certificate classification act as integrability conditions.
4. Voids and certificates are not just diagnostics; they generate research actions.
5. Differentiation and integration are dual but not inverse under bounded observation.
6. Successful greedy integration eventually forces coherent sampling over hypotheses.

---

## Evidence Hooks

| Claim type | Wiki explanation | Evidence to inspect in paper/package |
|------------|------------------|--------------------------------------|
| Formal bound | [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]] | Eq. `eq:k-scaling` and surrounding Section 4.1 |
| Invariant effect | [[Hypothesis-Surface-Basics#the-three-invariants]] | Ablation table and masking-rate results |
| Anti-masking | [[Worked-Examples#example-2-anti-masking]] | Eq. `eq:anti-masking`, `mu` metric, ablation |
| Transport behavior | [[Worked-Examples#example-4-directed-vs-diffusive-transport]] | Proposition `prop:transport`, cycle sweep |
| Gibbs transition | [[Gibbs-Sampling-and-Anti-Masking]] | Proposition `prop:gibbs`, finite-temperature study |
| Observer residue | [[Fuzzy-FTC-and-Observer-Bounds]] | Figure 2, Theorem 1, companion proof |

---

## Likely Reviewer Concerns

**Concern: Is this just prompt engineering?**

The implementation lens is mechanism-level: claim extraction, fibers, certificates, void maps, anti-masking, and diagnostics. See [[Implementation-Notes#pipeline-loop]].

**Concern: Are the mathematical objects implemented directly?**

The wiki separates the formal account from the instrumented pipeline. See [[Mathematics#what-this-is-not]] and [[Implementation-Notes#formal-vs-operational-layer]].

**Concern: Are the examples cherry-picked?**

The worked examples are explanatory calculations, not evidence claims. They cite the relevant paper equations and propositions. See [[Worked-Examples]].

**Concern: What is falsifiable?**

The paper gives mechanism-level falsification hooks: anti-masking should prevent divergence under channel-regime conditions; certificates should not decrease across cycles; directed transport should not appear when invariants fail. See [[Implementation-Notes#falsification-hooks]].

---

## Fast Review Path

1. Read [[Hypothesis-Surface-Basics]] for the object.
2. Read [[Directed-Integration-under-Observer-Bounds]] for the forcing law.
3. Read [[Worked-Examples]] for concrete formula behavior.
4. Read [[Implementation-Notes]] for what the deterministic pipeline actually tracks.
