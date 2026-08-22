# A Survey on the Memory Mechanism of Large Language Model based Agents

**Authors:** Zeyu Zhang, Xiaohe Bo, Chen Ma, Rui Li, Xu Chen, Quanyu Dai, Jieming Zhu, Zhenhua Dong, Ji-Rong Wen
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2404.13501](https://arxiv.org/abs/2404.13501) · [Local PDF](../../papers/zhang2024memorysurvey.pdf)
**Category:** [[../categories/Category-Surveys]]
**Tags:** #survey #memory #self-evolution

## Summary
Notes that LLM-based agents are distinguished from plain LLMs by a self-evolving capability, and that memory is the key component supporting the long-term, complex agent-environment interactions this requires — yet promising memory mechanisms have been proposed scattered across many independent papers with no systematic comparison. This survey consolidates and compares them from a holistic perspective.

## Method / Architecture
- Surveys memory mechanisms along their structural role in the agent loop rather than by application domain.
- Positioned as a bridging reference between architectural memory designs (e.g. [[park2023generative]]'s memory stream, [[shinn2023reflexion]]'s episodic buffer, [[wang2023voyager]]'s code-as-skill memory) and general agent taxonomies like [[sumers2023coala]].

## Key Findings
- Memory mechanisms proposed independently across the field (reflection-based, episodic, skill-library, layered) share underlying structural similarities once compared side by side, despite being motivated by different applications.

## Relation to Other Papers
- The consolidating survey for the memory-architecture ideas scattered across [[park2023generative]], [[shinn2023reflexion]], [[wang2023voyager]], and [[li2023tradinggpt]]'s layered memory.
- Complements [[sumers2023coala]]'s more general memory/action/decision framework with a memory-specific deep dive.

## Notes
Directly relevant to the "weak multi-agent long-horizon memory evidence" gap named in the accompanying literature review — this survey covers mostly single-agent memory mechanisms, leaving genuinely shared/cross-agent memory comparatively under-surveyed.
