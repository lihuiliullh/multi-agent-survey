# MultiAgentBench: Evaluating the Collaboration and Competition of LLM Agents

**Authors:** Kunlun Zhu, Hongyi Du, Zhaochen Hong, Xiaocheng Yang, Shuyi Guo, Zhe Wang, Zhenhailong Wang, Cheng Qian, Xiangru Tang, Heng Ji, Jiaxuan You
**Venue / Year:** ACL 2025 (arXiv 2025)
**Links:** [arXiv:2503.01935](https://arxiv.org/abs/2503.01935) · [Local PDF](../../papers/zhu2025multiagentbench.pdf)
**Category:** [[../categories/Category-Evaluation-and-Benchmarks]]
**Tags:** #benchmark #multi-agent #topology #collaboration-quality

## Summary
Closes a gap [[liu2023agentbench]] leaves open: makes inter-agent coordination and competition the actual object of evaluation, using milestone-based key performance indicators rather than only final task success, and explicitly compares star, chain, tree, and graph coordination topologies plus strategies like group discussion and cognitive planning.

## Method / Architecture
- Milestone-based KPIs measure collaboration quality along the way, not just the end result.
- Explicit topology comparison: star, chain, tree, and graph communication structures evaluated under the same task set.
- Tests coordination strategies (group discussion, cognitive planning) as an independent design axis from topology.

## Key Findings
- Graph topology performs best among the compared coordination protocols on the paper's research scenario.
- Cognitive planning improves milestone achievement rates by roughly 3 percentage points.
- gpt-4o-mini reaches the highest average task score among tested backbones — a reminder that backbone choice and orchestration quality are somewhat separable variables.

## Relation to Other Papers
- The most directly multi-agent-native benchmark in this corpus; explicitly designed to answer questions [[liu2023agentbench]] cannot (since that benchmark evaluates single agents).
- Its graph-topology result loosely corroborates [[qian2024macnet]]'s finding that irregular topologies beat regular ones, though on different task families — the two results are complementary, not a direct replication.
- One of the two multi-agent-specific benchmarks (with [[wang2024battleagentbench]]) that the accompanying literature review flags as mutually incompatible in metrics/environments — a named "fragmented evaluation" gap.

## Notes
Code released as MARBLE; a good starting point if you want a benchmark that scores coordination quality itself rather than only final task accuracy.
