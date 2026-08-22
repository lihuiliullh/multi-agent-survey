# ChatDev: Communicative Agents for Software Development

**Authors:** Chen Qian, Wei Liu, Hongzhang Liu, Nuo Chen, Yufan Dang, Jiahao Li, Cheng Yang, Weize Chen, Yusheng Su, Xin Cong, Juyuan Xu, Dahai Li, Zhiyuan Liu, Maosong Sun
**Venue / Year:** ACL 2024 (arXiv 2023)
**Links:** [arXiv:2307.07924](https://arxiv.org/abs/2307.07924) · [Local PDF](../../papers/qian2023chatdev.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #framework #software-engineering #rigid-pipeline

## Summary
ChatDev formalizes a software company as a "chat chain": each development phase (design, coding, testing, documentation) is broken into atomic subtasks handled by a short two-role dialogue (an instructor and an assistant), with the chain structure itself acting as the coordination mechanism. A companion technique, "communicative dehallucination," has agents ask clarifying questions mid-dialogue rather than proceeding on an assumption.

## Method / Architecture
- Waterfall-like phase sequence (design → coding → testing → documentation), each phase decomposed into atomic chat sessions with a fixed instructor/assistant dyad.
- Communicative dehallucination: the assistant role is prompted to request missing details rather than silently guessing, reducing downstream error propagation.
- Uses both natural language (for design discussion) and programming language (for debugging), finding each medium suits different subtasks.

## Key Findings
- Completes an entire small software-development cycle in under seven minutes at sub-dollar API cost — a strong efficiency result, though code-quality evaluation is narrower than the efficiency claim.
- Structuring communication as short, atomic, role-bound exchanges reduces the drift seen in longer open-ended multi-agent dialogues.

## Relation to Other Papers
- Twin rigid-pipeline paper to [[hong2023metagpt]]; both are cited together throughout this corpus as the two canonical hierarchical/SOP-style software-engineering frameworks.
- Targeted directly by the safety paper [[tian2023evilgeniuses]] (evaluated as one of three attacked frameworks alongside CAMEL and MetaGPT) and used as a case study in [[yan2025beyondselftalk]]'s hierarchical-architecture category.
- Its "chat chain" pattern is one of the "hierarchical, cooperation" architecture/goal cells catalogued in [[yan2025beyondselftalk]]'s Table 1.

## Notes
The efficiency numbers (cost, wall-clock time) are the paper's most distinctive and most-cited empirical contribution, more so than raw code-correctness scores.
