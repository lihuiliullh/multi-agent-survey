# Voyager: An Open-Ended Embodied Agent with Large Language Models

**Authors:** Guanzhi Wang, Yuqi Xie, Yunfan Jiang, Ajay Mandlekar, Chaowei Xiao, Yuke Zhu, Linxi Fan, Anima Anandkumar
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2305.16291](https://arxiv.org/abs/2305.16291) · [Local PDF](../../papers/wang2023voyager.pdf)
**Category:** [[../categories/Category-Embodied-Tool-Use-and-Planning]]
**Tags:** #embodied #lifelong-learning #skill-library #single-agent

## Summary
A single-agent (not multi-agent) but foundational embodied-agent paper: the first LLM-powered lifelong-learning agent in Minecraft that continuously explores, acquires skills, and makes novel discoveries without human intervention, interacting with GPT-4 purely via black-box prompting (no fine-tuning).

## Method / Architecture
- **Automatic curriculum**: proposes exploration goals that maximize the agent's own progress.
- **Skill library**: an ever-growing library of executable code skills, retrievable and composable for future tasks — this compounds capability and mitigates catastrophic forgetting since skills are stored as code, not weights.
- **Iterative prompting**: incorporates environment feedback, execution errors, and self-verification to refine generated programs.

## Key Findings
- Obtains 3.3x more unique items, travels 2.3x longer distances, and unlocks key tech-tree milestones up to 15.3x faster than prior state of the art.
- The learned skill library transfers to solve novel tasks from scratch in a new Minecraft world — other techniques struggle to generalize this way.

## Relation to Other Papers
- A single-agent embodied counterpart to the multi-agent embodied cooperation studied in [[zhang2023coela]]; both operate in simulated worlds but Voyager is one agent building lifelong competence, while CoELA is several agents cooperating on a shared task.
- Its code-as-skill-memory idea is a distinct alternative to the natural-language memory streams used in [[park2023generative]].

## Notes
Included in this corpus as essential background for embodied/tool-use agents even though it is explicitly single-agent — relevant to any argument about how skill/memory architectures generalize (or don't) from single- to multi-agent settings.
