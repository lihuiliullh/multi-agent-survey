# MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework

**Authors:** Sirui Hong, Mingchen Zhuge, Jiaqi Chen, Xiawu Zheng, Yuheng Cheng, Ceyao Zhang, Jinlin Wang, Zili Wang, Steven Ka Shing Yau, Zijuan Lin, Liyang Zhou, Chenyu Ran, Lingfeng Xiao, Chenglin Wu, Jürgen Schmidhuber
**Venue / Year:** ICLR 2024 (arXiv 2023)
**Links:** [arXiv:2308.00352](https://arxiv.org/abs/2308.00352) · [Local PDF](../../papers/hong2023metagpt.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #framework #software-engineering #rigid-pipeline

## Summary
MetaGPT's core bet is that naively chaining LLM agents accumulates cascading hallucinations across turns, and that the fix is to encode human Standardized Operating Procedures (SOPs) directly into the pipeline. Agents are assigned fixed software-engineering roles (Product Manager, Architect, Project Manager, Engineer, QA Engineer) and pass structured intermediate artifacts (PRDs, design docs, task lists) down an assembly line, rather than a free-form chat.

## Method / Architecture
- A profiling module assigns each agent a role via a handcrafted persona (name, responsibilities, expected output schema).
- Each role produces a structured document consumed as input by the next role — the shared artifact, not open dialogue, is the coordination mechanism.
- A publish-subscribe message pool lets any agent read any prior artifact without needing point-to-point wiring.

## Key Findings
- On software-engineering benchmarks, SOP-encoded pipelines generate more coherent and correct solutions than chat-based multi-agent baselines that lack a structured intermediate-artifact contract.
- The structured-artifact approach reduces (but does not eliminate) the logic-inconsistency failures common in unstructured multi-turn LLM chains.

## Relation to Other Papers
- Direct rigid-pipeline counterpart to [[qian2023chatdev]] (same problem domain, similar SOP philosophy, different mechanism — chat chain vs. document hand-off).
- Contrasts with the dynamic-composition philosophy of [[chen2023agentverse]] and [[wu2023autogen]] — this is the central "rigid vs. dynamic" debate discussed throughout this corpus.
- Cited as a canonical hierarchical-architecture example in the survey [[yan2025beyondselftalk]] and the taxonomy in [[wang2023autonomousagentssurvey]].

## Notes
One of the largest PDFs in this corpus (many appendix case studies); the core mechanism is fully stated in the first ~5 pages via the unified profiling→memory→planning→action framing later generalized by [[sumers2023coala]].
