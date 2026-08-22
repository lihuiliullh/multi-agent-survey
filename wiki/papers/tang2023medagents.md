# MedAgents: Large Language Models as Collaborators for Zero-shot Medical Reasoning

**Authors:** Xiangru Tang, Anni Zou, Zhuosheng Zhang, Ziming Li, Yilun Zhao, Xingyao Zhang, Arman Cohan, Mark Gerstein
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2311.10537](https://arxiv.org/abs/2311.10537) · [Local PDF](../../papers/tang2023medagents.pdf)
**Category:** [[../categories/Category-Domain-Applications]]
**Tags:** #medicine #zero-shot #role-play #multi-round-discussion

## Summary
Targets a specific weakness of general LLMs in medicine and healthcare — domain-specific terminology and reasoning over specialized knowledge — with a multi-disciplinary collaboration framework: LLM agents take on specialized medical roles (e.g. cardiology, radiology) in a role-playing setting and participate in multi-round discussion to simulate real-world clinical multi-disciplinary team reasoning, in a zero-shot setting (no medical fine-tuning).

## Method / Architecture
- Agents are assigned specialized medical-discipline personas and engage in structured multi-round discussion, mirroring how real clinical teams consult across specialties.
- Explicitly zero-shot: capability improvement comes from the collaborative discussion structure, not from additional medical training data.

## Key Findings
- Multi-disciplinary collaborative discussion measurably improves zero-shot medical reasoning performance over a single undifferentiated LLM attempting the same diagnostic reasoning alone.
- Established an influential template later work builds on, including reinforcement-learning-based coordination between specialist and generalist agent roles (mentioned in subsequent literature as MMedAgent).

## Relation to Other Papers
- The domain-application analogue, in medicine, to the role-specialized debate mechanisms of [[../categories/Category-Reasoning-and-Coordination]] and to [[xiao2024tradingagents]]'s specialized-role trading firm.

## Notes
One of the earliest (2023) demonstrations that role-specialized multi-agent discussion transfers cleanly to a high-stakes, terminology-dense domain like medicine without domain-specific fine-tuning.
