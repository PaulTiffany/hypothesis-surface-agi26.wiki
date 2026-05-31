# The Hypothesis Surface Wiki

> **Quick Scan**
> **For**: AGI reviewers, researchers, implementers, and readers who want the paper's dense theoretical sections unpacked.
> **Time to first insight**: 5 minutes. Start with [[Reader-Guide]] or jump to [[Wiki-Index]].
> **Prerequisites**: Basic comfort with uncertainty, constraints, and hypothesis generation. The math pages explain the rest.
> **Paper**: *The Hypothesis Surface: An Operational Epistemology for Autonomous Research*.

---

## Start Here

| If you are... | Start with | What you get |
|---------------|------------|--------------|
| New to the paper | [[Reader-Guide]] | A short route through the wiki by background and time budget |
| Reviewing the submission | [[Reviewer-Guide]] | Claims, evidence hooks, falsification criteria, and where the wiki explains them |
| Looking for a topic | [[Wiki-Index]] | A full page-by-page index with purpose and prerequisites |
| Implementing the pipeline | [[Implementation-Notes]] | Operational loop, invariants, diagnostics, and likely extension points |
| Stuck on notation | [[Glossary]] | Definitions for symbols, diagnostics, and core terms |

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
- [[Glossary]]
- [[Worked-Examples]]

You should come away knowing what the surface contains, why every claim needs a fiber, and how voids become research questions.

### Stage 2: The Forcing Law

Read these next if you want to understand why integration is not optional.

- [[Mathematics]]
- [[Directed-Integration-under-Observer-Bounds]]

You should come away knowing why conflict density creates a feasibility cliff, why channel formation matters, and why bounded agents move from differentiation to integration.

### Stage 3: The Hard Results

Read these if you want the paper's dense theoretical sections translated into intuition and examples.

- [[Fuzzy-FTC-and-Observer-Bounds]]
- [[Gibbs-Sampling-and-Anti-Masking]]

You should come away knowing why integration and differentiation are dual but not inverse, why a residue remains under bounded observation, and why successful greedy integration eventually forces coherent sampling.

---

## How the Pieces Connect

```mermaid
graph TD
    A[Input document] --> B[Extract claims]
    B --> C[Attach fibers]
    C --> D[Score claim conflicts]
    D --> E[Emit typed certificates]
    D --> F[Map voids]
    E --> G[Generate hypotheses]
    F --> G
    G --> H[Apply anti-masking]
    H --> I[Rank research actions]
    I --> J[Update surface]
    J --> D
```

The central loop is simple: extract claims, attach epistemic status, find conflicts and gaps, generate hypotheses, and only state them with confidence the evidence can support.

---

## Page Map

| Page | Core Question | Best For |
|------|---------------|----------|
| [[Wiki-Index]] | What pages exist and when should I read them? | Everyone |
| [[Reader-Guide]] | What path should I follow? | First-time readers |
| [[Reviewer-Guide]] | What should a reviewer inspect first? | Reviewers |
| [[Implementation-Notes]] | How does the paper become a pipeline? | Implementers |
| [[Hypothesis-Surface-Basics]] | What is a hypothesis surface? | First-time readers |
| [[Mathematics]] | What are the main theoretical components? | Reviewers and researchers |
| [[Directed-Integration-under-Observer-Bounds]] | Why must bounded agents integrate? | Theory readers |
| [[Fuzzy-FTC-and-Observer-Bounds]] | Why does re-differentiation leave a residue? | Dense proof sections |
| [[Gibbs-Sampling-and-Anti-Masking]] | Why does successful integration force sampling? | Active inference readers |
| [[Worked-Examples]] | How do the quantities behave numerically? | Implementers and reviewers |
| [[Glossary]] | What do the terms mean? | Everyone |

---

## One-Sentence Thesis

A bounded autonomous researcher needs a typed workspace where every claim carries evidence, overstatement is forbidden, impossibilities are classified, and gaps in the resulting geometry become the next hypotheses.

