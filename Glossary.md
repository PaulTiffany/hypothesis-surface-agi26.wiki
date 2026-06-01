# Glossary

> **Quick Scan**
> Use this page when a term in the paper feels overloaded. Definitions here are operational, not exhaustive.

---

## Core Terms

```mermaid
flowchart TD
    S[Hypothesis Surface] --> C[Claims]
    C --> F[Fibers]
    S --> V[Voids]
    S --> K[Certificates]
    K --> T[Torsion]
    K --> N[Non-torsion]
    S --> D[Diagnostics]
```

<a id="anti-masking"></a>
**Anti-masking**

The invariant that expressed confidence cannot exceed internal confidence by more than a tolerance. The system may hedge but may not bluff.

<a id="certificates"></a>
**Certificate**

A typed record that an impossibility or obstruction has been detected.

<a id="claims"></a>
**Claim**

An assertion represented as a vertex or object on the hypothesis surface.

<a id="claim-fiber-pair"></a>
**Claim-fiber pair**

The basic unit of the surface: a claim together with its epistemic record.

**Differentiation**

The operation of decomposing a domain into claims, interactions, conflicts, and local measurements.

**Epistemic channel**

A direction in claim space where integration can proceed coherently under bounded resources.

<a id="fibers"></a>
<a id="fiber"></a>
**Fiber**

The epistemic record attached to a claim. In the paper it includes confidence `sigma`, resolution `r`, and witness set `W`.

**Frontier**

Claims that are neither grounded nor discarded. They are active uncertainty.

**Ground**

Claims with sufficiently strong support.

**Hypothesis surface**

A typed epistemic workspace that tracks claims, fibers, conflicts, certificates, voids, and generated hypotheses.

<a id="integration"></a>
**Integration**

The operation of assembling local claim information into a coherent surface under invariants.

<a id="masking-rate"></a>
**Masking rate (`mu`)**

The fraction of emitted hypotheses whose expressed confidence exceeds internal confidence by more than tolerance.

**No bare claims**

The invariant that every claim must carry a fiber.

**Non-torsion**

A contingent obstruction. It may dissolve with new evidence or a better measurement.

**Observer bound**

A limit on what the agent can observe, represent, compute, or resolve.

**Residue**

The irreducible trace left because bounded integration and differentiation are not exact inverses.

**Torsion**

A structural obstruction that cannot be dissolved merely by adding more evidence inside the current framing.

<a id="voids"></a>
**Void**

A structured gap in the surface. A void is an unknown located by neighboring claims and weak fibers.

---

## Discussion Terms

**Cognitive synergy**

The integration of heterogeneous cognitive mechanisms so that their coordination produces capabilities no component supplies alone. In Section 7, `goertzel2014cognitive` supports the claim that dilemmas can become generative interfaces rather than mere tradeoffs.

**Data activism**

The use of data practices to contest what is measured, whose knowledge counts, and which absences become visible. In surface terms, data activism turns missing knowledge into void cartography. See `milan2016data` with `cummings2025hidden`.

**Hard-to-vary criterion**

A test for explanation quality: a proposed reframing should become more constrained, not easier to change arbitrarily. In Section 7, `elton2020deutsch` is the academic companion to `deutsch2011infinity`.

**Reflexive ethnomusicography**

An ethnographic stance where the observer's participation and position are part of the knowledge being produced. In this wiki's terms, it is a cultural example of observer residue. See `kisliuk1998seize` with `hill2002kisliukreview`.

**Technoprogressive**

A governance-first transhumanist position: technological transformation should be constrained by democratic control, public access, and social accountability. See `hughes2004citizen` with `hughes2012politics`.

---

## Diagnostics

**`rho_hat`**

The collapse or regime diagnostic inherited from prior work. It detects when constraint conflict approaches a feasibility cliff.

**`mu`**

The masking rate introduced in this paper. It detects whether integration is linguistically honest.

**`chi`**

Frontier churn. It measures instability in frontier membership.

---

## Mathematical Objects

**`Gamma_tilde`**

The claim interaction matrix. It records claim-on-claim interference.

**`T_t`**

The channel projector. It identifies directions where coherent integration can proceed.

<a id="channel-fraction"></a>
**Channel fraction (`f_c`)**

The local near-cliff fraction of claim combinations along which productive integration remains feasible. In the paper's approximation, `f_c` scales like `1 / k` near the feasibility cliff.

**`J_T`**

Cumulative epistemic transport across `T` steps.

**`IG(h)`**

Expected information gain of hypothesis `h`.

**`beta`**

Inverse epistemic temperature in the Jaynes MaxEnt distribution. High beta is greedy; lower beta spreads probability mass.

---

## See Also

- [[Hypothesis-Surface-Basics]]
- [[Mathematics]]
- [[Worked-Examples]]

