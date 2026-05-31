# Hypothesis Surface Basics

> **Quick Scan**
> **Core idea**: A hypothesis surface is a typed workspace for autonomous research.
> **Plain version**: It is a map of what the system claims, what supports each claim, which claims conflict, and which gaps should be investigated next.
> **Time to first insight**: 5 minutes.
> **Read after**: [[Home]].

---

## The Problem

Most systems collapse epistemic status into a single confidence number:

> "I am 80 percent sure."

The paper argues that this is too flat. Two claims can both have confidence 0.8 while living in very different epistemic situations:

- One claim may sit on many independent witnesses.
- Another may depend on one fragile premise.
- A third may be near an unresolved contradiction.
- A fourth may be surrounded by missing evidence.

The hypothesis surface keeps those situations separate.

---

## The Basic Object

A claim never appears alone. It appears as a claim-fiber pair:

```text
(claim, fiber)
```

Formula source: main paper, Section 3.1, Definition 2 (`def:h1`).

The fiber records:

```text
fiber = (sigma, r, W)
```

Formula source: main paper, Section 3.1, Definition 2 (`def:h1`).

| Symbol | Meaning | Plain-language role |
|--------|---------|---------------------|
| `sigma` | internal confidence | How much support the claim currently has |
| `r` | resolution | How precise the observation is |
| `W` | witness set | What evidence or sources support it |

This is why the first invariant is "no bare claims." A claim without a fiber is not merely weak. It is undefined inside the framework.

```mermaid
flowchart LR
    C[Claim] --> F[Fiber]
    F --> S[Hypothesis Surface]
    S --> V[Voids]
    S --> K[Certificates]
    V --> H[New Hypotheses]
    K --> H
```

The surface is built from claim-fiber pairs. Voids and certificates then point the system toward new hypotheses.

---

## The Three Invariants

### 1. No Bare Claims

Every claim must carry a fiber.

**Intuition**: A research note without source, confidence, or resolution cannot be integrated with anything else. It may be text, but it is not an epistemic object.

### 2. Anti-Masking

Expressed confidence cannot exceed internal confidence by more than a tolerance:

```text
expressed_confidence <= internal_confidence + delta
```

Formula source: main paper, Section 3.2, Invariant 2 / Eq. `eq:anti-masking`.

**Intuition**: The system may hedge, but it may not bluff.

### 3. Certificate Classification

Every impossibility must be classified as:

- **Torsion**: structural and permanent under the current framing.
- **Non-torsion**: contingent and evidence-revisable.

**Intuition**: "This cannot work because of a structural obstruction" and "this cannot work until we get better evidence" require different research actions.

---

## Voids

A void is a structured gap. It can occur when:

- adjacent claims exist, but the region between them has no claim, or
- claims exist, but their fibers are too weak.

Voids are not just "unknowns." They are unknowns with neighbors. That makes them operational: the system can ask what evidence would fill or reshape them.

---

## Worked Mini-Example

Suppose the surface contains two claims:

```text
C1: The pipeline reduces masking to zero.
fiber(C1): sigma = 0.92, witnesses = {ablation table}

C2: The same pipeline transfers across domains.
fiber(C2): sigma = 0.55, witnesses = {small transfer study}
```

There is no direct contradiction. But there is a void:

```text
V1: What mechanism explains cross-domain transfer?
```

The surface can generate hypotheses from the void:

- Boundary extrapolation: "Lexical conflict features may transfer because domain-specific vocabulary is filtered before conflict scoring."
- Obstruction dual: "Transfer may fail in domains where polarity markers invert."

Both new hypotheses enter with low confidence and their own fibers. The void is not magically solved. It becomes structured enough to investigate.

---

## Common Pitfalls

**Pitfall: Treating fibers as metadata only.**

Fibers are load-bearing. Confidence propagation, anti-masking, and hypothesis ranking all depend on them.

**Pitfall: Treating torsion as a synonym for conflict.**

Torsion is a structural obstruction. A normal disagreement may be non-torsion if new evidence can dissolve it.

**Pitfall: Treating voids as missing text.**

A void is not just an absent paragraph. It is a gap located by the surrounding claim structure.

---

## See Also

- [[Worked-Examples#example-1-confidence-propagation]]
- [[Worked-Examples#example-2-anti-masking]]
- [[Directed-Integration-under-Observer-Bounds]]

