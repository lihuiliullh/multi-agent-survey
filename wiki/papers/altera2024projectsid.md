# Project Sid: Many-agent Simulations Toward AI Civilization

**Authors:** Altera.AL, Andrew Ahn, Nic Becker, Stephanie Carroll, Nico Christie, Manuel Cortes, Arda Demirci, Melissa Du, Frankie Li, Shuying Luo, Peter Y Wang, Mathew Willows, Feitong Yang, Guangyu Robert Yang
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2411.00114](https://arxiv.org/abs/2411.00114) · [Local PDF](../../papers/altera2024projectsid.pdf)
**Category:** [[../categories/Category-Social-Simulation]]
**Tags:** #social-simulation #scale #emergent-society #architecture

## Summary
Pushes agent-society simulation two to three orders of magnitude past [[park2023generative]]'s 25 agents, running 10 to 1000+ AI agents in a persistent Minecraft-based environment. Introduces PIANO (Parallel Information Aggregation via Neural Orchestration), an architecture designed to keep an agent coherent across multiple simultaneous output streams while interacting with both humans and many other agents in real time.

## Method / Architecture
- PIANO architecture: parallel processing of multiple concurrent information streams (perception, social context, planning) that must be aggregated into one coherent agent output, rather than a single sequential reasoning chain.
- Large persistent multi-agent society (10–1000+ agents) with real-time interaction, in a Minecraft-based world.

## Key Findings
- At scale, agent societies autonomously develop specialized roles, collectively adapt shared rules, and exhibit cultural transmission between agents — emergent social structure, not scripted.

## Relation to Other Papers
- The largest-scale social-simulation architecture in this corpus alongside [[piao2025agentsociety]]; both are direct scale-up successors to [[park2023generative]]'s memory-and-reflection architecture.
- Complements [[qian2024macnet]]'s finding about topology at scale, but for open-ended social behavior rather than task-solving performance.

## Notes
PIANO's core problem — keeping one agent coherent across many simultaneous interaction streams — is a distinct scaling challenge from MacNet's (coordinating many separate agents), worth not conflating when discussing "scale" in this corpus.
