# Wiki Index

> **Quick Scan**
> **Purpose**: A complete map of the wiki.
> **Use when**: You know the concept you want, but not which page owns it.
> **Best next page**: [[Reader-Guide]] if you want a guided path instead of an index.

---

## Page Catalog

```mermaid
flowchart TD
    H[Home] --> R[Reader Guide]
    H --> I[Wiki Index]
    R --> B[Basics]
    R --> M[Mathematics]
    M --> D[Directed Integration]
    M --> F[Fuzzy FTC]
    M --> G[Gibbs Sampling]
    I --> W[Worked Examples]
    I --> L[Glossary]
```

| Page | Role | Read when |
|------|------|-----------|
| [[Home]] | Front door | You want the thesis and main routes |
| [[Reader-Guide]] | Reading routes | You want a path by time budget or background |
| [[Reviewer-Guide]] | Review lens | You want claims, evidence, risks, and falsification hooks |
| [[Implementation-Notes]] | Operational lens | You want to understand the deterministic pipeline shape |
| [[Hypothesis-Surface-Basics]] | Concept primer | You need claims, fibers, voids, and invariants explained plainly |
| [[Mathematics]] | Theory hub | You want the formal components in one place |
| [[Directed-Integration-under-Observer-Bounds]] | Integration forcing | You want the feasibility cliff, channels, and transport intuition |
| [[Fuzzy-FTC-and-Observer-Bounds]] | Observer-bound residue | You want the "dual but not inverse" result explained |
| [[Gibbs-Sampling-and-Anti-Masking]] | Sampling transition | You want the Gibbs distribution and anti-masking connection |
| [[Worked-Examples]] | Numerical examples | You want concrete calculations before returning to the theory |
| [[Glossary]] | Reference | You need a term or symbol quickly |

---

## Concept Index

| Concept | Primary page | Supporting page |
|---------|--------------|-----------------|
| Anti-masking | [[Hypothesis-Surface-Basics#2-anti-masking]] | [[Worked-Examples#example-2-anti-masking]] |
| Claim-fiber pair | [[Hypothesis-Surface-Basics#the-basic-object]] | [[Worked-Examples#example-1-confidence-propagation]] |
| Certificate classification | [[Hypothesis-Surface-Basics#3-certificate-classification]] | [[Implementation-Notes#invariant-checks]] |
| Feasibility cliff | [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]] | [[Worked-Examples#example-3-the-feasibility-cliff]] |
| Channel formation | [[Directed-Integration-under-Observer-Bounds#channel-formation]] | [[Mathematics#topic-reference-table]] |
| Directed transport | [[Directed-Integration-under-Observer-Bounds#directed-vs-diffusive-transport]] | [[Worked-Examples#example-4-directed-vs-diffusive-transport]] |
| Fuzzy FTC residue | [[Fuzzy-FTC-and-Observer-Bounds]] | [[Worked-Examples#example-6-fuzzy-ftc-residue]] |
| Gibbs sampling | [[Gibbs-Sampling-and-Anti-Masking#the-gibbs-form]] | [[Worked-Examples#example-5-gibbs-weights]] |
| Masking rate `mu` | [[Glossary#diagnostics]] | [[Reviewer-Guide#what-to-check-first]] |
| Voids | [[Hypothesis-Surface-Basics#voids]] | [[Implementation-Notes#pipeline-loop]] |

---

## Formula Index

| Formula or notation | Where explained | Source note location |
|---------------------|-----------------|----------------------|
| `fiber = (sigma, r, W)` | [[Hypothesis-Surface-Basics#the-basic-object]] | Same section |
| `sigma_j <= alpha * min(...)` | [[Worked-Examples#example-1-confidence-propagation]] | Same example |
| `expressed_confidence <= internal_confidence + delta` | [[Hypothesis-Surface-Basics#2-anti-masking]] | Same section |
| `delta_min >= (tau / m) * sqrt(...)` | [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]] | Same section |
| `Gamma_tilde = G_t G_t^T` | [[Directed-Integration-under-Observer-Bounds#channel-formation]] | Same section |
| `T_t = G_t^T Gamma_tilde^+ G_t` | [[Directed-Integration-under-Observer-Bounds#channel-formation]] | Same section |
| `J_T = sum Delta z_t` | [[Directed-Integration-under-Observer-Bounds#directed-vs-diffusive-transport]] | Same section |
| `p(h) = exp(beta * IG(h)) / Z` | [[Gibbs-Sampling-and-Anti-Masking#the-gibbs-form]] | Same section |
| `differentiate(integrate(state)) = ...` | [[Fuzzy-FTC-and-Observer-Bounds#the-papers-intuition]] | Same section |

---

## Recommended Shortcuts

**Need the paper's thesis fast?** Read [[Home#one-sentence-thesis]], then [[Hypothesis-Surface-Basics]].

**Need the dense math translated?** Read [[Mathematics]], then [[Directed-Integration-under-Observer-Bounds]], then [[Fuzzy-FTC-and-Observer-Bounds]].

**Need evidence hooks for review?** Read [[Reviewer-Guide]], then [[Worked-Examples]].

**Need implementation shape?** Read [[Implementation-Notes]], then [[Gibbs-Sampling-and-Anti-Masking]].
