# Dynamic LLM-Agent Network: An LLM-agent Collaboration Framework with Agent Team Optimization (DyLAN)

**Authors:** Zijun Liu, Yanzhe Zhang, Peng Li, Yang Liu, Diyi Yang
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2310.02170](https://arxiv.org/abs/2310.02170) · [Local PDF](../../papers/liu2023dylan.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #dynamic-topology #team-optimization #efficiency

## Summary
DyLAN argues that both a fixed number of agents and a static communication structure are unnecessary constraints. It automatically selects a team from a candidate pool and lets that team interact over a dynamic architecture, with an LLM-powered ranker that deactivates underperforming agents mid-task (agent team reformation) and an early-stopping mechanism for efficiency.

## Method / Architecture
- Two-stage paradigm: Team Optimization (select and configure the collaborating agents) then Task Solving (execute with dynamic reformation).
- Inference-time agent selection: an LLM ranker scores each agent's ongoing contribution and can drop low performers before the task completes.
- Early stopping avoids running full multi-round interaction when consensus/quality is already reached.

## Key Findings
- Outperforms strong static-team baselines across code generation, decision-making, general reasoning, and arithmetic reasoning tasks.
- Dynamic deactivation of low-performing agents improves both quality and efficiency relative to keeping a fixed team for the whole task.

## Relation to Other Papers
- A dynamic-topology counterpart to [[chen2023agentverse]]'s recruit-and-replace idea, but formalized with an explicit inference-time ranking/deactivation mechanism.
- Directly relevant to the topology-scaling gap discussed in [[qian2024macnet]] and to the task-adaptive topology learning in [[li2025adaptivegraphpruning]], which generalizes "which agents to keep" into a learned graph-pruning problem.

## Notes
One of several papers in this corpus (with [[li2025adaptivegraphpruning]] and [[qian2024macnet]]) converging on the same insight from different angles: fixed team size/topology is a real bottleneck, and adaptively right-sizing the team improves both accuracy and cost.
