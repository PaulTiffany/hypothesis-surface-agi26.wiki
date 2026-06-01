# Directed Integration under Observer Bounds

> **Quick Scan**
> **Core question**: Why does a bounded research agent have to integrate instead of endlessly adding more claims?
> **Paper section**: Directed Integration under Observer Bounds.
> **Main intuition**: Adding claims increases pairwise interactions. Near a conflict cliff, joint differentiation becomes too expensive, so the agent must move along fewer stable channels.

---

## Differentiation vs. Integration

In the paper:

- **Differentiation** means decomposing a document or theory into more claims and interactions.
- **Integration** means organizing those claims into a coherent surface with fibers, certificates, voids, and research actions.

Differentiation gives detail. Integration gives navigability.

The problem is that detail is not free. If the agent extracts `k` claims, it must reason about interactions among them. When those interactions become conflict-heavy, simultaneous progress becomes expensive.

```mermaid
flowchart LR
    D[Differentiation] --> C[More claims]
    C --> I[More interactions]
    I --> F[Feasibility cliff]
    F --> G[Integration]
    G --> T[Stable channels]
    T --> R[Directed transport]
```

---

## The Forcing Condition

The paper uses the bound:

```text
delta_min >= (tau / m) * sqrt(k / (1 - rho * (k - 1)))
```

Formula source: main paper, Section 4.1 / Eq. `eq:k-scaling`, inherited from the multi-constraint collapse geometry result cited there as Tiffany 2026, *Cacophony*.

Where:

- `delta_min` is the minimum displacement needed for simultaneous progress.
- `tau / m` is the effective effort scale.
- `k` is the number of claims.
- `rho` is average pairwise conflict magnitude.

The denominator is the important part:

```text
1 - rho * (k - 1)
```

When `rho` approaches `1 / (k - 1)`, the denominator approaches zero. The cost diverges.

That is the feasibility cliff.

---

## Intuition

Imagine trying to revise a theory with five constraints. If each constraint lightly conflicts with the others, a small edit may improve the theory. But if each constraint conflicts with almost every other one, any edit that helps one part harms another. The required edit grows until it exceeds the agent's budget.

At that point, "just consider more claims" is not rigor. It is insolvency.

The agent must integrate: find stable channels, classify impossibilities, and turn unresolved gaps into targeted hypotheses.

---

## Channel Formation

The paper represents claim interactions with a matrix:

```text
Gamma_tilde = G_t G_t^T
```

Formula source: main paper, Section 4.1 / Eq. `eq:gram`.

This matrix records how claims interfere. From it, the paper defines a channel projector:

```text
T_t = G_t^T Gamma_tilde^+ G_t
```

Formula source: main paper, Section 4.1 / Eq. `eq:channel`.

Plain-language translation:

> The channel projector identifies directions where the agent can still make coherent progress.

Near the cliff, many directions are too ill-conditioned. Selection suppresses them. The directions that remain are epistemic channels.

---

## Directed vs. Diffusive Transport

The cumulative transport is:

```text
J_T = sum_{t=0}^{T-1} Delta z_t
```

Formula source: main paper, Section 4.3 / Eq. `eq:current`.

If the channels are stable, the steps point in roughly the same direction:

```text
||J_T|| grows like T
```

That is directed or ballistic transport.

If the channels are unstable, the steps scatter and cancel:

```text
||J_T|| grows like sqrt(T)
```

That is diffusive transport.

Formula source for the ballistic/diffusive scaling distinction: main paper, Section 4.3, Proposition `prop:transport`.

The invariants maintain the channel regime:

- No bare claims keeps objects well-defined.
- Anti-masking keeps confidence faithful.
- Certificate classification tells the system which boundaries are permanent and which are evidence-revisable.

---

## Worked Example

Let `tau / m = 1`, `k = 5`.

The critical conflict level is:

```text
rho_critical = 1 / (k - 1) = 1 / 4 = 0.25
```

Formula source: critical value stated immediately after main paper Eq. `eq:k-scaling`.

At `rho = 0.20`:

```text
delta_min >= sqrt(5 / (1 - 0.20 * 4))
          = sqrt(5 / 0.20)
          = 5.00
```

At `rho = 0.24`:

```text
delta_min >= sqrt(5 / (1 - 0.24 * 4))
          = sqrt(5 / 0.04)
          = 11.18
```

Formula source: worked calculations from main paper Eq. `eq:k-scaling`.

A small increase in conflict more than doubles the required displacement. The cliff is not a rhetorical metaphor. It is the denominator going to zero.

---

## Common Pitfalls

**Pitfall: Thinking integration means summarization.**

Integration is not compression into a shorter answer. It is the construction of a typed state that supports future research actions.

**Pitfall: Treating the cliff as a failure of intelligence.**

The cliff appears because the agent is bounded. More intelligence may move the budget, but it does not remove boundedness.

**Pitfall: Treating channel selection as ignoring hard claims.**

Selection is not denial. It is an operational response to infeasible joint progress.

---

## See Also

- [[Worked-Examples#example-3-the-feasibility-cliff]]
- [[Worked-Examples#example-4-directed-vs-diffusive-transport]]
- [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking)

