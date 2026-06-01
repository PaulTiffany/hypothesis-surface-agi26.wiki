# Mathematics: The Formal Backbone

> **Quick Scan**
> **For**: Reviewers, researchers, and implementers trying to decode the dense theoretical sections.
> **Time to first insight**: 5 minutes.
> **Prerequisites**: Algebra and basic probability. Linear algebra helps.
> **Core claim**: The math explains why bounded agents must integrate, why integration leaves residue, and why successful integration forces Jaynes MaxEnt-style coherent sampling.

---

## What This Section Covers

The paper has four main mathematical moves:

1. **Geometric forcing**: As claim conflict density rises, the cost of continued differentiation diverges.
2. **Channel formation**: Under bounded resources, ill-conditioned claim combinations are suppressed and a smaller set of feasible directions remains.
3. **Fuzzy fundamental theorem**: Differentiation and integration are dual, but under bounded observation they are not exact inverses.
4. **MaxEnt characterization**: Once greedy integration exhausts local improvement, continued progress requires coherent sampling over hypotheses.

---

## The Pipeline in Mathematical Terms

```mermaid
graph TD
    A[Claims] --> B[Fibers]
    B --> C[Conflict matrix]
    C --> D[Channel projector]
    D --> E[Directed transport]
    E --> F[Voids + certs]
    F --> G[Hypotheses]
    G --> H[MaxEnt weights]
```

The surface begins with claim-fiber pairs. Claim interactions form a matrix. The matrix determines which directions are feasible for integration. Stable directions accumulate into directed transport. When greedy transport saturates, the next operator is sampling.

---

## Learning Path

### Stage 1: The Surface

- [[Hypothesis-Surface-Basics]]
- [[Worked-Examples#example-1-confidence-propagation]]
- [[Worked-Examples#example-2-anti-masking]]

Focus: what the objects are and how the invariants work.

### Stage 2: Integration Is Forced

- [[Directed-Integration-under-Observer-Bounds]]
- [[Worked-Examples#example-3-the-feasibility-cliff]]
- [[Worked-Examples#example-4-directed-vs-diffusive-transport]]

Focus: why a bounded agent cannot keep differentiating forever.

### Stage 3: Integration Is Productive But Imperfect

- [[Fuzzy-FTC-and-Observer-Bounds]]
- [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking)
- [[Worked-Examples#example-5-maxent-weights]]

Focus: why a residual remains and why sampling becomes necessary.

---

## Topic Reference

- **Claim-fiber pairs** (Section 3.1): what makes a claim an epistemic object.
- **Anti-masking** (Section 3.2): how the system prevents overstatement.
- **Void cartography** (Section 3.3): how gaps become research actions.
- **Forcing condition** (Section 4.1): why conflict makes endless differentiation too expensive.
- **Claim interaction geometry** (Section 4.2): how claim interference defines the channel projector.
- **Resource-bounded selection** (Section 4.3): why near-singular claim combinations are attenuated.
- **Directed transport** (Section 4.4): how stable channels accumulate progress.
- **MaxEnt sampling** (Section 4.5): why greedy integration eventually gives way to Gibbs-like finite-temperature sampling.
- **Diagnostic symmetry** (Section 4.6): how `rho_hat` and `mu` bracket the epistemic cycle.
- **Fuzzy FTC** (Section 4.7): why bounded observation leaves residue.

---

## Notation Cheat Sheet

- `C_i`: claim `i`.
- `f_i`: fiber attached to claim `i`.
- `sigma_i`: internal confidence.
- `r_i`: observation resolution.
- `W_i`: witness set.
- `mu`: masking rate.
- `chi`: frontier churn.
- `rho_hat`: collapse/regime diagnostic from prior work.
- `Gamma_tilde`: claim interaction matrix.
- `T_t`: channel projector.
- `J_T`: cumulative epistemic transport.
- `IG(h)`: expected information gain of hypothesis `h`.
- `beta`: inverse epistemic temperature.
- `rho_O` or `kappa_O`: observer-bounded residual.

---

## What This Is Not

This wiki is not a full proof appendix. It is an intuition and worked-example companion. The paper and supplementary proofs carry the formal claims; the wiki helps readers see what those claims mean operationally.

---

## See Also

- [[Directed-Integration-under-Observer-Bounds]]
- [[Fuzzy-FTC-and-Observer-Bounds]]
- [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking)
- [[Worked-Examples]]

