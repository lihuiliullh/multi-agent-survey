# TradingGPT: Multi-Agent System with Layered Memory and Distinct Characters for Enhanced Financial Trading Performance

**Authors:** Yang Li, Yangyang Yu, Haohang Li, Zhi Chen, Khaldoun Khashanah
**Venue / Year:** arXiv preprint, 2023
**Links:** [arXiv:2309.03736](https://arxiv.org/abs/2309.03736) · [Local PDF](../../papers/li2023tradinggpt.pdf)
**Category:** [[../categories/Category-Domain-Applications]]
**Tags:** #finance #trading #layered-memory #persona

## Summary
Applies a layered-memory, distinct-persona multi-agent design to stock and fund trading, on the premise that extracting the right level of insight from hierarchical financial data (tick-level, daily, macro) benefits from agents with different memory horizons and different "trading characters" rather than one agent processing everything uniformly.

## Method / Architecture
- Layered memory structure lets different agents specialize in different time horizons of financial data.
- Distinct agent "characters" (e.g. differing risk appetite or analytical style) contribute diverse perspectives before a trading decision is finalized.

## Key Findings
- The layered-memory, multi-character design is well-suited to hierarchical financial data, where relevant signal exists at multiple time scales simultaneously.

## Relation to Other Papers
- Predecessor to the more elaborate role-specialized [[xiao2024tradingagents]] (fundamental/sentiment/technical analysts plus bull/bear researchers and a risk team).
- Sits alongside [[ding2024financetradingsurvey]], which surveys this entire domain-application sub-literature.

## Notes
One of the earliest (2023) domain-specific applications of multi-agent LLM design in this corpus, predating the more elaborate role taxonomies of later finance-agent papers.
