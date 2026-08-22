# Generative Agents: Interactive Simulacra of Human Behavior

**Authors:** Joon Sung Park, Joseph C. O'Brien, Carrie J. Cai, Meredith Ringel Morris, Percy Liang, Michael S. Bernstein
**Venue / Year:** UIST 2023 (arXiv 2023)
**Links:** [arXiv:2304.03442](https://arxiv.org/abs/2304.03442) · [Local PDF](../../papers/park2023generative.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #memory #social-simulation #believability

## Summary
Rather than task-solving collaborators, these agents are believable simulacra of everyday human behavior. The paper's lasting contribution is architectural: a memory stream of raw observations, a reflection mechanism that periodically synthesizes those observations into higher-level insights, and a planning module that retrieves relevant memories to decide the next action — demonstrated with 25 agents in a Sims-like sandbox town.

## Method / Architecture
- **Memory stream**: an append-only log of every observation, timestamped and scored for recency/importance/relevance at retrieval time.
- **Reflection**: periodically triggered synthesis step that distills raw memories into higher-level statements ("I am worried about my exam") which themselves become retrievable memories.
- **Planning & reacting**: memories are retrieved to build day-level plans, which are re-evaluated (and revised) as new observations arrive.

## Key Findings
- The memory-stream-plus-reflection architecture produces socially coherent, believable long-horizon behavior — agents remember relationships, propagate news, and coordinate group activities without being explicitly scripted to.
- Believability was assessed mainly via human ratings; no formal fidelity metric is proposed, and the 25 agents act largely independently rather than as one shared-memory team.

## Relation to Other Papers
- The dominant memory architecture reused across social-simulation successors: [[altera2024projectsid]] and [[piao2025agentsociety]] both scale this idea up by orders of magnitude in agent count.
- Contrasted in the accompanying survey [[mou2024society]] against scenario- and society-level simulation, where Generative Agents sits at the individual/scenario boundary.
- Its reflection mechanism is a conceptual ancestor of the verbal self-critique in [[shinn2023reflexion]], though the two were developed independently around the same time.

## Notes
This is the paper most cited by later work in this corpus purely for its memory architecture, independent of the social-simulation application it was built for.
