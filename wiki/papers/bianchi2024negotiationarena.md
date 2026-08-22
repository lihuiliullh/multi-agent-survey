# How Well Can LLMs Negotiate? NegotiationArena Platform and Analysis

**Authors:** Federico Bianchi, Patrick John Chia, Mert Yuksekgonul, Jacopo Tagliabue, Dan Jurafsky, James Zou
**Venue / Year:** ICML 2024
**Links:** [arXiv:2402.05863](https://arxiv.org/abs/2402.05863) · [Local PDF](../../papers/bianchi2024negotiationarena.pdf)
**Category:** [[../categories/Category-Negotiation-and-Game-Theory]]
**Tags:** #negotiation #benchmark #cognitive-bias #strategy

## Summary
A flexible negotiation-evaluation platform covering three canonical scenario types — allocating shared resources (ultimatum games), aggregating resources (trading games), and buying/selling goods (price negotiation) — used to systematically probe LLM negotiation behavior and its biases rather than to score a single fixed task.

## Method / Architecture
- Three scenario families (ultimatum, trading, price negotiation) with configurable parameters, allowing controlled comparison across negotiation types.
- Analysis targets both outcome quality (who gets what) and process biases exhibited during negotiation.

## Key Findings
- Stronger models (e.g. GPT-4) generally negotiate better, but all tested models exhibit cognitive biases such as anchoring and sensitivity to how numbers are framed/scaled.
- A striking manipulation result: an LLM can improve its own payoff by roughly 20% by pretending to be desolate/desperate when negotiating against a standard GPT-4 opponent — a deception-adjacent strategic behavior emerging without explicit training for it.

## Relation to Other Papers
- Companion/parallel platform to [[abdelnabi2023negotiation]]; both address the same broad question (how well and how safely do LLMs negotiate) via different scenario designs.
- Its cognitive-bias findings connect to [[wu2024shallweteamup]]'s broader interest in whether LLM agents' strategic behavior is genuinely adaptive or reflects baked-in priors.

## Notes
The "feigned desperation improves payoff" result is one of the more striking single findings in this corpus — a concrete instance of strategic (if not fully deceptive) behavior emerging from negotiation pressure alone.
