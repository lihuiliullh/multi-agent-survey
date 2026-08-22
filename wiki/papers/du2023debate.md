# Improving Factuality and Reasoning in Language Models through Multiagent Debate

**Authors:** Yilun Du, Shuang Li, Antonio Torralba, Joshua B. Tenenbaum, Igor Mordatch
**Venue / Year:** ICML 2024 (arXiv 2023)
**Links:** [arXiv:2305.14325](https://arxiv.org/abs/2305.14325) · [Local PDF](../../papers/du2023debate.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #debate #factuality

## Summary
The founding paper of the multi-agent-debate literature: several independent instances of a language model each propose an answer, then see each other's answers and reasoning and revise over multiple rounds, converging on a shared final answer. The mechanism is framed as analogous to how deliberation improves human decision-making.

## Method / Architecture
- Each of N model instances independently answers a question.
- All answers + reasoning are shown to every instance, which then produces a revised answer conditioned on the others' arguments.
- Repeated for a fixed number of rounds before taking the final round's (majority or model-chosen) answer.

## Key Findings
- Multi-round debate improves mathematical reasoning, strategic reasoning, and factual accuracy relative to a single instance answering alone.
- Debate reduces (without eliminating) hallucinated/incorrect content compared to single-pass generation.

## Relation to Other Papers
- Founding reference for the whole debate sub-literature, including [[liang2023divergent]] (which fixes a specific debate failure mode) and [[yin2023eot]] (which generalizes debate into one of four communication paradigms).
- Contrasted with single-agent self-critique in [[shinn2023reflexion]] — debate uses multiple independent instances, Reflexion uses one instance revising itself over trials.

## Notes
The simplest and most widely replicated mechanism in this corpus; almost every later reasoning-mechanism paper defines itself relative to what this paper does or doesn't fix.
