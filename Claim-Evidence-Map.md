# Claim Evidence Map

> **Quick Scan**
> **Purpose**: Tie each major claim to its explanation, evidence hook, worked example, and falsification angle.
> **Use when**: You want to assess the paper's argument without losing the thread across pages.
> **Best companion pages**: [[Reviewer-Guide]], [[Paper-Map]], [[Worked-Examples]].

---

## Argument Flow

```mermaid
flowchart TD
    A[Bounded agent] --> B[Feasibility cliff]
    B --> C[Forced integration]
    C --> D[Three invariants]
    D --> E[Stable surface]
    E --> F[Voids + certificates]
    F --> G[Hypotheses]
    E --> H[Sampling transition]
    E --> I[Boundary examples]
```

---

## Claims and Evidence

**Claim 1: Conflict forces integration.**

- Explanation: [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]].
- Evidence hook: Eq. `eq:k-scaling` and the critical value `rho = 1 / (k - 1)`.
- Worked example: [[Worked-Examples#worked-example-just-adding-one-role]], then [[Worked-Examples#example-3-the-feasibility-cliff]].
- Falsification angle: find inputs where the predicted cliff does not raise integration cost under bounded resources; see [[Worked-Examples#mutation-style-countercases]].

**Claim 2: A claim must carry a fiber.**

- Explanation: [[Hypothesis-Surface-Basics#the-basic-object]].
- Evidence hook: Definition 2 and Invariant 1 in paper Section 3.
- Worked example: [[Worked-Examples#example-1-confidence-propagation]].
- Falsification angle: show that unfibered claims can be integrated without losing confidence, witness, or resolution information.

**Claim 3: Anti-masking is load-bearing.**

- Explanation: [[Hypothesis-Surface-Basics#2-anti-masking]] and [Anti-masking is load-bearing](Gibbs-Sampling-and-Anti-Masking#anti-masking-is-load-bearing).
- Evidence hook: Eq. `eq:anti-masking`, masking rate `mu`, and the ablation where anti-masking is disabled.
- Worked example: [[Worked-Examples#worked-example-just-adding-one-role]], then [[Worked-Examples#example-2-anti-masking]].
- Falsification angle: show stable integration with overconfident emissions, or show `mu = 0` failing to improve integration behavior.

**Claim 4: Certificates and voids generate research actions.**

- Explanation: [[Hypothesis-Surface-Basics#voids]] and [[Implementation-Notes#pipeline-loop]].
- Evidence hook: certificate typing, void map, and hypothesis source distribution.
- Worked example: [[Worked-Examples#example-7-one-cycle-through-the-surface]].
- Falsification angle: show that certificates and voids do not change hypothesis ranking or research direction.

**Claim 5: Integration is directed when channels are stable.**

- Explanation: [[Directed-Integration-under-Observer-Bounds#directed-vs-diffusive-transport]].
- Evidence hook: Proposition `prop:transport`, directed-vs-diffusive scaling, and cycle behavior.
- Worked example: [[Worked-Examples#example-4-directed-vs-diffusive-transport]].
- Falsification angle: observe directed transport without invariants, or diffusive behavior while all invariants hold.

**Claim 6: Differentiation and integration are dual but not inverse.**

- Explanation: [[Fuzzy-FTC-and-Observer-Bounds]].
- Evidence hook: Figure 2 and Theorem 1 in paper Section 4.7.
- Worked example: [[Worked-Examples#example-6-fuzzy-ftc-residue]].
- Falsification angle: show exact recovery under bounded observation with no observer residual.

**Claim 7: Successful greedy integration forces MaxEnt-style coherent sampling.**

- Explanation: [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking).
- Evidence hook: Proposition `prop:gibbs`, Eq. `eq:gibbs`, Jaynes 1957, and finite-temperature behavior.
- Worked example: [[Worked-Examples#example-5-maxent-weights]].
- Falsification angle: show greedy ranking never saturates, or finite-temperature sampling is uniformly worse across domains and seeds.

**Claim 8: Section 7 boundary examples instantiate the surface dynamics.**

- Explanation: [[Reference-Companion-Map#how-to-read-the-section-7-move]].
- Evidence hook: Section 7 cite pairs for cognitive synergy, hard-to-vary explanation, reflexive ethnomusicography, data activism, and technoprogressive governance.
- Worked example: [[Worked-Examples#example-8-section-7-cite-pair-trace]].
- Falsification angle: show that a discussion example does not map back to integration, voids, residue, anti-masking, or observer bounds.

---

## What This Map Is Not

This page is not a substitute for the paper's proof and evaluation sections. It is a navigation layer: it shows where each claim is explained, what evidence should be inspected, and which example helps readers build intuition.
