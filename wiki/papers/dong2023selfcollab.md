# Self-collaboration Code Generation via ChatGPT

**Authors:** Yihong Dong, Xue Jiang, Zhi Jin, Ge Li
**Venue / Year:** arXiv preprint, 2023 (later ACM TOSEM 2024)
**Links:** [arXiv:2304.07590](https://arxiv.org/abs/2304.07590) · [Local PDF](../../papers/dong2023selfcollab.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #code-generation #persona #single-model-team

## Summary
Assigns a single LLM multiple software-team personas (e.g. analyst, coder, tester) that take turns within one self-collaborative dialogue, rather than instantiating separate model calls per role. The team structure comes from prompting, not from separate agent processes — an important, often-overlooked distinction from genuinely multi-agent frameworks like ChatDev or MetaGPT.

## Method / Architecture
- One underlying model plays several role personas in sequence within a single extended dialogue.
- Roles mirror a small software team (requirements analysis, coding, testing/review), each persona critiquing or building on the previous persona's output.

## Key Findings
- Persona-based self-collaboration improves code correctness over direct single-shot generation, demonstrating that role structure alone — even without separate model instances — captures some of the benefit attributed to multi-agent pipelines.

## Relation to Other Papers
- The code-generation-specific precursor to the more general single-model persona-switching method in [[wang2023cognitivesynergy]].
- A useful methodological counterpoint to [[qian2023chatdev]] and [[hong2023metagpt]]: raises the question of how much of their reported gain comes from genuinely separate agents vs. simply structured, role-conditioned prompting.

## Notes
Worth flagging explicitly in any synthesis: this paper's positive result is a caution against attributing all multi-agent gains to "more agents" — some of the benefit may just be persona-structured prompting on one model.
