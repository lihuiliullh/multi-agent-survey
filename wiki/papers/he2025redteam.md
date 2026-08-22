# Red-Teaming LLM Multi-Agent Systems via Communication Attacks

**Authors:** Pengfei He, Yupin Lin, Shen Dong, Han Xu, Yue Xing, Hui Liu
**Venue / Year:** arXiv preprint, 2025
**Links:** [arXiv:2502.14847](https://arxiv.org/abs/2502.14847) · [Local PDF](../../papers/he2025redteam.pdf)
**Category:** [[../categories/Category-Safety-and-Security]]
**Tags:** #safety #red-teaming #communication-channel #core-corpus

## Summary
Part of the original 21-source core corpus (see `../../multi_agent_llm_literature_review.tex`). Systematically probes LLM multi-agent systems through attacks targeting the *inter-agent communication channel itself*, rather than attacks on any individual agent's model weights or prompts — on the premise that message-passing between agents is a qualitatively new attack surface that doesn't exist in single-agent deployments.

## Key Findings
- The communication layer between agents is a distinct, exploitable attack surface separate from any individual agent's model or prompt-level vulnerabilities.
- Tested against a limited set of architectures rather than the full range of frameworks catalogued in [[../categories/Category-Foundational-Architectures]].

## Relation to Other Papers
- The corpus's other dedicated multi-agent communication-security paper alongside [[lee2024promptinfection]]; together they are the only two papers in this 57-paper corpus treating inter-agent communication as the primary attack surface, versus roughly a dozen architecture papers that expand that surface without addressing it.
- Precedes and is extended by the domino-effect/self-replication findings in [[tian2023evilgeniuses]] and [[lee2024promptinfection]].
- Named explicitly as a security gap in [[yan2025beyondselftalk]]'s "Challenges & Opportunities" section.

## Notes
See the full annotated-bibliography entry for this paper in the accompanying LaTeX literature review (Appendix A) for its original screening/quality assessment.
