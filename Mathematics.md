# Mathematics: The Formal Backbone

> **Quick Scan**
> **For**: Reviewers, researchers, and implementers trying to decode the dense theoretical sections.
> **Time to first insight**: 5 minutes.
> **Prerequisites**: Algebra and basic probability. Linear algebra helps.
> **Core claim**: The math explains why bounded agents must integrate, why integration leaves residue, and why successful integration forces coherent sampling.

---

## What This Section Covers

The paper has four main mathematical moves:

1. **Geometric forcing**: As claim conflict density rises, the cost of continued differentiation diverges.
2. **Channel formation**: Under bounded resources, ill-conditioned claim combinations are suppressed and a smaller set of feasible directions remains.
3. **Fuzzy fundamental theorem**: Differentiation and integration are dual, but under bounded observation they are not exact inverses.
4. **Gibbs characterization**: Once greedy integration exhausts local improvement, continued progress requires coherent sampling over hypotheses.

---

## The Pipeline in Mathematical Terms

```mermaid
graph TD
    A[Claims C_i] --> B[Fibers sigma_i, r_i, W_i]
    B --> C[Conflict matrix Gamma_tilde]
    C --> D[Channel projector T_t]
    D --> E[Directed transport J_T]
    E --> F[Voids and certificates]
    F --> G[Hypothesis set H]
    G --> H[Gibbs distribution over hypotheses]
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
- [[Gibbs-Sampling-and-Anti-Masking]]
- [[Worked-Examples#example-5-gibbs-weights]]

Focus: why a residual remains and why sampling becomes necessary.

---

## Topic Reference Table

| Topic | Core Question | Paper Location | Intuition |
|-------|---------------|----------------|-----------|
| Claim-fiber pairs | What is an epistemic object? | Section 3.1 | A claim must carry support, precision, and witnesses |
| Anti-masking | How do we prevent overstatement? | Section 3.2 | The system may hedge but may not bluff |
| Void cartography | How does the system ask new questions? | Section 3.3 | Gaps in the surface become research actions |
| Forcing condition | Why must integration happen? | Section 4.1 | Conflict makes joint differentiation too expensive |
| Channel projector | Where can integration proceed? | Section 4.1 | Badly conditioned directions are suppressed |
| Directed transport | How does integration accumulate? | Section 4.3 | Stable channels add; unstable steps cancel |
| Gibbs sampling | Why not stay greedy forever? | Section 4.4 | Greedy fills local voids, then must sample |
| Fuzzy FTC | Why is there residue? | Section 4.5 | Bounded observation loses information |

---

## Notation Cheat Sheet

| Symbol | Meaning |
|--------|---------|
| `C_i` | claim `i` |
| `f_i` | fiber attached to claim `i` |
| `sigma_i` | internal confidence |
| `r_i` | observation resolution |
| `W_i` | witness set |
| `mu` | masking rate |
| `chi` | frontier churn |
| `rho_hat` | collapse/regime diagnostic from prior work |
| `Gamma_tilde` | claim interaction matrix |
| `T_t` | channel projector |
| `J_T` | cumulative epistemic transport |
| `IG(h)` | expected information gain of hypothesis `h` |
| `beta` | inverse epistemic temperature |
| `rho_O` or `kappa_O` | observer-bounded residual |

---

## What This Is Not

This wiki is not a full proof appendix. It is an intuition and worked-example companion. The paper and supplementary proofs carry the formal claims; the wiki helps readers see what those claims mean operationally.

---

## See Also

- [[Directed-Integration-under-Observer-Bounds]]
- [[Fuzzy-FTC-and-Observer-Bounds]]
- [[Gibbs-Sampling-and-Anti-Masking]]
- [[Worked-Examples]]

