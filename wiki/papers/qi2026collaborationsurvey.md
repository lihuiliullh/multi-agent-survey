# Beyond Individual Intelligence: Surveying Collaboration, Failure Attribution, and Self-Evolution in LLM-based Multi-Agent Systems

**Authors:** Shihao Qi, Jie Ma, Rui Xing, Wei Guo, Xiao Huang, Zhitao Gao, Jianhao Deng, Jun Liu, Lingling Zhang, Bifan Wei, Boqian Yang, Pinghui Wang, Jianwen Sun, Jing Tao, Yaqiang Wu, Hui Liu, Yu Yao, Tongliang Liu
**Venue / Year:** arXiv preprint, 2026
**Links:** [arXiv:2605.14892](https://arxiv.org/abs/2605.14892) · [Local PDF](../../papers/qi2026collaborationsurvey.pdf)
**Category:** [[../categories/Category-Surveys]]
**Tags:** #survey #failure-attribution #self-evolution #unified-framework

## Summary
The most structurally ambitious survey in this corpus: argues that individual-agent capability, multi-agent collaboration, and agent self-evolution have been surveyed separately, with the causal dependencies between them left largely unexamined. Proposes the **LIFE** progression — **L**ay the capability foundation → **I**ntegrate agents through collaboration → **F**ind faults through attribution → **E**volve through autonomous self-improvement — as a unified, causally-linked review structure.

## Method / Architecture
- **Individual Intelligence** (Ch. 2): reasoning, memory, planning, tool use, evaluation for single agents — the foundation everything else builds on.
- **Multi-Agent Collaboration** (Ch. 3): role/capability/allocation, communication modes/protocols, centralized/distributed/hybrid orchestration topology, interaction patterns.
- **Failure Attribution** (Ch. 4): a formal failure taxonomy (system structure, execution stages, causal lifecycle) and attribution methods — data-driven, constraint-guided, causal-inference (directly citing the approach later detailed in [[ma2025failureattribution]]).
- **Self-Evolution** (Ch. 5): a formal definition and taxonomy split into Agentic, Systemic, and Meta self-evolution.
- Explicitly frames each stage as both depending on and constraining the next — you cannot meaningfully evolve a system without first being able to attribute its failures, and you cannot attribute failures without first understanding its collaboration structure.

## Key Findings
- In tightly coupled multi-agent systems, a single localized error (a hallucinated fact, a misrouted message, an incorrect tool call) can propagate through successive interaction rounds, producing failures whose root cause becomes progressively harder to trace as execution trajectories grow longer.
- Existing systems largely lack the ability to translate diagnostic insight into structural adaptation (reorganizing topology, revising roles, refining policies) — attribution and self-correction are treated as separate, disconnected problems in most current work.

## Relation to Other Papers
- Provides the broadest unifying frame for nearly every category in this wiki: [[../categories/Category-Foundational-Architectures]] maps to "Integrate," [[ma2025failureattribution]] maps to "Find faults," and the self-evolution taxonomy points toward capabilities not yet well-represented elsewhere in this corpus.
- Its emphasis on communication modes/protocols/topology overlaps substantially with [[yan2025beyondselftalk]], though LIFE's scope is broader (adding failure attribution and self-evolution as explicit later stages).

## Notes
The newest paper in this corpus by publication date (2026) and arguably the best entry point for understanding how the other 56 papers relate to each other as stages of one longer research arc, rather than as an unordered list of independent contributions.
