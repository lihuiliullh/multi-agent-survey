# CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society

**Authors:** Guohao Li, Hasan Abed Al Kader Hammoud, Hani Itani, Dmitrii Khizbullin, Bernard Ghanem
**Venue / Year:** NeurIPS 2023 (arXiv 2023)
**Links:** [arXiv:2303.17760](https://arxiv.org/abs/2303.17760) · [Local PDF](../../papers/li2023camel.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #framework #role-play #minimal-supervision

## Summary
CAMEL addresses a problem specific to early chat-based LLM agents: keeping a multi-turn task on track had required a human to keep re-steering the conversation. Its "inception prompting" technique assigns each of two agents a role and a shared task specification once at the start (e.g. an AI User and an AI Assistant), after which the pair proceeds autonomously without further human intervention.

## Method / Architecture
- Role-playing framework: one agent role issues instructions, the other executes and reports back, both grounded in a single shared task prompt fixed at inception.
- Inception prompts are engineered to keep both agents in character and aligned with the human's original intent across many turns.
- A secondary contribution: the resulting multi-turn role-play transcripts are themselves a reusable dataset for studying agent-society behavior.

## Key Findings
- Two agents with fixed, complementary roles and a single shared task specification can complete extended tasks autonomously, with cooperation quality that scales with how well the inception prompt anchors both roles.
- Recorded society-of-agents dialogues are useful training/analysis data independent of the task they were generated to solve.

## Relation to Other Papers
- One of the two-agent-scope frameworks contrasted with the larger, dynamically-composed groups in [[chen2023agentverse]].
- Attacked directly in [[tian2023evilgeniuses]]'s safety evaluation as one of three role-play frameworks vulnerable to jailbreak propagation.
- Its role-playing pattern recurs as the seed idea behind later persona-based single-LLM methods like [[wang2023cognitivesynergy]].

## Notes
Scope is deliberately minimal (two agents) — this is a feature for studying clean role dynamics, but it means CAMEL's cooperation claims don't automatically generalize to larger societies (see [[qian2024macnet]] for what changes at scale).
