# BattleAgentBench: A Benchmark for Evaluating Cooperation and Competition Capabilities of Language Models in Multi-Agent Systems

**Authors:** Wei Wang, Dan Zhang, Tao Feng, Boyan Wang, Jie Tang
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2408.15971](https://arxiv.org/abs/2408.15971) · [Local PDF](../../papers/wang2024battleagentbench.pdf)
**Category:** [[../categories/Category-Evaluation-and-Benchmarks]]
**Tags:** #benchmark #multi-agent #cooperation-competition #difficulty-tiers

## Summary
Defines a graded, seven-substage benchmark across three difficulty levels, explicitly separating single-agent scenario navigation, paired-agent task execution, and full multi-agent cooperation-and-competition — arguing that prior benchmarks either ignore multi-agent dynamics entirely or fail to distinguish easy from hard forms of coordination.

## Method / Architecture
- Seven sub-stages spanning three tiers of difficulty: single-agent, paired-agent, and multi-agent (cooperative and competitive) scenarios.
- Evaluates both proprietary (API-based) and open-source models across the full difficulty gradient.

## Key Findings
- API-based models perform well on simple tasks, but open-source small models struggle even at the easy tier.
- On difficult tasks requiring genuine collaborative or competitive ability, even strong proprietary models show substantial room for improvement — the gap between "acts alone competently" and "coordinates well with others" is large and did not close with model scale alone.

## Relation to Other Papers
- A difficulty-tiered complement to [[zhu2025multiagentbench]]; the two are not cross-validated against each other on shared tasks, which the accompanying literature review names as part of the "fragmented evaluation protocols" gap.

## Notes
Useful specifically for isolating *where* on the difficulty curve a system's coordination ability breaks down, rather than only reporting one aggregate score.
