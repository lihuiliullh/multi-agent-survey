# Adaptive Graph Pruning for Multi-Agent Communication (AGP)

**Authors:** Boyi Li, Zhonghan Zhao, Der-Horng Lee, Gaoang Wang
**Venue / Year:** ECAI 2025 (arXiv 2025)
**Links:** [arXiv:2506.02951](https://arxiv.org/abs/2506.02951) · [Local PDF](../../papers/li2025adaptivegraphpruning.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #topology #learned-graph #efficiency #token-cost

## Summary
Most multi-agent systems in this corpus fix both the number of agents and the communication topology by hand (chains, stars, trees, or complete graphs) or, at best, optimize edge weights within a fixed agent pool. AGP instead *jointly* learns both how many agents to use (hard-pruning) and how they should be wired (soft-pruning) per task, via a two-stage graph-neural-network training procedure.

## Method / Architecture
- **Stage I**: samples many communication topologies from an agent pool and trains soft-pruning networks per agent-quantity to find near-optimal complete-graph configurations, building a supervision dataset.
- **Stage II**: a graph auto-encoder jointly optimizes hard-pruning (a node mask deciding which agents to keep) and soft-pruning (edge weights) within a maximum complete graph, sharing a latent representation between the two.
- Trained and evaluated across three task categories: general reasoning, mathematical reasoning, code generation (460 supervision graphs total).

## Key Findings
- State-of-the-art results across six benchmarks, improving 2.58%–9.84% over prior fixed- or edge-only-optimized topologies.
- Fully task-adaptive: dynamically right-sizes both agent count and topology per task rather than using one static structure for everything.
- Highly token-economical: over 90% reduction in token consumption versus baselines, reaching strong performance within roughly ten training steps.

## Relation to Other Papers
- Directly automates the topology-selection problem that [[qian2024macnet]] studies via manual ablation and that [[liu2023dylan]] addresses via inference-time agent deactivation.
- Its finding that dynamically-shrunk graphs beat fixed complete graphs reinforces [[zhu2025multiagentbench]]'s topology comparison (star/chain/tree/graph) from a learned rather than hand-designed angle.

## Notes
One of the most recent (2025) and most quantitatively rigorous papers in this corpus regarding cost — a strong candidate reference for anyone optimizing multi-agent systems for token budget rather than only accuracy.
