# Reviewer Guide

> **Quick Scan**
> **Purpose**: Surface the paper's claims, evidence hooks, and likely review questions.
> **Use when**: You are assessing novelty, rigor, implementation fit, or falsifiability.
> **Best companion pages**: [[Claim-Evidence-Map]], [[Reference-Companion-Map]], [[Wiki-as-Void-Cartography]], [[Benchmarks-and-Cross-Runs]], [[Mathematics]], [[Worked-Examples]], [[Implementation-Notes]].

---

## What To Check First

```mermaid
flowchart LR
    C[Core claim] --> E[Evidence hook]
    E --> S[Source page]
    S --> R[Review question]
    R --> F[Falsification hook]
```

- **Contribution**: [[Home#what-this-wiki-does]], then [[Mathematics#what-this-section-covers]].
- **Load-bearing invariants**: [[Hypothesis-Surface-Basics#the-three-invariants]].
- **Forced integration**: [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]].
- **Measured quantities**: [[Implementation-Notes#diagnostics]], then [[Glossary#diagnostics]].
- **Formula sources**: [[Wiki-Index#formula-index]].
- **Section 7 companion references**: [[Reference-Companion-Map]].
- **Concrete examples**: [[Worked-Examples#worked-example-just-adding-one-role]], then [[Worked-Examples#mutation-style-countercases]].
- **Meta-example**: [[Wiki-as-Void-Cartography]].
- **Benchmark scope**: [[Benchmarks-and-Cross-Runs]].
- **Falsification hooks**: [[Implementation-Notes#falsification-hooks]].
- **Claim-by-claim evidence**: [[Claim-Evidence-Map]].

---

## Core Claims

1. A resource-bounded agent faces a feasibility cliff when claim interactions become too conflict-dense.
2. The Hypothesis Surface is a typed workspace that separates claims from evidential fibers.
3. No bare claims, anti-masking, and certificate classification act as integrability conditions.
4. Voids and certificates are not just diagnostics; they generate research actions.
5. Differentiation and integration are dual but not inverse under bounded observation.
6. Successful greedy integration eventually forces Jaynes MaxEnt-style coherent sampling over hypotheses.

For a direct claim-to-evidence route, use [[Claim-Evidence-Map]].

---

## Evidence Hooks

- **Formal bound**: [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]]. Inspect Eq. `eq:k-scaling` and Section 4.1.
- **Invariant effect**: [[Hypothesis-Surface-Basics#the-three-invariants]]. Inspect the ablation table and masking-rate results.
- **Anti-masking**: [[Worked-Examples#example-2-anti-masking]]. Inspect Eq. `eq:anti-masking`, `mu`, and the ablation.
- **Transport behavior**: [[Worked-Examples#example-4-directed-vs-diffusive-transport]]. Inspect Proposition `prop:transport` and the cycle sweep.
- **MaxEnt transition**: [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking). Inspect Proposition `prop:gibbs`, Jaynes 1957, and finite-temperature study.
- **Observer residue**: [[Fuzzy-FTC-and-Observer-Bounds]]. Inspect Figure 2, Theorem 1, and the companion proof.
- **Discussion anchors**: [[Reference-Companion-Map]]. Inspect the Section 7 cite pairs before treating the discussion paragraphs as loose analogy.

---

## Section 7 Reference Companions

The Section 7 trade names are intentionally paired with companion sources. The trade references preserve lineage; the companions give reviewers a source to inspect for the exact claim being used.

Use [[Reference-Companion-Map#section-7-cite-pairs]] for:

- `goertzel2010cosmist` + `goertzel2014cognitive` + `more2013transhumanist`: cognitive synergy and obsolete-the-dilemma framing.
- `deutsch2011infinity` + `elton2020deutsch`: hard-to-vary redefinitions.
- `kisliuk1998seize` + `hill2002kisliukreview`: reflexive ethnomusicography.
- `cummings2025hidden` + `milan2016data`: data activism.
- `hughes2004citizen` + `hughes2012politics`: democratic or technoprogressive governance.

---

## Likely Reviewer Concerns

**Concern: Is this just prompt engineering?**

The implementation lens is mechanism-level: claim extraction, fibers, certificates, void maps, anti-masking, and diagnostics. See [[Implementation-Notes#pipeline-loop]].

**Concern: Are the mathematical objects implemented directly?**

The wiki separates the formal account from the instrumented pipeline. See [[Mathematics#what-this-is-not]] and [[Implementation-Notes#formal-vs-operational-layer]].

**Concern: Are benchmark citations implying leaderboard claims?**

No. The benchmark-facing artifacts are operational composition checks, not task-score claims. See [[Benchmarks-and-Cross-Runs]].

**Concern: Are the examples cherry-picked?**

The worked examples are explanatory calculations, not evidence claims. The role example gives a falsifiable sniff test for Eq. `eq:k-scaling`, and the countercases say when the example should fail. See [[Worked-Examples#worked-example-just-adding-one-role]] and [[Worked-Examples#mutation-style-countercases]].

**Concern: Why is the wiki relevant to the paper?**

The wiki is itself a void-cartography artifact: reviewer confusion becomes named gaps, pages, examples, and countercases. See [[Wiki-as-Void-Cartography]].

**Concern: What is falsifiable?**

The paper gives mechanism-level falsification hooks: anti-masking should prevent divergence under channel-regime conditions; certificates should not decrease across cycles; directed transport should not appear when invariants fail. The wiki adds mutation-style countercases to keep the worked examples testable. See [[Implementation-Notes#falsification-hooks]] and [[Worked-Examples#mutation-style-countercases]].

---

## Fast Review Path

1. Read [[Hypothesis-Surface-Basics]] for the object.
2. Read [[Worked-Examples#worked-example-just-adding-one-role]] for the practical forcing-law intuition.
3. Read [[Directed-Integration-under-Observer-Bounds]] for the formal forcing law.
4. Read [[Implementation-Notes]] for what the deterministic pipeline actually tracks.
