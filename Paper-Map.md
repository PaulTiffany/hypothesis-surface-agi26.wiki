# Paper Map

> **Quick Scan**
> **Purpose**: Map the AGI-26 paper sections to the wiki pages that unpack them.
> **Use when**: You are reading the PDF and want the matching intuition, examples, or implementation notes.
> **Best companion pages**: [[Wiki-Index]], [[Worked-Examples]], [[Reviewer-Guide]].

---

## Paper-to-Wiki Flow

```mermaid
flowchart TD
    A[Intro] --> B[Basics]
    B --> C[Invariants]
    C --> D[Directed integration]
    D --> E[Fuzzy FTC]
    D --> F[MaxEnt sampling]
    C --> G[Implementation]
    G --> H[Evaluation]
    H --> I[Reviewer guide]
```

---

## Section Map

**Abstract and Introduction**

Read [[Home]] for the one-sentence thesis, then [[Hypothesis-Surface-Basics]] for the claim-fiber surface, voids, and invariants.

**Section 2: Related Work**

Read [[Reviewer-Guide#likely-reviewer-concerns]] for how the wiki frames novelty, implementation scope, and possible review objections.

**Section 3.1: Axioms and Primitives**

Read [[Hypothesis-Surface-Basics#the-basic-object]] for claim-fiber pairs and [[Worked-Examples#example-1-confidence-propagation]] for confidence propagation.

**Section 3.2: Anti-Hallucination Invariants**

Read [[Hypothesis-Surface-Basics#the-three-invariants]], then [[Worked-Examples#example-2-anti-masking]].

**Section 3.3: Void Cartography and Hypothesis Generation**

Read [[Hypothesis-Surface-Basics#voids]] for the intuition, [[Implementation-Notes#pipeline-loop]] for the operational loop, and [[Worked-Examples#example-7-one-cycle-through-the-surface]] for a full trace.

**Section 4.1: The Forcing Condition**

Read [[Worked-Examples#worked-example-just-adding-one-role]] first for the intuition, then [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]] and [[Worked-Examples#example-3-the-feasibility-cliff]].

**Section 4.2: Claim Interaction Geometry**

Read [[Directed-Integration-under-Observer-Bounds#channel-formation]] and [[Mathematics#topic-reference]].

**Section 4.3: Resource-Bounded Selection**

Read [[Directed-Integration-under-Observer-Bounds#channel-formation]] for the channel intuition, then [[Mathematics#topic-reference]] for the formal object list.

**Section 4.4: Directed Transport and Epistemic Irreversibility**

Read [[Directed-Integration-under-Observer-Bounds#directed-vs-diffusive-transport]], then [[Worked-Examples#example-4-directed-vs-diffusive-transport]].

**Section 4.5: Forcing toward Coherent Sampling**

Read [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking), then [[Worked-Examples#example-5-maxent-weights]].

**Section 4.6: Diagnostic Symmetry**

Read [[Implementation-Notes#diagnostics]] and [[Glossary#diagnostics]] for `rho_hat`, `mu`, and `chi`.

**Section 4.7: The Fuzzy Fundamental Theorem**

Read [[Fuzzy-FTC-and-Observer-Bounds]], then [[Worked-Examples#example-6-fuzzy-ftc-residue]].

**Section 5: Implementation**

Read [[Implementation-Notes]] for state objects, invariant checks, diagnostics, and the formal-vs-operational distinction.

**Section 6: Evaluation**

Read [[Reviewer-Guide#evidence-hooks]] and [[Implementation-Notes#diagnostics]] to track what is measured and how evidence connects to the claims. Use [[Benchmarks-and-Cross-Runs]] for the benchmark-facing citation scope.

**Section 7: Discussion**

Read [[Reference-Companion-Map]] for the Section 7 cite pairs. Then use [[Reader-Guide#theory-route]] if you want the integrated theory path, or [[Glossary#discussion-terms]] if a discussion term is overloaded.

---

## Best Debugging Route

If a section feels dense, use this sequence:

1. Read the matching entry above.
2. Open the linked intuition page.
3. Work the matching example in [[Worked-Examples]].
4. Check [[Wiki-Index#formula-index]] for the formula source.
5. Return to the PDF with the local vocabulary fixed.
