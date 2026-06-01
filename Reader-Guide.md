# Reader Guide

> **Quick Scan**
> **Purpose**: Choose the right path through the wiki.
> **Use when**: You want the shortest route that fits your goal.
> **Back to map**: [[Wiki-Index]].

---

## Five-Minute Route

```mermaid
flowchart TD
    A[Choose your goal] --> B{Time available}
    B -->|5 minutes| C[Thesis plus invariants]
    B -->|15 minutes| D[Basics plus forcing law]
    B -->|Deep read| E[Theory route]
    B -->|Review| F[Reviewer route]
    B -->|Build| G[Implementation route]
```

Read:

1. [[Home#one-sentence-thesis]]
2. [[Worked-Examples#worked-example-just-adding-one-role]]
3. [[Hypothesis-Surface-Basics#the-three-invariants]]

You will understand the core claim: bounded agents cannot keep saying "just one more" forever, so integration needs invariants.

---

## Fifteen-Minute Route

Read:

1. [[Hypothesis-Surface-Basics]]
2. [[Directed-Integration-under-Observer-Bounds]]
3. [[Worked-Examples#worked-example-just-adding-one-role]]

You will understand claims, fibers, voids, anti-masking, the feasibility cliff, and why the role example is a practical sniff test.

---

## Theory Route

Read:

1. [[Mathematics]]
2. [[Directed-Integration-under-Observer-Bounds]]
3. [[Fuzzy-FTC-and-Observer-Bounds]]
4. [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking)

You will understand how the paper connects geometric collapse, channel formation, observer-bounded residue, and Jaynes MaxEnt-style coherent sampling.

---

## Reviewer Route

Read:

1. [[Reviewer-Guide]]
2. [[Mathematics#topic-reference]]
3. [[Worked-Examples]]
4. [[Implementation-Notes#diagnostics]]

You will know which claims are theoretical, which are operational, which formulas are sourced, and which diagnostics support falsification.

---

## Implementation Route

Read:

1. [[Implementation-Notes]]
2. [[Hypothesis-Surface-Basics#the-basic-object]]
3. [Anti-masking is load-bearing](Gibbs-Sampling-and-Anti-Masking#anti-masking-is-load-bearing)
4. [[Glossary#diagnostics]]

You will understand the pipeline state, invariant checks, and diagnostics well enough to inspect or extend the implementation.

---

## If You Are Lost

Use this lookup:

| If the confusing word is... | Go to |
|-----------------------------|-------|
| fiber, void, torsion, residue | [[Glossary]] |
| confidence, anti-masking, sigma | [[Hypothesis-Surface-Basics]] |
| cliff, channel, transport | [[Directed-Integration-under-Observer-Bounds]] |
| MaxEnt, Gibbs-like weights, beta, information gain | [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking) |
| fuzzy FTC, observer residual | [[Fuzzy-FTC-and-Observer-Bounds]] |

If you are reading the PDF and know the section number, use [[Paper-Map]].
