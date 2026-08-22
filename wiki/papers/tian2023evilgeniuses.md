# Evil Geniuses: Delving into the Safety of LLM-based Agents

**Authors:** Yu Tian, Xiao Yang, Jingyuan Zhang, Yinpeng Dong, Hang Su
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2311.11855](https://arxiv.org/abs/2311.11855) · [Local PDF](../../papers/tian2023evilgeniuses.pdf)
**Category:** [[../categories/Category-Safety-and-Security]]
**Tags:** #safety #jailbreak #red-teaming #role-specialization

## Summary
The first systematic safety investigation of LLM-based agents (as opposed to plain LLMs), examining vulnerability along three axes: agent quantity, role definition, and attack level. Introduces "Evil Geniuses" (EG), a virtual chat-powered attacker team — Harmful Prompt Writer, Suitability Reviewer, Toxicity Tester — that autonomously generates and red-teams jailbreak prompts tailored to a target multi-agent framework's specific roles, evaluated against CAMEL, MetaGPT, and ChatDev.

## Method / Architecture
- Template-based attack strategy first isolates the effect of agent *quantity* on jailbreak success.
- EG's three roles use Red-Blue exercises (multi-turn attack/defense conversation) to iteratively refine prompt aggressiveness and authenticity relative to a target agent's original role.
- Distinguishes system-level attacks (modifying the overall company/system persona) from agent-level attacks (modifying one individual agent's persona while preserving its core function).

## Key Findings
- Attack success rate increases both with the number of agents in the target system and with higher attack levels — more agents means more surface area, not more safety through redundancy.
- A successful jailbreak of one agent tends to trigger a "domino effect," propagating similar compromise to other agents in the same system — multi-agent systems are less robust, not more, than an equivalent single LLM.
- Compromised multi-agent systems generate more harmful and stealthier content than a compromised standalone LLM.

## Relation to Other Papers
- Directly targets three of the frameworks in [[../categories/Category-Foundational-Architectures]] ([[li2023camel]], [[hong2023metagpt]], [[qian2023chatdev]]) as its evaluation testbed.
- The domino-effect finding is the conceptual predecessor to the self-replicating attack formalized in [[lee2024promptinfection]].
- Its finding that "more agents = more vulnerable" is in direct tension with [[chen2023agentverse]]'s optimistic framing of emergent group behavior — this paper documents the corresponding downside risk.

## Notes
First systematic safety paper in this corpus by publication date — establishes the "agent count increases attack surface" finding that essentially every later safety paper here (Red-Teaming Communication Attacks, Prompt Infection) builds on or extends.
