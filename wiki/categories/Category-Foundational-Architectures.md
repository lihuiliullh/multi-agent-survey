# Category: Foundational Architectures

**11 papers** · [[../Home|Back to Home]]

The frameworks that define *how* a group of LLM instances is organized into a working system: who plays which role, whether that role is fixed or dynamically assigned, and what artifact (chat message, structured document, memory stream) coordinates the group. The central tension running through this category is **rigid role pipelines vs. dynamic composition** — MetaGPT and ChatDev commit hard to the former; AutoGen and AgentVerse commit to the latter; nobody in this corpus directly settles which wins and when.

| Paper | One-line take |
|---|---|
| [[../papers/wu2023autogen]] | General conversable-agent abstraction; prescribes no single collaboration protocol |
| [[../papers/hong2023metagpt]] | Encodes human SOPs into a fixed software-engineering role pipeline |
| [[../papers/qian2023chatdev]] | "Chat chain" of atomic role dialogues + dehallucination for software dev |
| [[../papers/li2023camel]] | Two-agent role-play with "inception prompting," minimal human supervision |
| [[../papers/chen2023agentverse]] | Dynamic group composition; documents emergent group behavior, good and bad |
| [[../papers/park2023generative]] | Memory-stream + reflection architecture for believable social simulacra |
| [[../papers/sumers2023coala]] | Unifying theory: memory / action-space / decision-procedure vocabulary |
| [[../papers/zheng2023okragent]] | Corporate OKR ontology as a domain-agnostic hierarchical coordination scheme |
| [[../papers/li2023metaagents]] | Task-oriented coordination case study (job fair); reports where it breaks down |
| [[../papers/chen2024internetofagents]] | Internet-style protocol for distributed, heterogeneous, third-party agents |
| [[../papers/liu2023dylan]] | Dynamic team formation + inference-time deactivation of weak agents |

## Cross-cutting thread
See [[../papers/qi2026collaborationsurvey]] for how this whole category maps onto the "Integrate agents through collaboration" stage of a larger causal progression, and [[../papers/yan2025beyondselftalk]] for a communication-centric re-classification (Flat / Hierarchical / Team / Society / Hybrid) of the same systems.

## Related categories
[[Category-Reasoning-and-Coordination]] (mechanisms these architectures run) · [[Category-Safety-and-Security]] (what happens when these architectures are attacked) · [[Category-Surveys]] (broader taxonomies covering this category)
