# Cooperation, Competition, and Maliciousness: LLM-Stakeholders Interactive Negotiation (LLM-Deliberation)

**Authors:** Sahar Abdelnabi, Amr Gomaa, Sarath Sivaprasad, Lea Schönherr, Mario Fritz
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2309.17234](https://arxiv.org/abs/2309.17234) · [Local PDF](../../papers/abdelnabi2023negotiation.pdf)
**Category:** [[../categories/Category-Negotiation-and-Game-Theory]]
**Tags:** #negotiation #game-theory #benchmark #multi-issue

## Summary
Builds a testbed of diverse, text-based, multi-agent, multi-issue negotiation games with tunable difficulty, framing negotiation and compromise as key everyday-communication skills worth evaluating directly rather than as a side effect of task completion. Games are "scorable" — outcomes have a well-defined, checkable value — so agent performance can be measured beyond subjective judgment.

## Method / Architecture
- Text-based negotiation games with multiple stakeholders, multiple issues on the table simultaneously (not single-issue price haggling), and difficulty that can be tuned by scenario design.
- Scorable design lets the framework assess both individual and joint welfare outcomes, and detect cooperative, competitive, or outright malicious agent behavior.

## Key Findings
- LLM agents display a spectrum of negotiation postures — genuinely cooperative, competitive, and malicious — depending on scenario framing, not a single fixed "helpful assistant" disposition.

## Relation to Other Papers
- A direct predecessor/companion to [[bianchi2024negotiationarena]], which built a similar but distinct negotiation-evaluation platform independently.
- Complements the game-theoretic social-agent taxonomy surveyed in [[feng2024gametheoreticsurvey]], which categorizes negotiation as a "communication-focusing" game type.

## Notes
Notable for explicitly measuring *malicious* negotiation behavior as a first-class outcome category, not just cooperation vs. competition — relevant to the safety thread elsewhere in this corpus.
