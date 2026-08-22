# Internet of Agents: Weaving a Web of Heterogeneous Agents for Collaborative Intelligence

**Authors:** Weize Chen, Ziming You, Ran Li, Yitong Guan, Chen Qian, Chenyang Zhao, Cheng Yang, Ruobing Xie, Zhiyuan Liu, Maosong Sun
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2407.07061](https://arxiv.org/abs/2407.07061) · [Local PDF](../../papers/chen2024internetofagents.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #protocol #interoperability #distributed

## Summary
IoA names and attacks three limitations shared by essentially every framework earlier in this corpus: ecosystem isolation (frameworks only work with agents built in their own ecosystem), single-device simulation (most frameworks assume one machine), and rigid, hard-coded communication pipelines. Its fix is explicitly modeled on the internet itself: an agent integration protocol, an instant-messaging-style architecture, and dynamic team formation.

## Method / Architecture
- A client/server split: the server is a central hub for agent registration, discovery, and message routing; clients wrap individual (possibly third-party) agents to speak the IoA protocol.
- Three-layer design on both sides (Interaction, Data, Foundation layers) separating team formation/communication from data management from network/security infrastructure.
- Autonomous team formation: agents dynamically discover and recruit collaborators via a searchable registry rather than being wired together in advance.

## Key Findings
- Integrating heterogeneous third-party agents (AutoGPT, Open Interpreter) achieves a 66–76% win rate over using those agents individually, across open-domain task evaluations and the GAIA benchmark.
- A GPT-3.5-based IoA implementation reaches performance close to or exceeding GPT-4-based single-agent baselines in retrieval-augmented QA, showing that better orchestration can partly substitute for a stronger backbone model.

## Relation to Other Papers
- Directly addresses the "ecosystem isolation" and "rigid communication" limitations visible in [[wu2023autogen]], [[hong2023metagpt]], and [[qian2023chatdev]].
- Cited in [[yan2025beyondselftalk]]'s communication-protocol section (MCP/A2A/ANP) as an early instance of a standardized inter-agent integration protocol.

## Notes
Marked "Work in progress" on the paper itself — treat specific win-rate numbers as preliminary rather than a settled benchmark result.
