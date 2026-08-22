# Unleashing the Emergent Cognitive Synergy in Large Language Models: A Task-Solving Agent through Multi-Persona Self-Collaboration

**Authors:** Zhenhailong Wang, Shaoguang Mao, Wenshan Wu, Tao Ge, Furu Wei, Heng Ji
**Venue / Year:** NAACL 2024 (arXiv 2023)
**Links:** [arXiv:2307.05300](https://arxiv.org/abs/2307.05300) · [Local PDF](../../papers/wang2023cognitivesynergy.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #persona #single-model-team #cognitive-synergy

## Summary
Generalizes the persona-switching idea in [[dong2023selfcollab]] beyond code generation: a single LLM dynamically identifies and adopts whichever personas are useful for a given general task, then has those personas collaborate through multi-turn self-dialogue — explicitly framed as an alternative to instantiating multiple separate model calls.

## Method / Architecture
- The model first identifies which personas (expert roles) are relevant to the task at hand, rather than using a fixed persona set.
- Personas interact through several turns of self-dialogue within one model, each persona critiquing or extending the others' contributions.

## Key Findings
- Multi-persona self-collaboration on a single model captures much of the "cognitive synergy" benefit normally attributed to genuinely multi-agent systems, at lower infrastructure cost (no need to instantiate/coordinate separate agent processes).

## Relation to Other Papers
- Direct generalization of [[dong2023selfcollab]] from code generation to general task-solving.
- Raises the same methodological question as its predecessor about how much of the gain reported by systems like [[chen2023agentverse]] or [[hong2023metagpt]] is attributable to genuinely separate agents versus role-structured prompting.

## Notes
Together with [[dong2023selfcollab]], this forms a distinct "single-model, multi-persona" thread that sits adjacent to — but is architecturally different from — the genuinely multi-instance systems in the Foundational Architectures category.
