# A Survey on Large Language Model based Autonomous Agents

**Authors:** Lei Wang, Chen Ma, Xueyang Feng, Zeyu Zhang, Hao Yang, Jingsen Zhang, Zhiyuan Chen, Jiakai Tang, Xu Chen, Yankai Lin, Wayne Xin Zhao, Zhewei Wei, Ji-Rong Wen
**Venue / Year:** Frontiers of Computer Science, 2025 (arXiv 2023, revised through 2026)
**Links:** [arXiv:2308.11432](https://arxiv.org/abs/2308.11432) · [Local PDF](../../papers/wang2023autonomousagentssurvey.pdf)
**Category:** [[../categories/Category-Surveys]]
**Tags:** #survey #architecture #construction #application #evaluation

## Summary
One of the earliest and most cited general surveys of LLM-based autonomous agents, proposing a unified four-module architecture — Profile, Memory, Planning, Action — that most existing agent designs can be mapped onto, then organizing the field around three questions: how agents are constructed, where they're applied (social science, natural science, engineering), and how they're evaluated.

## Method / Architecture
- **Profile**: demographic/personality/social information defining an agent's role, generated via handcrafting, LLM-generation, or dataset-alignment methods.
- **Memory**: structure (unified vs. hybrid) and operations (reading, writing, reflection) governing how an agent's experience is stored and retrieved.
- **Planning**: with or without feedback, single-path vs. multi-path reasoning, or external planners.
- **Action**: target (task completion, exploration, communication), production mechanism, action space (tools, self-knowledge), and impact on the environment/internal state.
- The unified framework is explicitly analogous to network architecture design (structure), with capability acquisition analogous to learning parameters.

## Key Findings
- A four-module unified framework can retrospectively describe the great majority of published LLM-agent designs, providing a common vocabulary for comparison.
- Compares agents to reinforcement-learning agents, noting LLM-based agents' key advantages: richer internal world knowledge (informed action without domain-specific training), natural-language interfaces (flexibility, explainability).

## Relation to Other Papers
- Broader in scope than [[sumers2023coala]] (which focuses tightly on memory/action/decision) — this survey's Profile module and applications/evaluation sections extend beyond CoALA's scope.
- Its unified framework is the direct ancestor of the profile-generation strategies described for [[park2023generative]], [[hong2023metagpt]], [[qian2023chatdev]], and [[dong2023selfcollab]] (all cited as examples of the "handcrafting method" for agent profiles).

## Notes
Notably long-lived — the paper has been revised through 2026, making it one of the few "living" surveys in this corpus rather than a fixed snapshot.
