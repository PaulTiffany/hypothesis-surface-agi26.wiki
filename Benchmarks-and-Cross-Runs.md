# Benchmarks and Cross-Runs

> **Quick Scan**
> **Purpose**: Track how the paper's benchmark-facing citations connect to operational Come artifacts.
> **Use when**: You want to inspect the "standing with benchmarks, not against" claim without confusing composition demos with benchmark wins.
> **Best companion pages**: [[Reviewer-Guide]], [[Implementation-Notes]], [[Claim-Evidence-Map]], [[Wiki-as-Void-Cartography]].

---

## What This Page Is

The paper's main evaluation reports mechanism-level diagnostics: invariants, masking rate, frontier churn, transfer, and void generation. It does not claim leaderboard wins.

The benchmark-facing artifacts answer a narrower question:

```text
Can benchmark or framework outputs become inputs to the Come pipeline,
and can the pipeline produce structured downstream artifacts?
```

For the four cross-runs below, the answer is yes. Each run is an operational composition artifact, not a semantic-equivalence claim and not a task-score claim.

```mermaid
flowchart LR
    A[External benchmark/framework] --> B[Trace or benchmark-format input]
    B --> C[Narrative renderer]
    C --> D[Come pipeline]
    D --> E[Narsese statements]
    E --> F[Derived inferences]
    F --> G[Honest scope note]
```

---

## Cross-Run Artifacts

| Anchor | Community | Input | Come output | Artifact |
|--------|-----------|-------|-------------|----------|
| `heins2022pymdp` | Active inference / Friston orbit | 5-step PyMDP T-maze trace | 106 OpenCog tokens, 104 Narsese statements, 104 derived inferences, mean confidence 0.90 | [PyMDP trace](https://github.com/PaulTiffany/Come/blob/main/examples/pymdp_trace_through_pipeline.md) |
| `wu2023autogen` | Multi-agent systems / Microsoft AutoGen | 7-turn deterministic AutoGen conversation | 90 OpenCog tokens, 88 Narsese statements, 88 derived inferences, mean confidence 0.90 | [AutoGen trace](https://github.com/PaulTiffany/Come/blob/main/examples/autogen_trace_through_pipeline.md) |
| `cobbe2021gsm8k` | Reasoning benchmarks / GSM8K | 5 GSM8K problems rendered as benchmark-format narrative | 118 OpenCog tokens, 116 Narsese statements, 116 derived inferences, mean confidence 0.90 | [GSM8K trace](https://github.com/PaulTiffany/Come/blob/main/examples/gsm8k_trace_through_pipeline.md) |
| `goertzel2023hyperon` | OpenCog Hyperon / MeTTa / AGI lineage | 5 MeTTa runtime queries | 115 OpenCog tokens, 108 Narsese statements, 108 derived inferences, mean confidence 0.90 | [Hyperon trace](https://github.com/PaulTiffany/Come/blob/main/examples/hyperon_trace_through_pipeline.md) |

The shared interpretation is deliberately modest: the substrate composes. The artifacts show that external traces can enter Come and produce structured downstream records.

---

## What These Runs Are Not

They are not:

- accuracy measurements on PyMDP, GSM8K, AutoGen, or Hyperon,
- claims that Come beats or replaces those systems,
- claims of semantic equivalence between source representations and Narsese,
- evidence that the mock `0.90` confidence measures benchmark correctness.

They are:

- live composition checks,
- reproducible examples of input-to-surface translation,
- anchors for the paper's future-work line,
- evidence that benchmark-facing integration is already instrumentable.

---

## DeepSWE Comparison Anchor

The paper also cites `datacurve2026deepswe` in the Evaluation section as a comparison anchor for contamination-free software-engineering benchmarks.

DeepSWE describes itself as measuring frontier coding agents on original, long-horizon engineering tasks. Its public page emphasizes original tasks, 91 repositories across 5 languages, and hand-written behavioral verifiers.

This wiki treats DeepSWE differently from the four cross-runs above:

| Item | Status in this wiki |
|------|---------------------|
| PyMDP / AutoGen / GSM8K / Hyperon | Completed cross-runs through Come. |
| DeepSWE | Benchmark comparison anchor, not yet claimed as a completed Come cross-run. |

That distinction matters. DeepSWE helps locate the paper relative to modern benchmark practice; the Come artifacts show operational composition with selected benchmark/framework outputs.

Source: [DeepSWE](https://deepswe.datacurve.ai/).

---

## Review Use

When reviewing the benchmark-facing claims, ask:

1. Is the paper claiming a leaderboard score, or only a mechanism-level diagnostic?
2. Is the artifact a true code-to-code composition, or only a prose analogy?
3. Does the artifact include an "is / is not / means" scope statement?
4. Is mock confidence treated as a pipeline placeholder rather than benchmark correctness?
5. Is the benchmark cited as a completed cross-run or only as a comparison anchor?

If those distinctions remain clear, the benchmark section supports the paper without adding a new result burden to the main submission.

---

## One-Line Takeaway

The paper stands with benchmarks by composing with benchmark and framework artifacts, while keeping leaderboard claims and semantic-validation claims out of scope.
