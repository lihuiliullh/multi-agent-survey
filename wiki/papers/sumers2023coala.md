# Cognitive Architectures for Language Agents (CoALA)

**Authors:** Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan, Thomas L. Griffiths
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2309.02427](https://arxiv.org/abs/2309.02427) · [Local PDF](../../papers/sumers2023coala.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #theory #framework #memory #action-space

## Summary
CoALA is not itself a multi-agent system but a unifying theoretical vocabulary for comparing the many architecturally distinct systems already in the field. It characterizes any language agent by three components — a modular memory system, a structured action space (internal actions on memory vs. external actions on the environment), and a general decision procedure for choosing among them — explicitly drawing an analogy to classical cognitive architectures from symbolic AI.

## Method / Architecture
- Memory: split into working memory and several long-term stores (episodic, semantic, procedural).
- Action space: internal actions (retrieval, reasoning, learning) vs. external actions (grounding actions on the environment/tools).
- Decision procedure: a generalized propose-evaluate-select loop over candidate actions, applicable to any language agent regardless of its specific implementation.

## Key Findings
- A single memory/action/decision decomposition can retrospectively describe most existing agent designs (ReAct, Reflexion, Voyager, generative agents, etc.), enabling apples-to-apples comparison across otherwise incompatible architectures.
- The paper is explicitly a conceptual framework, not an empirically validated multi-agent system — it makes no new task-performance claim.

## Relation to Other Papers
- Used as an analytic lens for comparing [[hong2023metagpt]]'s rigid SOP pipeline, [[li2023camel]]'s role-play loop, and [[chen2023agentverse]]'s dynamic composition on common terms.
- Its memory/action/decision decomposition is implicitly reused by later surveys, notably [[wang2023autonomousagentssurvey]]'s profile-memory-planning-action framework and [[zhang2024memorysurvey]]'s memory taxonomy.

## Notes
Best treated as a shared vocabulary layer for this whole wiki rather than a primary-source result — most category pages cross-reference it when describing an agent's "architecture."
