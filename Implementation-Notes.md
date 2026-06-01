# Implementation Notes

> **Quick Scan**
> **Purpose**: Translate the wiki theory into the shape of an inspectable pipeline.
> **Use when**: You want to understand what an implementation must store, check, emit, and measure.
> **Related pages**: [[Hypothesis-Surface-Basics]], [[Worked-Examples]], [[Glossary]].

---

## Pipeline Loop

The operational loop is:

```text
document -> claims -> fibers -> conflicts -> certificates + voids -> hypotheses -> anti-masked report
```

This corresponds to the paper's deterministic pipeline: extract claims, attach fibers, propagate confidence, score conflicts, classify certificates, map voids, rank hypotheses, and calibrate emitted language.

```mermaid
flowchart LR
    D[Document] --> C[Claims]
    C --> F[Fibers]
    F --> X[Conflict scores]
    X --> K[Certificates]
    X --> V[Voids]
    K --> H[Hypotheses]
    V --> H
    H --> A[Anti-masked report]
```

---

## State Objects

- **Claim**: text, id, dependencies. Gives the surface vertices.
- **Fiber**: confidence `sigma`, resolution `r`, witnesses `W`. Prevents bare assertions.
- **Certificate**: claim pair or region, type, confidence. Records impossibility structure.
- **Void**: neighboring claims, missing evidence type, confidence threshold. Turns absence into a research target.
- **Hypothesis**: source, rank, expected information gain, fiber. Emits testable next actions.

---

## Invariant Checks

- **No bare claims**: every claim id has a fiber. Failure means undefined epistemic objects enter the surface.
- **Anti-masking**: expressed confidence is no greater than internal confidence plus tolerance. Failure means the system sounds more certain than its evidence.
- **Certificate classification**: every impossibility is torsion or non-torsion. Failure means the system cannot decide whether evidence can resolve the obstruction.

Formula source for anti-masking: main paper Section 3.2 / Eq. `eq:anti-masking`.

---

## Diagnostics

- **`mu`**: masking rate. Detects overstatement in emitted hypotheses.
- **`chi`**: frontier churn. Detects unstable frontier membership.
- **`rho_hat`**: collapse/regime diagnostic from prior work. Detects proximity to the conflict cliff.
- **Certificate count**: typed impossibilities. Checks obstruction behavior across cycles.
- **Void count**: structured gaps. Checks whether integration is filling or sharpening the surface.

---

## Formal vs. Operational Layer

The formal layer explains why integration is forced and why residue remains under bounded observation. The operational layer implements cheap, deterministic approximations:

- lexical or structural claim extraction,
- heuristic conflict scoring,
- certificate typing,
- void mapping,
- language calibration for anti-masking,
- deterministic hypothesis ranking.

The wiki pages intentionally mark formulas with source notes so readers can distinguish paper equations from explanatory examples.

---

## Falsification Hooks

A useful implementation should make these checks easy:

1. Anti-masking holds, but integration still diverges under channel-regime conditions.
2. Certificates decrease across cycles when the theory predicts irreversibility.
3. Directed transport appears even when invariants are disabled.
4. Finite-temperature sampling is uniformly worse than greedy across domains and seeds.

These hooks mirror the paper's falsification criteria and keep the framework from becoming only a vocabulary.

---

## Implementation Reading Path

1. [[Hypothesis-Surface-Basics#the-basic-object]]
2. [[Hypothesis-Surface-Basics#the-three-invariants]]
3. [Anti-masking is load-bearing](Gibbs-Sampling-and-Anti-Masking#anti-masking-is-load-bearing)
4. [[Worked-Examples#example-2-anti-masking]]
5. [[Glossary#diagnostics]]
