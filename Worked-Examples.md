# Worked Examples

> **Quick Scan**
> **For**: Readers who want numbers and concrete traces before returning to the theory.
> **Time to first insight**: 3 minutes.
> **Use with**: [[Mathematics]].

---

## Example Index

```mermaid
flowchart TD
    A[Start with fibers] --> B[Check anti-masking]
    B --> C[Compute cliff]
    C --> D[Compare transport]
    D --> E[Compute MaxEnt weights]
    E --> F[Interpret residue]
    F --> G[Run one cycle]
    G --> H[Trace cite pairs]
```

- [[Worked-Examples#example-1-confidence-propagation]]: conclusions cannot outrun their weakest premises.
- [[Worked-Examples#example-2-anti-masking]]: the system may hedge but may not bluff.
- [[Worked-Examples#example-3-the-feasibility-cliff]]: small conflict increases can cause large cost jumps.
- [[Worked-Examples#example-4-directed-vs-diffusive-transport]]: stable channels add; unstable steps cancel.
- [[Worked-Examples#example-5-maxent-weights]]: finite temperature explores without going uniform.
- [[Worked-Examples#example-6-fuzzy-ftc-residue]]: integration leaves a productive trace.
- [[Worked-Examples#example-7-one-cycle-through-the-surface]]: claims become fibers, voids, certificates, and hypotheses.
- [[Worked-Examples#example-8-section-7-cite-pair-trace]]: discussion references become operational surface claims.

---

## Example 1: Confidence Propagation

The paper uses soft-min propagation:

```text
sigma_j <= alpha * min(sigma_i for i in deps(j))
```

Formula source: main paper, Section 3.1, Confidence Propagation / Eq. `eq:sigma-prop`.

Suppose:

```text
alpha = 0.8
Claim A confidence = 0.92
Claim B confidence = 0.55
Claim C depends on A and B
```

Then:

```text
sigma_C <= 0.8 * min(0.92, 0.55)
        <= 0.8 * 0.55
        <= 0.44
```

Formula source: worked calculation from main paper Eq. `eq:sigma-prop`.

Claim C cannot be more confident than its weakest premise. This is why fibers matter: without them, the system cannot compute the bound.

---

## Example 2: Anti-Masking

Anti-masking requires:

```text
expressed_confidence <= internal_confidence + delta
```

Formula source: main paper, Section 3.2, Invariant 2 / Eq. `eq:anti-masking`.

Suppose:

```text
internal confidence = 0.55
delta = 0.15
maximum allowed expressed confidence = 0.70
```

This statement fails:

```text
"This mechanism explains cross-domain transfer."
estimated expressed confidence = 0.90
```

This statement passes:

```text
"This mechanism may explain cross-domain transfer, pending stronger evidence."
estimated expressed confidence = 0.65
```

The content can still be proposed. The surface only blocks overstatement.

---

## Example 3: The Feasibility Cliff

Use:

```text
delta_min >= (tau / m) * sqrt(k / (1 - rho * (k - 1)))
```

Formula source: main paper, Section 4.1 / Eq. `eq:k-scaling`, inherited from the prior multi-constraint collapse geometry result cited there as Tiffany 2026, *Cacophony*.

Let:

```text
tau / m = 1
k = 5
rho_critical = 1 / (k - 1) = 0.25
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

Near the critical value, the same agent suddenly needs much more displacement to make simultaneous progress. That is why integration becomes forced.

---

## Example 4: Directed vs. Diffusive Transport

Suppose each integration step has length 1.

If channels are stable, the steps align:

```text
T = 8 steps
||J_T|| = 8
```

If channels are unstable, steps scatter like a random walk:

```text
T = 8 steps
||J_T|| approximately sqrt(8) = 2.83
```

Formula source: worked illustration of main paper Section 4.4, Proposition `prop:transport`.

Both runs used eight steps. The difference is whether the surface preserved direction.

This is why the paper cares about invariants. They are not decorative rules; they stabilize transport.

---

## Example 5: MaxEnt Weights

Suppose:

```text
IG(h1) = 0.9
IG(h2) = 0.7
IG(h3) = 0.4
```

The Jaynes MaxEnt distribution has a Gibbs-like exponential form:

```text
p(h) = exp(beta * IG(h)) / Z
```

Formula source: main paper, Section 4.5, Proposition `prop:gibbs` / Eq. `eq:gibbs`, using the Jaynes 1957 maximum-entropy characterization cited there.

At `beta = 5`:

```text
raw weights = [90.0, 33.1, 7.4]
probabilities = [0.69, 0.25, 0.06]
```

At `beta = 1`:

```text
raw weights = [2.46, 2.01, 1.49]
probabilities = [0.41, 0.34, 0.25]
```

Formula source: worked calculations from main paper Eq. `eq:gibbs`.

Lower beta does not make the system careless. It still favors high information gain, but it explores more than the greedy limit.

---

## Example 6: Fuzzy FTC Residue

Start:

```text
S0 = messy theory fragment
```

Differentiate:

```text
D(S0) = claims + conflicts + weak regions
```

Integrate:

```text
I(D(S0)) = surface + certificates + voids + calibrated hypotheses
```

Differentiate again:

```text
D(I(D(S0))) = original claim structure + integration residue
```

Notation source: illustrative shorthand for main paper Section 4.7, Figure 2 / Theorem 1.

The residue includes what the bounded observer did while integrating:

- which voids were named,
- which impossibilities became certificates,
- which hypotheses were generated,
- which confident phrases were hedged,
- and which frontier claims moved.

The residue is not a bug. It is the observable trace of bounded research.

---

## Example 7: One Cycle through the Surface

This example shows the whole surface loop in miniature. It is not a new experiment; it is a readable trace of the paper's operational pipeline.

Start with three extracted claims:

```text
C1: The pipeline reduces masking.
C2: Cross-domain transfer appears in the smoke test.
C3: The mechanism of transfer is not established.
```

Attach fibers:

```text
fiber(C1) = (sigma=0.92, r=high, W={primary ablation})
fiber(C2) = (sigma=0.55, r=medium, W={transfer smoke test})
fiber(C3) = (sigma=0.30, r=low, W={missing mechanism note})
```

Formula source: claim-fiber form from main paper Section 3.1, Definition 2 (`def:h1`).

Classify the surface:

```text
ground   = {C1}
frontier = {C2}
flow     = {C3}
```

Now score the structure:

```text
direct contradiction: none
void: mechanism explaining C2
certificate: none yet
```

The void produces candidate hypotheses:

```text
h1: lexical conflict features transfer after domain vocabulary is filtered
h2: transfer fails when polarity markers invert across domains
```

Assign low initial confidence:

```text
sigma(h1) = 0.35
sigma(h2) = 0.30
```

Apply anti-masking with `delta = 0.15`:

```text
max_expressed(h1) = 0.35 + 0.15 = 0.50
max_expressed(h2) = 0.30 + 0.15 = 0.45
```

So the emitted language should be cautious:

```text
Pass: "A plausible mechanism is..."
Fail: "The mechanism is..."
```

Formula source: anti-masking bound from main paper Section 3.2 / Eq. `eq:anti-masking`.

After one cycle, the surface has changed:

- `C1` remains ground.
- `C2` remains frontier.
- `C3` has become a named void rather than a vague absence.
- `h1` and `h2` enter as low-confidence research actions.
- The output is calibrated, not overclaimed.

This is the wiki's core operational picture: integration does not pretend to know the missing mechanism. It names the void, emits bounded hypotheses, and gives the next research step.

---

## Example 8: Section 7 Cite-Pair Trace

This example shows how to read one of the discussion paragraphs without treating it as a loose analogy.

Start with the local paper claim:

```text
Dilemmas are generative interfaces making integration possible.
```

The citation pair does two jobs:

```text
lineage source: goertzel2010cosmist, more2013transhumanist
companion anchor: goertzel2014cognitive
```

Now translate the sentence into surface terms:

```text
dilemma = conflict-dense local surface
obsolete the dilemma = redefine the surface so the conflict no longer blocks integration
cognitive synergy = heterogeneous mechanisms coordinating through the shared surface
```

The hard-to-vary pair then checks the redefinition:

```text
lineage source: deutsch2011infinity
companion anchor: elton2020deutsch
test: does the new framing constrain future claims, or can it be varied freely?
```

The operational reading is:

```text
If a redefinition names a void, preserves fibers, lowers masking, and generates testable hypotheses,
then it is doing surface work.

If it only restates the dilemma in nicer language,
then it fails the anti-masking and hard-to-vary checks.
```

The same trace applies to the other Section 7 pairs in [[Reference-Companion-Map#section-7-cite-pairs]]: the reference pair should end at a surface operation, not a decorative comparison.

---

## See Also

- [[Hypothesis-Surface-Basics]]
- [[Directed-Integration-under-Observer-Bounds]]
- [MaxEnt Sampling](Gibbs-Sampling-and-Anti-Masking)
- [[Reference-Companion-Map]]

