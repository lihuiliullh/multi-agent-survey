# Beyond Self-Talk: A Communication-Centric Survey of LLM-Based Multi-Agent Systems

**Authors:** Bingyu Yan, Zhibo Zhou, Litian Zhang, Lian Zhang, Ziyi Zhou, Dezhuang Miao, Zhoujun Li, Chaozhuo Li
**Venue / Year:** arXiv preprint, 2025
**Links:** [arXiv:2502.14321](https://arxiv.org/abs/2502.14321) · [Local PDF](../../papers/yan2025beyondselftalk.pdf)
**Category:** [[../categories/Category-Surveys]]
**Tags:** #survey #communication #taxonomy #protocols

## Summary
Argues that existing LLM-MAS surveys categorize systems by application domain or architecture but overlook the central role communication plays in coordinating agent behavior — this survey is explicitly organized around communication instead. Proposes a two-level framework: system-level communication (architecture, goals, protocols) and system-internal communication (strategies, paradigms, objects, content).

## Method / Architecture
- **System-level communication**: five canonical architectures — Flat, Hierarchical, Team, Society, Hybrid — each with a communication goal (Cooperation, Competition, Mixed), plus emerging standardized protocols: MCP, A2A, ANP.
- **System-internal communication**: strategy (one-by-one, simultaneous-talk, simultaneous-talk-with-summarizer), paradigm (message passing, speech act, blackboard), object (self, other agents, environment, human), content (explicit: natural language/code/data; implicit: behavioral feedback, environment signal).
- Grounds the taxonomy in traditional communication theory (source/channel concepts) and traditional multi-agent systems (symbolic ACL/KQML protocols, learning-based MARL communication).

## Key Findings
- Provides a large representative table (Table 1) mapping dozens of named systems to their communication architecture and goal — e.g. ChatDev/MetaGPT/AutoDefense as Hierarchical+Cooperation, MetaGPT-adjacent systems as Team, Generative Agents/GovSim/EconAgent as Society.
- Identifies open challenges: scalability, security vulnerabilities, inadequate benchmarking, and multimodal integration — largely consistent with the gaps independently identified in the accompanying literature review.

## Relation to Other Papers
- The most systematically communication-focused survey in this corpus; explicitly positions [[chen2024internetofagents]]'s protocol work and the architecture choices of [[hong2023metagpt]]/[[chen2023agentverse]] within one coherent taxonomy.
- Directly names the security gap that [[tian2023evilgeniuses]] and [[lee2024promptinfection]] address empirically.

## Notes
The best single reference in this wiki for placing any new or existing system into a standard architecture/goal/protocol vocabulary — its Table 1 alone is a useful index into much of the rest of this corpus.
