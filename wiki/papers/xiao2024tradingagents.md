# TradingAgents: Multi-Agents LLM Financial Trading Framework

**Authors:** Yijia Xiao, Edward Sun, Di Luo, Wei Wang
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2412.20138](https://arxiv.org/abs/2412.20138) · [Local PDF](../../papers/xiao2024tradingagents.pdf)
**Category:** [[../categories/Category-Domain-Applications]]
**Tags:** #finance #trading #role-specialization #debate

## Summary
Models a stock-trading firm's internal structure directly as a multi-agent system: specialized LLM-powered roles — fundamental analysts, sentiment analysts, technical analysts, and traders with varied risk profiles — plus explicit Bull and Bear researcher agents who debate market conditions, and a risk-management team that monitors exposure before a trade is finalized.

## Method / Architecture
- Role specialization mirrors a real trading firm's org chart, not a generic "agent society."
- Bull/Bear researcher debate is a direct application of the debate mechanism (see [[du2023debate]]) to a domain-specific adversarial framing (bullish vs. bearish market read) rather than abstract QA.
- A dedicated risk-management agent layer sits downstream of the analyst/trader roles, checking proposed trades against risk constraints.

## Key Findings
- Debate and collective decision-making among specialized analyst/trader roles improves stock-trading performance relative to a single undifferentiated agent making the call alone.

## Relation to Other Papers
- Direct successor to [[li2023tradinggpt]], adding explicit debate and a risk-management layer on top of the earlier layered-memory design.
- Applies the debate mechanism from [[du2023debate]] and [[liang2023divergent]] to a concrete financial-domain adversarial framing (Bull vs. Bear).

## Notes
A good illustration of how the generic mechanisms catalogued in [[../categories/Category-Reasoning-and-Coordination]] (debate, role specialization) get reused, largely unmodified, once transplanted into a specific commercial domain.
