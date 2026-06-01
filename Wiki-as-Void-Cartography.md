# Wiki as Void Cartography

> **Quick Scan**
> **Purpose**: Explain why this wiki is itself a worked example of the paper's void-cartography loop.
> **Use when**: You want the meta-example: how a reviewer request became structured gaps, pages, examples, and countercases.
> **Best companion pages**: [[Hypothesis-Surface-Basics#voids]], [[Worked-Examples]], [[Reviewer-Guide]], [[Implementation-Notes#pipeline-loop]].

---

## The Meta-Example

Reviewer 1 asked for intuitive explanations and worked examples for dense theoretical sections.

That request is not only a documentation task. In the paper's terms, it reveals a [void](Glossary#voids):

```text
The theory has formal machinery, but readers need intermediate objects
that make the machinery inspectable, teachable, and falsifiable.
```

The wiki is the response to that void. Each page names a gap in reader understanding and turns it into an integration artifact.

```mermaid
flowchart TD
    A[Reviewer request] --> B[Named voids]
    B --> C[Wiki pages]
    C --> D[Worked examples]
    D --> E[Countercases]
    E --> F[Reviewer can inspect]
    F --> G[New voids become new pages]
    G --> C
```

---

## What Was The Void?

The original gap was not "the paper has no math." It had the opposite problem: the math was dense enough that readers could lose the operational story.

The void had several parts:

| Reader gap | Wiki response |
|------------|---------------|
| What is the surface object? | [[Hypothesis-Surface-Basics]] |
| Why is integration forced? | [[Directed-Integration-under-Observer-Bounds]] |
| What do the formulas do numerically? | [[Worked-Examples]] |
| Why Jaynes MaxEnt / Gibbs-like weights? | [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking) |
| How does Section 7 cite support work? | [[Reference-Companion-Map]] |
| What would falsify an example? | [[Worked-Examples#mutation-style-countercases]] |

The wiki therefore does what the paper says a surface should do: locate absences, classify them, and turn them into next research or explanation actions.

---

## Wiki Primitives As Surface Primitives

The mapping is direct:

| Wiki primitive | Framework primitive | Operational role |
|----------------|---------------------|------------------|
| Wiki page | Surface region | A bounded area where related claims, formulas, examples, and links are integrated. |
| Page title | Claim label | The named object readers can navigate to and inspect. |
| Page body | Fiber | The local evidence record: explanation, formula source, worked example, caveat, and witness link. |
| Stub or missing page | Void | A located absence: the wiki knows something needs explaining but has not integrated it yet. |
| Cross-link | Adjacency relation | A typed route from one surface region to another. |
| Sidebar / index | Projection map | A low-dimensional navigation view of the full surface. |
| Formula-source note | Witness set | The page names where the formula or claim is grounded in the paper. |
| Countercase section | Falsification hook | The example states when it should weaken or fail. |
| Reviewer concern | Boundary condition | A pressure point where the surface must show support, scope, or limitation. |
| Page revision | Integration step | The surface changes when a void is named, filled, linked, or corrected. |

This is the core meta-example: the wiki is not merely about void cartography; it is a small void-cartography system.

---

## Surface Trace

The wiki can be read as one surface cycle:

```text
input: reviewer says dense theory needs intuition and worked examples
differentiate: split the complaint into local gaps
integrate: create pages that connect terms, formulas, examples, and evidence hooks
anti-mask: add formula sources and countercases so examples do not overclaim
void map: keep unresolved reader gaps visible as future page targets
output: a navigable explanatory surface
```

```mermaid
flowchart LR
    R[Reviewer note] --> D[Differentiation]
    D --> V[Void map]
    V --> P[Pages]
    P --> X[Examples]
    X --> C[Countercases]
    C --> I[Integrated wiki]
```

---

## Why This Matters

The wiki is not external marketing around the paper. It is an operational artifact:

- **Void cartography**: each page exists because a reader gap was named.
- **Integration**: pages cross-link terms, equations, examples, and review concerns.
- **Anti-masking**: formula-source notes and countercases prevent the wiki from sounding more rigorous than it is.
- **Falsifiability**: examples include conditions under which the framework should weaken or fail.

This is why the wiki link in the paper matters. It is a live instance of the paper's epistemology: a bounded reader cannot integrate all formal material at once, so the missing intermediate structure becomes the next artifact.

---

## One-Line Takeaway

The wiki is void cartography applied to the paper itself: reviewer confusion becomes named gaps, named gaps become pages, and pages become testable examples.
