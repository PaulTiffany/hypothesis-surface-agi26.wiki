# Worked Examples

> **Quick Scan**
> **For**: Readers who want numbers and concrete traces before returning to the theory.
> **Time to first insight**: 3 minutes.
> **Use with**: [[Mathematics]].

---

## Example Index

```mermaid
flowchart TD
    A[Start with the role story] --> B[Count interactions]
    B --> C[Compute cliff]
    C --> D[Compare transport]
    D --> E[Compute MaxEnt weights]
    E --> F[Interpret residue]
    F --> G[Run one cycle]
    G --> H[Trace cite pairs]
```

- [[Worked-Examples#worked-example-just-adding-one-role]]: "just one more role" becomes a feasibility-cliff and anti-masking example.
- [[Worked-Examples#mutation-style-countercases]]: examples become testable by naming what would falsify them.
- [[Wiki-as-Void-Cartography]]: the wiki itself as the meta-example of void cartography.
- [[Worked-Examples#example-1-confidence-propagation]]: conclusions cannot outrun their weakest premises.
- [[Worked-Examples#example-2-anti-masking]]: the system may hedge but may not bluff.
- [[Worked-Examples#example-3-the-feasibility-cliff]]: small conflict increases can cause large cost jumps.
- [[Worked-Examples#example-4-directed-vs-diffusive-transport]]: stable channels add; unstable steps cancel.
- [[Worked-Examples#example-5-maxent-weights]]: finite temperature explores without going uniform.
- [[Worked-Examples#example-6-fuzzy-ftc-residue]]: integration leaves a productive trace.
- [[Worked-Examples#example-7-one-cycle-through-the-surface]]: claims become fibers, voids, certificates, and hypotheses.
- [[Worked-Examples#example-8-section-7-cite-pair-trace]]: discussion references become operational surface claims.

---

## Worked Example: Just Adding One Role

> "Paul, this should take 10 minutes. It's just adding one new role."

It is rarely 10 minutes.

The request sounds small because the visible edit is small. Add a record. Maybe write one test. Ship it. That model treats the marginal cost as flat: `O(1)`, independent of how many roles already exist.

The Hypothesis Surface predicts a different shape. A new role is not just a new item. It is a new [claim](Glossary#claims) entering a surface of existing [claims](Glossary#claims), [fibers](Glossary#fibers), constraints, tests, policies, and docs. The work is the [integration](Glossary#integration), not the declaration.

### What The Request Counts

- Declare one new role record.
- Add or update one test.
- Maybe update one enum, fixture, or seed file.

That is the flat estimate:

```text
cost(add role) ~= constant
```

### What The Request Does Not Count

For every existing role `r_i`, the new role `r_new` may interact with `r_i` through:

- shared permissions and least-privilege boundaries,
- overlapping policies and precedence rules,
- approval workflows where approvers also use roles,
- onboarding docs that enumerate role behavior,
- existing tests with assumptions about role count, identity, or permission shape,
- monitoring and audit dashboards,
- group memberships,
- automation scripts that enumerate or branch on roles.

The cost is not in declaring `r_new`. The cost is in integrating `r_new` into a system that already carries `k` interacting objects.

### Pairwise Interaction Shock

Each role is a node. Each possible interaction is an edge. A complete role interaction graph with `n` roles has:

```text
edge_count = n * (n - 1) / 2
```

```mermaid
flowchart LR
    subgraph K3["3 roles: 3 possible interactions"]
        A1[R1] --- A2[R2]
        A2 --- A3[R3]
        A1 --- A3
    end

    subgraph K5["5 roles: 10 possible interactions"]
        B1[R1] --- B2[R2]
        B1 --- B3[R3]
        B1 --- B4[R4]
        B1 --- B5[R5]
        B2 --- B3
        B2 --- B4
        B2 --- B5
        B3 --- B4
        B3 --- B5
        B4 --- B5
    end

    subgraph K10["10 roles"]
        C[45 possible interactions]
    end

    subgraph K20["20 roles"]
        D[190 possible interactions]
    end
```

The new role adds `k` new pairwise checks immediately. Worse, some of those checks are not independent. Permissions affect docs, docs affect tests, tests affect automation, and automation affects audit expectations.

### The Framework's Prediction

The displacement bound from the paper's forcing condition is:

```text
delta_min >= (tau / m) * sqrt(k / (1 - rho * (k - 1)))
```

Formula source: main paper, Section 4.1 / Eq. `eq:k-scaling`, inherited from the multi-constraint collapse geometry result cited there as Tiffany 2026, *Cacophony*.

Where:

- `tau / m` is the agent's effective per-step effort scale,
- `k` is the active claim count,
- `rho` is average conflict density,
- `1 / (1 - rho * (k - 1))` is the amplification factor.

The denominator goes to zero when:

```text
rho = 1 / (k - 1)
```

That is the cliff. Near the cliff, the "one more role" request stops being a local edit and starts forcing a schema integration problem.

Suppose the current system has 20 roles and role pairs overlap or conflict about 5% of the time:

```text
k = 20
rho = 0.05
rho * (k - 1) = 0.95
delta_min >= sqrt(20 / (1 - 0.95))
          >= sqrt(400)
          >= 20
```

The current surface is already at a 20x effort multiplier. If adding role 21 makes the active count `k = 21` at the same `rho`, the denominator becomes:

```text
1 - 0.05 * (21 - 1) = 0
```

The old schema cannot absorb the request. The honest prediction is not "10 minutes." It is "this may force a refactor."

### Cliff Sniff Test

Use this rough table before accepting the flat estimate:

| Conflict density `rho` | Critical role count `1 / rho + 1` | What it means |
|------------------------|------------------------------------|---------------|
| `0.20` | `6` | A small role set can already be brittle. |
| `0.10` | `11` | The cliff arrives around the second team-sized permission model. |
| `0.05` | `21` | A system can feel fine for years, then suddenly every "small" role request is expensive. |

```mermaid
xychart-beta
    title "Displacement Bound, tau/m = 1"
    x-axis "active roles k" [1, 3, 5, 8, 10, 15, 20]
    y-axis "delta_min, capped near cliff" 0 --> 25
    line "rho = 0.05" [1.0, 1.8, 2.5, 3.4, 4.3, 7.1, 20.0]
    line "rho = 0.10" [1.0, 1.9, 2.9, 5.2, 10.0, 25.0, 25.0]
    line "rho = 0.20" [1.0, 2.2, 5.0, 25.0, 25.0, 25.0, 25.0]
```

The plotted values are illustrative and capped after the cliff so the shape remains readable. The important pattern is the vertical turn: higher `rho` reaches the cliff at lower `k`.

### Anti-Masking Violation

The "10 minutes" estimate is an expressed confidence: `sigma_hat`.

The substantiated estimate from the flat model is much weaker: `sigma`. It only supports "10 minutes if declaration is the only task." The gap is a [masking](Glossary#masking-rate) problem.

Invariant 2 forbids overstatement:

```text
sigma_hat <= sigma + delta
```

Formula source: main paper, Section 3.2 / Eq. `eq:anti-masking`.

```mermaid
flowchart LR
    A[Flat estimate: 10 minutes] --> B{What did it count?}
    B --> C[Role declaration]
    B --> D[One happy-path test]
    B -. omitted .-> E[Permission interactions]
    B -. omitted .-> F[Docs + workflows]
    B -. omitted .-> G[Audit + automation]
    C --> H[Low substantiated sigma]
    D --> H
    E --> I[Higher integration uncertainty]
    F --> I
    G --> I
    H --> J[Anti-masking check]
    I --> J
    J --> K[Honest estimate range]
```

The honest estimate is:

```text
"It is 10 minutes if we ignore integration.
It may be days if the role graph is near the cliff.
Let me estimate rho before committing."
```

### The Void This Reveals

A growing role schema with high `rho` points to a [void](Glossary#voids): the abstraction the schema lacks.

The right question is not "how do we add one more role?" The right question is:

```text
What concept is missing such that we keep needing new roles?
```

Common voids in high-`rho` role schemas:

- Missing attribute-based access control layer: roles should compose, not multiply.
- Missing policy-as-data abstraction: policies should be declarative, not embedded in role definitions.
- Missing scope primitive: the same role applied to different scopes should not require different roles.
- Missing temporal validity: roles that should expire should not become permanent categories.

Naming the void is the research direction. In the paper's Section 3.3, [void cartography](Hypothesis-Surface-Basics#voids) turns structured absence into candidate hypotheses.

### Three Honest Responses

1. **Honest estimate.** "If integration is needed, it is longer. Let me check `rho`."
2. **Refactor first.** If `rho * (k - 1)` is near 1, the cliff is here. Redesign the schema first; then roles 21, 22, and 23 may actually become cheap.
3. **Integrate the void.** If the schema is missing ABAC, policy-as-data, scope, or temporal validity, name that missing abstraction and address it. The "just one more role" requests stop because the abstraction absorbed the underlying need.

### Secondary Illustration: Perfect Contract

The same shape appears in contract administration.

```text
"This contract is perfect. Every clause is internally consistent."
```

That can still fail externally. The contract may be so internally constrained that it is unusable by vendors, impossible to administer, or incompatible with the actual approval workflow. Internal coherence was verified by adding clauses, but each clause added edges to the interaction graph.

The void is not "write a better clause." The void may be the missing external utility model: who must execute the contract, under what operational constraints, with what failure modes?

This is the same principle in another domain: local coherence can be purchased at the cost of integration.

### Why This Is The Centerpiece

- **Universal**: every developer, sysadmin, PM, and security reviewer has lived this moment.
- **Predictive**: count `k`, estimate `rho`, and check whether `rho * (k - 1)` is near 1.
- **Falsifiable**: if role 21 is truly a 10-minute change when `rho * (k - 1) > 0.9`, the prediction fails.
- **Non-blaming**: the manager is not the failure mode. The geometry is counterintuitive without the framework.

### Connections

- **Framework primitives**: [claims](Glossary#claims), [fibers](Glossary#fibers), [anti-masking](Glossary#anti-masking), [voids](Glossary#voids), [channel fraction](Glossary#channel-fraction).
- **Paper sections**: [[Hypothesis-Surface-Basics]], [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]], [[Hypothesis-Surface-Basics#voids]].
- **Formula route**: [[Wiki-Index#formula-index]] and [[Directed-Integration-under-Observer-Bounds#the-forcing-condition]].
- **Same principle**: [[Worked-Examples#secondary-illustration-perfect-contract]].

### One-Line Takeaway

> "Just one more" is honest only at low `rho`. At high `rho`, the right answer is: first, integrate the void.

---

## Mutation-Style Countercases

Reviewer 1 asked for intuitive explanations and worked examples. A worked example is stronger when it also gives countercases: small mutations that should break the explanation if the theory is doing real work.

This is the backwards version of the example. Instead of asking "how does the framework explain the role request?", ask "what change would make the framework's prediction fail?"

```mermaid
flowchart LR
    A[Worked example] --> B[Prediction]
    B --> C[Mutation]
    C --> D{Still predicts?}
    D -->|yes| E[Stronger example]
    D -->|no| F[Boundary found]
```

### Countercases For The Role Example

| Mutation | Expected result | What it tests |
|----------|-----------------|---------------|
| `ρ` is near zero because roles are strictly scoped and do not share permissions | Adding one role should remain close to the flat estimate | The cliff should not appear without interaction density. |
| The system already has ABAC or policy-as-data | Adding role-like behavior should be cheap because the missing abstraction has been integrated | The void diagnosis should disappear after the abstraction exists. |
| Role count `k` is high but roles are generated from one declarative template | Pairwise documentation and test cost should not grow as fast as raw `k(k−1)/2` | The relevant `k` is effective interacting claims, not string count. |
| The manager says "10 minutes for declaration only; integration estimate pending" | No anti-masking violation | Anti-masking is about overstatement, not the underlying optimism. An honest estimator at high `ρ` commits no violation even when actual cost is high. |
| Role 21 ships in 10 minutes with `ρ * (k − 1) > 0.9` and no hidden cleanup | The feasibility-cliff prediction fails for that case | The sniff test must be allowed to lose. |

These are not extra decoration. They keep the wiki from becoming only a set of analogies. The role example is useful because it names both the prediction and the cases where the prediction should weaken.

### Countercase Pattern For Any Worked Example

Use this checklist:

1. **Remove the interaction**: if the effect remains with `ρ ~= 0`, the cliff story is probably overfitting.
2. **Add the missing abstraction**: if the void has been integrated, repeated local fixes should become cheaper.
3. **Separate declaration from integration**: if the claim is only about syntax, do not score it as a surface claim.
4. **Let the prediction fail**: a worked example should include at least one concrete condition under which the framework would be wrong.

Mutation-style countercases are the testing complement to intuitive examples. The example makes the theory feel real; the countercase keeps it honest.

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

