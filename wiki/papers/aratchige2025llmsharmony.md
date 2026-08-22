# LLMs Working in Harmony: A Survey on the Technological Aspects of Building Effective LLM-Based Multi Agent Systems

**Authors:** R. M. Aratchige, W. M. K. S. Ilmini
**Venue / Year:** arXiv preprint, 2025
**Links:** [arXiv:2504.01963](https://arxiv.org/abs/2504.01963) · [Local PDF](../../papers/aratchige2025llmsharmony.pdf)
**Category:** [[../categories/Category-Surveys]]
**Tags:** #survey #architecture #planning #memory #frameworks

## Summary
A practitioner-oriented technology survey structured around four foundational areas needed to build effective LLM-based multi-agent systems: Architecture, Planning, Memory, and Technologies/Frameworks — reviewing specific named techniques in each area (rather than a system-level taxonomy) and offering practical recommendations for scalability, coordination, and adaptability.

## Method / Architecture
- **Architecture**: Conquer-and-Merge Discussion (Wang et al., explicitly Minsky's Society of Mind-inspired debate), Chain-of-Agents (sequential worker agents + manager for long-context tasks), Agent Forest (sampling-and-voting scaling), Mixture-of-Agents ([[wang2024moa]]).
- **Planning**: AdaPlanner (closed-loop plan refinement), ChatCoT (tool-augmented CoT), KnowAgent (action-knowledge-base-guided planning), RAP (retrieval-augmented planning), Tree of Thoughts ([[yao2023tot]]), ReAct (interleaved reasoning+acting).
- **Memory & Technologies**: vector databases, RAG, ChatDB, MemoryBank, RET-LLM, self-controlled memory; framework survey of AutoGen, CAMEL, CrewAI, MetaGPT, LangGraph.
- Each technique is tabulated with key features, strengths, and limitations (comparison tables per section).

## Key Findings
- Research on multi-agent *architectures* specifically is comparatively thin relative to single-agent planning/memory techniques — a gap the authors flag directly.
- Frameworks like Mixture-of-Agents and the ReAct planning model are highlighted as the clearest current innovations in role assignment and decision-making respectively.

## Relation to Other Papers
- A practitioner's-eye-view complement to [[yan2025beyondselftalk]]'s more theoretical communication-centric taxonomy and to [[wang2023autonomousagentssurvey]]'s architectural unification.
- Directly reviews [[wang2024moa]] and [[yao2023tot]] as its two headline "current innovations."

## Notes
Its comparison tables (Architecture, Planning) are a convenient one-stop reference for named techniques (AdaPlanner, ChatCoT, KnowAgent, RAP) that don't otherwise have dedicated pages in this wiki.
