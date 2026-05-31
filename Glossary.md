# Glossary

> **Quick Scan**
> Use this page when a term in the paper feels overloaded. Definitions here are operational, not exhaustive.

---

## Core Terms

```mermaid
flowchart TD
    S[Hypothesis Surface] --> C[Claims]
    C --> F[Fibers]
    S --> V[Voids]
    S --> K[Certificates]
    K --> T[Torsion]
    K --> N[Non-torsion]
    S --> D[Diagnostics]
```

**Anti-masking**

The invariant that expressed confidence cannot exceed internal confidence by more than a tolerance. The system may hedge but may not bluff.

**Certificate**

A typed record that an impossibility or obstruction has been detected.

**Claim**

An assertion represented as a vertex or object on the hypothesis surface.

**Claim-fiber pair**

The basic unit of the surface: a claim together with its epistemic record.

**Differentiation**

The operation of decomposing a domain into claims, interactions, conflicts, and local measurements.

**Epistemic channel**

A direction in claim space where integration can proceed coherently under bounded resources.

**Fiber**

The epistemic record attached to a claim. In the paper it includes confidence `sigma`, resolution `r`, and witness set `W`.

**Frontier**

Claims that are neither grounded nor discarded. They are active uncertainty.

**Ground**

Claims with sufficiently strong support.

**Hypothesis surface**

A typed epistemic workspace that tracks claims, fibers, conflicts, certificates, voids, and generated hypotheses.

**Integration**

The operation of assembling local claim information into a coherent surface under invariants.

**Masking rate (`mu`)**

The fraction of emitted hypotheses whose expressed confidence exceeds internal confidence by more than tolerance.

**No bare claims**

The invariant that every claim must carry a fiber.

**Non-torsion**

A contingent obstruction. It may dissolve with new evidence or a better measurement.

**Observer bound**

A limit on what the agent can observe, represent, compute, or resolve.

**Residue**

The irreducible trace left because bounded integration and differentiation are not exact inverses.

**Torsion**

A structural obstruction that cannot be dissolved merely by adding more evidence inside the current framing.

**Void**

A structured gap in the surface. A void is an unknown located by neighboring claims and weak fibers.

---

## Diagnostics

**`rho_hat`**

The collapse or regime diagnostic inherited from prior work. It detects when constraint conflict approaches a feasibility cliff.

**`mu`**

The masking rate introduced in this paper. It detects whether integration is linguistically honest.

**`chi`**

Frontier churn. It measures instability in frontier membership.

---

## Mathematical Objects

**`Gamma_tilde`**

The claim interaction matrix. It records claim-on-claim interference.

**`T_t`**

The channel projector. It identifies directions where coherent integration can proceed.

**`J_T`**

Cumulative epistemic transport across `T` steps.

**`IG(h)`**

Expected information gain of hypothesis `h`.

**`beta`**

Inverse epistemic temperature in the Gibbs distribution. High beta is greedy; lower beta spreads probability mass.

---

## See Also

- [[Hypothesis-Surface-Basics]]
- [[Mathematics]]
- [[Worked-Examples]]

