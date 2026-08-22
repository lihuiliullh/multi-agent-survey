# AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation

**Authors:** Qingyun Wu, Gagan Bansal, Jieyu Zhang, Yiran Wu, Beibin Li, Erkang Zhu, Li Jiang, Xiaoyun Zhang, Shaokun Zhang, Jiale Liu, Ahmed Hassan Awadallah, Ryen W. White, Doug Burger, Chi Wang
**Venue / Year:** arXiv preprint, 2023 (Microsoft Research)
**Links:** [arXiv:2308.08155](https://arxiv.org/abs/2308.08155) · [Local PDF](../../papers/wu2023autogen.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #framework #conversation #general-purpose

## Summary
AutoGen is a general-purpose framework for building LLM applications out of multiple "conversable" agents rather than a single model call. Agents are customizable objects that can be backed by an LLM, a human, a tool, or a combination, and they interact by exchanging chat messages. Instead of prescribing one fixed collaboration pattern, AutoGen provides a library of composable conversation patterns — two-agent chat, sequential chat, group chat, hierarchical chat — that a developer assembles per task.

## Method / Architecture
- Core abstraction: a `ConversableAgent` that can send/receive messages, optionally call tools/code, and optionally defer to a human.
- Supports mixing LLM-backed agents, rule-based agents, and human-in-the-loop agents in the same conversation.
- Ships worked examples across math, coding, question answering, operations research, and decision-making, showing the same abstraction covers many task shapes.

## Key Findings
- A flexible conversation abstraction is sufficient to reproduce most published multi-agent design patterns (debate, reflection, hand-off, group chat) without a bespoke framework for each.
- Because the framework does not fix a collaboration protocol, reported "AutoGen" results are really results for whatever configuration a paper builds on top of it — the framework itself makes no accuracy claim in isolation.

## Relation to Other Papers
- Sits alongside [[hong2023metagpt]] and [[qian2023chatdev]] as one of the three earliest production-oriented multi-agent frameworks, but takes the opposite design stance (dynamic composition vs. their rigid role pipelines).
- [[chen2024internetofagents]] explicitly targets a limitation AutoGen shares with other early frameworks: single-device, closed-ecosystem agents.
- Reused as the experimental backbone by several later papers, e.g. [[wu2024shallweteamup]]'s SABM framework compares against it.

## Notes
Best read as infrastructure, not a method with its own benchmark result — its contribution is the abstraction, and its limitation (no prescribed protocol) is exactly what motivates the more opinionated frameworks below.
