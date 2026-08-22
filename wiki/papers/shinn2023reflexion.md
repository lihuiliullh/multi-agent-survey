# Reflexion: Language Agents with Verbal Reinforcement Learning

**Authors:** Noah Shinn, Federico Cassano, Edward Berman, Ashwin Gopinath, Karthik Narasimhan, Shunyu Yao
**Venue / Year:** NeurIPS 2023
**Links:** [arXiv:2303.11366](https://arxiv.org/abs/2303.11366) · [Local PDF](../../papers/shinn2023reflexion.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #self-critique #single-agent #memory

## Summary
Technically a single-agent method, but close enough to the multi-agent reasoning literature to be a load-bearing reference throughout this corpus. Instead of updating model weights from an environment reward signal, a Reflexion agent verbally critiques its own failed attempt in natural language and stores that critique in an episodic buffer that conditions the next attempt — reinforcement learning without gradient updates.

## Method / Architecture
- After a failed trial, the agent generates a natural-language self-reflection on what went wrong.
- Reflections accumulate in an episodic memory buffer, which is included in the prompt context for subsequent attempts.
- No fine-tuning or weight updates — all "learning" happens in the prompt/context across trials.

## Key Findings
- Verbal self-reinforcement improves trial-to-trial performance without the sample cost or infrastructure of traditional RL fine-tuning.
- The mechanism is agent-count-agnostic in principle, which is why several genuinely multi-agent systems reuse it as the "revise my own position" step between rounds.

## Relation to Other Papers
- Its episodic-critique-buffer idea is reused inside multi-agent self-collaboration pipelines such as [[wang2023cognitivesynergy]] and debate variants like [[liang2023divergent]].
- Conceptual sibling to [[park2023generative]]'s reflection mechanism (both synthesize raw experience into higher-level guidance), developed independently around the same time.
- Extended into a proactive, pre-action form by [[wang2024devilsadvocate]] ("anticipatory" rather than "retrospective" reflection).

## Notes
Flagged explicitly in the accompanying literature review as a "long-horizon multi-agent memory" gap: Reflexion's applicability to genuinely shared, cross-agent memory (rather than one agent revising itself) is inferred by later work, not tested here.
