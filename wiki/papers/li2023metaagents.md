# MetaAgents: Simulating Interactions of Human Behaviors for LLM-based Task-oriented Coordination via Collaborative Generative Agents

**Authors:** Yuan Li, Yixuan Zhang, Lichao Sun
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2310.06500](https://arxiv.org/abs/2310.06500) · [Local PDF](../../papers/li2023metaagents.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #social-simulation #coordination #limitations

## Summary
MetaAgents studies whether generative-agent-style architectures can coordinate within a *task-oriented* social context, not just simulate believable behavior in isolation. It equips agents with human-like reasoning and specialized skills and places them in a simulated job-fair environment as a case study, explicitly probing coordination rather than individual believability.

## Method / Architecture
- Collaborative generative agents combine consistent behavior patterns (persona, memory) with task-solving abilities.
- Case study: a simulated job fair where agents (job-seekers, recruiters) must coordinate to reach task-oriented outcomes, not just converse naturally.

## Key Findings
- The framework achieves promising coordination performance in the job-fair scenario, but the authors explicitly surface limitations that hinder effectiveness once coordination tasks become more complex — a candid negative result rare in this corpus.

## Relation to Other Papers
- Bridges [[park2023generative]]'s believability-focused architecture and the task-oriented coordination concerns of [[chen2023agentverse]] and [[zhang2023coela]].
- Its documented coordination-scaling limitation anticipates the broader "topology at scale" gap named in the accompanying literature review and addressed partially by [[qian2024macnet]].

## Notes
Notable for explicitly reporting where its own approach breaks down rather than only reporting successes — useful as a grounded limitations reference when writing gap analyses.
