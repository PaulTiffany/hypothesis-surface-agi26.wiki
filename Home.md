# The Hypothesis Surface Wiki

> **Quick Scan**
> **For**: AGI reviewers, researchers, implementers, and readers who want the paper's dense theoretical sections unpacked.
> **Time to first insight**: 5 minutes. Start with [[Reader-Guide]] or jump to [[Wiki-Index]].
> **Prerequisites**: Basic comfort with uncertainty, constraints, and hypothesis generation. The math pages explain the rest.
> **Paper**: *The Hypothesis Surface: An Operational Epistemology for Autonomous Research*.

---

## Start Here

- **New to the paper**: [[Reader-Guide]] gives short routes by time budget and background.
- **Reviewing the submission**: [[Reviewer-Guide]] collects claims, evidence hooks, and falsification checks.
- **Checking the argument**: [[Claim-Evidence-Map]] links each major claim to evidence and examples.
- **Seeing the meta-example**: [[Wiki-as-Void-Cartography]] explains the wiki itself as void cartography.
- **Checking benchmark scope**: [[Benchmarks-and-Cross-Runs]] separates cross-run artifacts from leaderboard claims.
- **Reading the PDF**: [[Paper-Map]] links each paper section to the right wiki page.
- **Looking for a topic**: [[Wiki-Index]] maps every page and concept.
- **Implementing the pipeline**: [[Implementation-Notes]] explains state objects, invariants, and diagnostics.
- **Stuck on notation**: [[Glossary]] defines the core terms and symbols.

---

## What This Wiki Does

The paper argues that a bounded research agent cannot keep splitting the world into more and more claims forever. At a critical conflict density, the cost of jointly managing those claims diverges. The agent must integrate: it must organize what it knows, track what remains unsupported, and generate the next research questions from the shape of that uncertainty.

This wiki explains that argument in operational terms.

- **Claims** are assertions the agent can inspect.
- **Fibers** are the epistemic records attached to claims: confidence, resolution, and witnesses.
- **Certificates** are typed impossibilities: structural torsion or contingent non-torsion.
- **Voids** are structured gaps in the surface.
- **Anti-masking** prevents the system from sounding more certain than its internal evidence allows.
- **Integration** turns a growing pile of claims into a navigable research state.

The goal is not to replace the paper. The goal is to make the theory readable, testable, and teachable.

---

## Recommended Reading Path

This is the compact route. For a richer route by role, see [[Reader-Guide]].

### Stage 1: The Object

Read these first if you want the idea without the formal machinery.

- [[Hypothesis-Surface-Basics]]
- [[Worked-Examples#worked-example-just-adding-one-role]]
- [[Glossary]]

You should come away knowing what the surface contains, why every claim needs a fiber, why "just one more" can hit a cliff, and how voids become research questions.

### Stage 2: The Forcing Law

Read these next if you want to understand why integration is not optional.

- [[Mathematics]]
- [[Directed-Integration-under-Observer-Bounds]]

You should come away knowing why conflict density creates a feasibility cliff, why channel formation matters, and why bounded agents move from differentiation to integration.

### Stage 3: The Hard Results

Read these if you want the paper's dense theoretical sections translated into intuition and examples.

- [[Fuzzy-FTC-and-Observer-Bounds]]
- [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking)

You should come away knowing why integration and differentiation are dual but not inverse, why a residue remains under bounded observation, and why successful greedy integration eventually forces Jaynes MaxEnt-style coherent sampling.

---

## How the Pieces Connect

```mermaid
graph TD
    A[Document] --> B[Claims]
    B --> C[Fibers]
    C --> D[Conflicts]
    D --> E[Certificates]
    D --> F[Map voids]
    E --> G[Hypotheses]
    F --> G
    G --> H[Anti-masking]
    H --> I[Rank]
    I --> J[Update surface]
    J --> D
```

The central loop is simple: extract claims, attach epistemic status, find conflicts and gaps, generate hypotheses, and only state them with confidence the evidence can support.

---

## Page Map

- [[Wiki-Index]]: complete page, concept, and formula map.
- [[Paper-Map]]: bridge from paper sections to wiki explanations.
- [[Claim-Evidence-Map]]: claims tied to evidence hooks and examples.
- [[Wiki-as-Void-Cartography]]: the wiki itself as a void-cartography artifact.
- [[Benchmarks-and-Cross-Runs]]: benchmark-facing citations and Come cross-run scope.
- [[Reader-Guide]]: routes by time budget and role.
- [[Reviewer-Guide]]: review questions, evidence hooks, and risks.
- [[Implementation-Notes]]: pipeline state, checks, and diagnostics.
- [[Hypothesis-Surface-Basics]]: claims, fibers, voids, and invariants.
- [[Mathematics]]: hub for the formal components.
- [[Directed-Integration-under-Observer-Bounds]]: feasibility cliff, channels, and transport.
- [[Fuzzy-FTC-and-Observer-Bounds]]: observer-bounded residue.
- [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking): sampling transition and confidence honesty.
- [[Worked-Examples]]: centerpiece role example, numerical examples, and traces.
- [[Glossary]]: terms and symbols.

---

## One-Sentence Thesis

A bounded autonomous researcher needs a typed workspace where every claim carries evidence, overstatement is forbidden, impossibilities are classified, and gaps in the resulting geometry become the next hypotheses.

