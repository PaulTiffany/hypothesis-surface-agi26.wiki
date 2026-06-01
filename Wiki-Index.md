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
    M --> G[MaxEnt Sampling]
    I --> W[Worked Examples]
    I --> V[Wiki as Void Cartography]
    I --> B2[Benchmarks and Cross-Runs]
    I --> C[Reference Companion Map]
    I --> L[Glossary]
```

- [[Home]]: front door, thesis, and main routes.
- [[Paper-Map]]: paper-section-to-wiki bridge.
- [[Claim-Evidence-Map]]: major claims linked to evidence hooks and examples.
- [[Reader-Guide]]: reading paths by time budget and background.
- [[Reviewer-Guide]]: claims, evidence hooks, risks, and falsification checks.
- [[Wiki-as-Void-Cartography]]: meta-example showing the wiki itself as a void-cartography artifact.
- [[Benchmarks-and-Cross-Runs]]: benchmark-facing citations, Come cross-runs, and honest scope boundaries.
- [[Reference-Companion-Map]]: Section 7 cite pairs, trade-lineage sources, and academic companion anchors.
- [[Implementation-Notes]]: deterministic pipeline shape and state objects.
- [[Hypothesis-Surface-Basics]]: claims, fibers, voids, and invariants in plain language.
- [[Mathematics]]: formal components in one place.
- [[Directed-Integration-under-Observer-Bounds]]: feasibility cliff, channels, and transport.
- [[Fuzzy-FTC-and-Observer-Bounds]]: the "dual but not inverse" result.
- [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking): Jaynes MaxEnt distribution and anti-masking connection.
- [[Worked-Examples]]: centerpiece role example and concrete calculations before returning to theory.
- [[Glossary]]: quick term and symbol reference.

---

## Concept Index

- **Anti-masking**: [[Hypothesis-Surface-Basics#2-anti-masking]], then [[Worked-Examples#example-2-anti-masking]].
- **Claim-fiber pair**: [[Hypothesis-Surface-Basics#the-basic-object]], then [[Worked-Examples#example-1-confidence-propagation]].
- **Just one more role**: [[Worked-Examples#worked-example-just-adding-one-role]], then [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]].
- **Countercases**: [[Worked-Examples#mutation-style-countercases]], then [[Implementation-Notes#falsification-hooks]].
- **Wiki as void cartography**: [[Wiki-as-Void-Cartography]], then [[Hypothesis-Surface-Basics#voids]].
- **Benchmarks and cross-runs**: [[Benchmarks-and-Cross-Runs]], then [[Implementation-Notes#formal-vs-operational-layer]].
- **Certificate classification**: [[Hypothesis-Surface-Basics#3-certificate-classification]], then [[Implementation-Notes#invariant-checks]].
- **Feasibility cliff**: [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]], then [[Worked-Examples#example-3-the-feasibility-cliff]].
- **Channel formation**: [[Directed-Integration-under-Observer-Bounds#channel-formation]], then [[Mathematics#topic-reference]].
- **Directed transport**: [[Directed-Integration-under-Observer-Bounds#directed-vs-diffusive-transport]], then [[Worked-Examples#example-4-directed-vs-diffusive-transport]].
- **Fuzzy FTC residue**: [[Fuzzy-FTC-and-Observer-Bounds]], then [[Worked-Examples#example-6-fuzzy-ftc-residue]].
- **MaxEnt sampling**: [MaxEnt form](Gibbs-Sampling-and-Anti-Masking#the-maxent-form), then [[Worked-Examples#example-5-maxent-weights]].
- **Cognitive synergy**: [[Reference-Companion-Map#section-7-cite-pairs]], then [[Glossary#discussion-terms]].
- **Hard-to-vary criterion**: [[Reference-Companion-Map#section-7-cite-pairs]], then [[Worked-Examples#example-8-section-7-cite-pair-trace]].
- **Data activism**: [[Reference-Companion-Map#section-7-cite-pairs]], then [[Hypothesis-Surface-Basics#voids]].
- **Masking rate `mu`**: [[Glossary#diagnostics]], then [[Reviewer-Guide#what-to-check-first]].
- **Voids**: [[Hypothesis-Surface-Basics#voids]], then [[Implementation-Notes#pipeline-loop]].
- **Full surface cycle**: [[Worked-Examples#example-7-one-cycle-through-the-surface]].

---

## Formula Index

- `fiber = (sigma, r, W)`: [[Hypothesis-Surface-Basics#the-basic-object]].
- `sigma_j <= alpha * min(...)`: [[Worked-Examples#example-1-confidence-propagation]].
- `expressed_confidence <= internal_confidence + delta`: [[Hypothesis-Surface-Basics#2-anti-masking]].
- `delta_min >= (tau / m) * sqrt(...)`: [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]].
- `Gamma_tilde = G_t G_t^T`: [[Directed-Integration-under-Observer-Bounds#channel-formation]].
- `T_t = G_t^T Gamma_tilde^+ G_t`: [[Directed-Integration-under-Observer-Bounds#channel-formation]].
- `J_T = sum Delta z_t`: [[Directed-Integration-under-Observer-Bounds#directed-vs-diffusive-transport]].
- `p(h) = exp(beta * IG(h)) / Z`: [MaxEnt form](Gibbs-Sampling-and-Anti-Masking#the-maxent-form).
- `differentiate(integrate(state)) = ...`: [[Fuzzy-FTC-and-Observer-Bounds#the-papers-intuition]].

---

## Recommended Shortcuts

**Need the paper's thesis fast?** Read [[Home#one-sentence-thesis]], then [[Hypothesis-Surface-Basics]].

**Reading the PDF section by section?** Use [[Paper-Map]].

**Need the dense math translated?** Start with [[Worked-Examples#worked-example-just-adding-one-role]], then read [[Mathematics]], [[Directed-Integration-under-Observer-Bounds]], and [[Fuzzy-FTC-and-Observer-Bounds]].

**Need evidence hooks for review?** Read [[Reviewer-Guide]], then [[Worked-Examples]].

**Need the meta-example?** Read [[Wiki-as-Void-Cartography]].

**Need benchmark scope?** Read [[Benchmarks-and-Cross-Runs]].

**Need claim-by-claim support?** Read [[Claim-Evidence-Map]].

**Need Section 7 source support?** Read [[Reference-Companion-Map]].

**Need implementation shape?** Read [[Implementation-Notes]], then [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking).
