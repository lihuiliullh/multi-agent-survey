# Agents Meet OKR: An Object and Key Results Driven Agent System with Hierarchical Self-Collaboration and Self-Evaluation

**Authors:** Yi Zheng, Chongyang Ma, Kanle Shi, Haibin Huang
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2311.16542](https://arxiv.org/abs/2311.16542) · [Local PDF](../../papers/zheng2023okragent.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #hierarchical #self-evaluation #planning

## Summary
OKR-Agent borrows the corporate "Objectives and Key Results" planning framework as its coordination structure: a primary agent decomposes a task description into candidate high-level objectives, then spins up additional agents to pursue key results under each objective, with a multi-level evaluation module scoring progress at every level of the hierarchy.

## Method / Architecture
- Two novel modules: hierarchical OKR generation (turns a task description into a tree of objectives → key results) and multi-level evaluation (scores execution at each tree level, not just the final output).
- Reflects an explicit design observation: task-solving both benefits from specialized per-subtask agents and follows a naturally hierarchical execution structure (strategic planning above, detailed execution below).

## Key Findings
- Structuring the hierarchy around a business-planning ontology (objectives/key-results) gives a reusable, human-interpretable decomposition scheme that generalizes beyond any single task type, unlike domain-specific pipelines (e.g. software-engineering SOPs).
- Multi-level evaluation (checking intermediate key-result progress, not only the final answer) catches errors earlier than end-to-end scoring.

## Relation to Other Papers
- A hierarchical-architecture sibling to [[hong2023metagpt]], but domain-agnostic rather than software-engineering-specific.
- Its multi-level evaluation idea anticipates the "critical step" localization problem tackled more rigorously (via causal inference) in [[ma2025failureattribution]].

## Notes
One of several papers in this corpus that borrows a human organizational framework (here, OKRs; elsewhere, SOPs) as a ready-made coordination ontology rather than designing one from scratch.
