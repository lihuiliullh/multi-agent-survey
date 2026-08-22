# Scaling Large Language Model-based Multi-Agent Collaboration (MacNet)

**Authors:** Chen Qian, Zihao Xie, YiFei Wang, Wei Liu, Kunlun Zhu, Hanchen Xia, Yufan Dang, Zhuoyun Du, Weize Chen, Cheng Yang, Zhiyuan Liu, Maosong Sun
**Venue / Year:** ICLR 2025 (arXiv 2024)
**Links:** [arXiv:2406.07155](https://arxiv.org/abs/2406.07155) · [Local PDF](../../papers/qian2024macnet.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #topology #scaling-law #ablation

## Summary
The corpus's single largest-scale topology study: agents are organized into a directed-acyclic-graph network (MacNet) and scaled up to over a thousand collaborating agents, directly testing whether "more agents" behaves like a neural scaling law. Nearly every other architecture paper in this corpus tops out around 2–10 agents; this is the outlier that asks what changes past that.

## Method / Architecture
- Agents are nodes in a directed acyclic graph; edges define who reads whose output, generalizing chain/star/tree topologies into arbitrary DAGs.
- Systematically varies both the number of agents and the graph topology (regular vs. irregular) as independent variables.

## Key Findings
- Performance follows a logistic "collaborative scaling law" as agent count grows, distinct in shape from single-model neural scaling laws.
- Irregular topologies outperform regular ones (chains, stars, trees) at scale.
- Collaborative emergence appears earlier — at smaller effective scale — than comparable emergent gains from simply enlarging a single model.

## Relation to Other Papers
- The corpus's clearest evidence that the rigid-pipeline vs. dynamic-composition debate ([[hong2023metagpt]] vs. [[chen2023agentverse]]) is under-tested at scale — none of those frameworks report results anywhere near MacNet's agent counts.
- Its irregular-topology finding is corroborated only loosely by [[zhu2025multiagentbench]]'s finding that graph topology beats star/chain/tree, since the two papers use different task families.
- Directly relevant to the learned-topology approach in [[li2025adaptivegraphpruning]], which automates the topology choice MacNet studies by hand.

## Notes
Flagged in the accompanying literature review as closing (partially) the "under-characterized topology scaling" gap — but it remains a single data point, not a settled finding, since no other framework in this corpus has been tested at comparable scale.
