# MaxEnt Sampling and Anti-Masking

> **Quick Scan**
> **Core question**: Why does successful integration force a Jaynes MaxEnt move from greedy ranking to coherent sampling?
> **Paper section**: Section 4.5, Forcing toward Coherent Sampling.
> **Main intuition**: Greedy integration fills the best local gaps first. Once those are exhausted, progress requires assigning probability mass to non-greedy but still informative hypotheses.

---

## The Setup

The surface contains a set of candidate hypotheses:

```text
H = {h1, h2, h3, ...}
```

Each hypothesis has expected information gain:

```text
IG(h)
```

Notation source: main paper, Section 4.5, Proposition `prop:gibbs`, where `H` is the hypothesis set and `IG(h)` is expected information gain.

Greedy ranking always chooses the highest `IG`. That is useful early. But if greedy integration succeeds, it consumes the obvious opportunities:

- certificates accumulate,
- voids shrink,
- the frontier stabilizes,
- and the top-ranked action eventually stops changing the surface.

At that point, staying greedy can stall.

```mermaid
flowchart TD
    S[Integrated surface] --> H[Candidate hypotheses]
    H --> I[Information gain]
    I --> G[Greedy ranking]
    G --> L[Local saturation]
    L --> P[MaxEnt sampling]
    A[Anti-masking] --> I
```

---

## The MaxEnt Form

The paper uses a Jaynes maximum-entropy distribution with a Gibbs-like exponential form:

```text
p(h) = exp(beta * IG(h)) / Z
Z = sum_h exp(beta * IG(h))
```

Formula source: main paper, Section 4.5, Proposition `prop:gibbs` / Eq. `eq:gibbs`, using the maximum-entropy characterization cited there to Jaynes 1957.

Where:

- `beta` is inverse epistemic temperature.
- high `beta` makes the distribution greedy,
- low `beta` spreads probability mass across more hypotheses.

This is not random wandering. It is structured exploration constrained by information gain.

---

## Why Integration Forces Sampling

The logic is:

1. Greedy integration picks the best local hypotheses.
2. If the pipeline works, those local hypotheses get consumed.
3. The surface reaches a local invariant set where greedy ranking no longer improves certificates or voids.
4. To keep making progress within the same MaxEnt/Gibbs-like family, the system must give nonzero probability to submaximal candidates.
5. That is exactly what finite-temperature MaxEnt weighting does.

Successful integration creates the conditions under which sampling becomes necessary.

---

## Anti-Masking Is Load-Bearing

The MaxEnt/Gibbs-like distribution depends on `IG(h)`. But `IG(h)` is only meaningful if the surface's confidences are honest.

If the system overstates confidence:

```text
expressed_confidence > internal_confidence + delta
```

Formula source: this is the failure case of main paper Section 3.2, Invariant 2 / Eq. `eq:anti-masking`.

then information gain estimates are corrupted. The sampler will over-weight hypotheses that merely sound strong.

Anti-masking keeps the Gibbs-like measure well-posed:

- with `mu = 0`, expressed confidence matches the internal epistemic state within tolerance,
- with `mu > 0`, the sampler is partly sampling rhetoric through distorted Boltzmann weights.

---

## Worked Example

Suppose three hypotheses have expected information gain:

```text
IG(h1) = 0.9
IG(h2) = 0.7
IG(h3) = 0.4
```

At `beta = 5`:

```text
weights = exp(5 * IG)
        = [exp(4.5), exp(3.5), exp(2.0)]
        = [90.0, 33.1, 7.4]

probabilities = [0.69, 0.25, 0.06]
```

Formula source: worked calculation from main paper Eq. `eq:gibbs`.

The best hypothesis dominates.

At `beta = 1`:

```text
weights = [2.46, 2.01, 1.49]
probabilities = [0.41, 0.34, 0.25]
```

Formula source: worked calculation from main paper Eq. `eq:gibbs`.

The system still prefers high-IG hypotheses, but it gives real probability to alternatives. That is coherent exploration.

---

## Common Pitfalls

**Pitfall: Treating sampling as a fallback after failure.**

In the paper, sampling is forced by successful integration. Greedy ranking succeeds locally, then saturates.

**Pitfall: Treating temperature as creativity.**

Temperature controls probability mass over information-bearing hypotheses. It is not a license to ignore the surface.

**Pitfall: Ignoring anti-masking.**

If confidence is dishonest, the MaxEnt weights are not sampling epistemic value. They are sampling distorted language.

---

## See Also

- [[Worked-Examples#example-5-maxent-weights]]
- [[Fuzzy-FTC-and-Observer-Bounds]]
- [[Hypothesis-Surface-Basics#the-three-invariants]]

