# AgentVerse: Facilitating Multi-Agent Collaboration and Exploring Emergent Behaviors

**Authors:** Weize Chen, Yusheng Su, Jingwei Zuo, Cheng Yang, Chenfei Yuan, Chi-Min Chan, Heyang Yu, Yaxi Lu, Yi-Hsin Hung, Chen Qian, Yujia Qin, Xin Cong, Ruobing Xie, Zhiyuan Liu, Maosong Sun, Jie Zhou
**Venue / Year:** ICLR 2024 (arXiv 2023)
**Links:** [arXiv:2308.10848](https://arxiv.org/abs/2308.10848) · [Local PDF](../../papers/chen2023agentverse.pdf)
**Category:** [[../categories/Category-Foundational-Architectures]]
**Tags:** #architecture #framework #dynamic-composition #emergent-behavior

## Summary
AgentVerse takes the opposite design stance from MetaGPT/ChatDev: instead of a fixed role pipeline, group composition is adjusted dynamically during task-solving, inspired by human group-dynamics research (recruiting the right members, then dismissing/replacing underperforming ones). The paper is as much about observing emergent group behavior as about raw task performance.

## Method / Architecture
- A recruitment stage selects an initial agent group for the task; membership can be revised mid-task based on progress.
- Group interaction proceeds through discussion → decision → execution → evaluation, with feedback looping back into recruitment.
- Evaluated across five task families: text understanding, reasoning, coding, tool use, embodied AI.

## Key Findings
- Multi-agent groups outperform an equivalent single agent across all five evaluated task families.
- Documents both positive emergent behaviors (agents volunteering to double-check each other's work) and negative ones (conformity, destructive competition) — the latter becomes the direct motivation for later safety work.

## Relation to Other Papers
- The clearest dynamic-composition counterpoint to the rigid pipelines in [[hong2023metagpt]] and [[qian2023chatdev]]; this contrast is the central architectural debate running through the whole corpus.
- Its documented negative emergent behaviors (conformity, destructive competition) directly foreshadow the vulnerabilities studied in [[tian2023evilgeniuses]] and [[he2025redteam]].
- Cited as the canonical "team architecture" example in [[yan2025beyondselftalk]]'s taxonomy and in [[wang2023autonomousagentssurvey]].

## Notes
The emergent-behavior analysis is descriptive rather than causal — a genuine limitation the paper itself does not claim to resolve, and one of the five research gaps in the accompanying literature review (`../multi_agent_llm_literature_review.tex`).
