# Mixture-of-Agents Enhances Large Language Model Capabilities

**Authors:** Junlin Wang, Jue Wang, Ben Athiwaratkun, Ce Zhang, James Zou
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2406.04692](https://arxiv.org/abs/2406.04692) · [Local PDF](../../papers/wang2024moa.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #ensemble #layered-architecture #open-source

## Summary
Mixture-of-Agents (MoA) is a layered architecture where each layer contains several LLM agents; every agent in a layer receives all outputs from the previous layer as auxiliary context when generating its own response. Agents split into two implicit roles — proposers, who generate diverse candidate responses, and aggregators, who synthesize those candidates into a single higher-quality output.

## Method / Architecture
- Multiple layers stacked sequentially; each layer's agents condition on the full set of outputs from the layer below.
- No debate or explicit disagreement resolution — synthesis happens via an aggregator role reading and combining diverse proposals.
- Can mix different underlying LLMs across proposer/aggregator roles rather than requiring a homogeneous agent pool.

## Key Findings
- An open-source-only MoA configuration leads AlpacaEval 2.0 by a substantial margin over GPT-4 Omni (65.1% vs. 57.5%), also achieving state-of-the-art results on MT-Bench and FLASK.
- Not all models are equally effective in both roles — some models excel as proposers but underperform as aggregators, and vice versa, meaning role assignment itself is a design decision that affects results.

## Relation to Other Papers
- A synthesis-based alternative to the adversarial framing in [[du2023debate]] and [[liang2023divergent]] — MoA aggregates rather than debates.
- Cited in [[aratchige2025llmsharmony]] as a representative modern multi-agent architecture innovation.

## Notes
Demonstrates that ensembling heterogeneous LLMs (not just homogeneous copies of one model) is itself a useful multi-agent design axis, distinct from role-specialization along task lines.
