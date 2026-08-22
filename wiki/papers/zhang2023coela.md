# Building Cooperative Embodied Agents Modularly with Large Language Models (CoELA)

**Authors:** Hongxin Zhang, Weihua Du, Jiaming Shan, Qinhong Zhou, Yilun Du, Joshua B. Tenenbaum, Tianmin Shu, Chuang Gan
**Venue / Year:** ICLR 2024 (arXiv 2023)
**Links:** [arXiv:2307.02485](https://arxiv.org/abs/2307.02485) · [Local PDF](../../papers/zhang2023coela.pdf)
**Category:** [[../categories/Category-Embodied-Tool-Use-and-Planning]]
**Tags:** #embodied #cooperation #modular-architecture #decentralized

## Summary
Targets a harder version of multi-agent cooperation than most chat-based frameworks: decentralized control, raw sensory observations (not clean text), costly communication, and multi-objective long-horizon tasks. CoELA is a cognitively-inspired modular agent (not just a prompting pattern) built specifically to plan, communicate, and cooperate with other embodied agents under these constraints.

## Method / Architecture
- Five modules: Perception, Memory, Communication, Planning, Execution — each independently designed, contrasting with the "everything is one prompt" style of chat-based frameworks.
- Evaluated in two embodied benchmarks: C-WAH and TDW-MAT, both requiring physically situated multi-agent cooperation, not text-only dialogue.

## Key Findings
- A GPT-4-driven CoELA surpasses strong planning-based (non-LLM) methods on both benchmarks.
- Exhibits emergent effective communication between agents despite communication being costly (not free-form unlimited chat as in most text-based frameworks).

## Relation to Other Papers
- The clearest embodied analogue to the chat-based cooperation frameworks in [[../categories/Category-Foundational-Architectures]] — same cooperation problem, but under sensor/actuator constraints rather than clean text I/O.
- Complementary to the single-agent embodied competence in [[wang2023voyager]]: CoELA studies how *several* embodied agents divide and communicate about a shared task.

## Notes
One of the few papers here with raw (non-text) sensory perception as an explicit design constraint — most other multi-agent systems in this corpus assume clean text observations.
