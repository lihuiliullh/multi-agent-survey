# Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate

**Authors:** Tian Liang, Zhiwei He, Wenxiang Jiao, Xing Wang, Yan Wang, Rui Wang, Yujiu Yang, Zhaopeng Tu, Shuming Shi
**Venue / Year:** EMNLP 2024 (arXiv 2023)
**Links:** [arXiv:2305.19118](https://arxiv.org/abs/2305.19118) · [Local PDF](../../papers/liang2023divergent.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #debate #failure-mode #adversarial

## Summary
Names and fixes a specific failure mode of symmetric consensus-seeking debate: "degeneration-of-thought," where all debating agents prematurely converge on the same (possibly wrong) answer because they're implicitly incentivized to agree. The fix restructures debate as an explicit adversarial "tit for tat" exchange refereed by a separate judge agent, rather than agents converging toward consensus on their own.

## Method / Architecture
- Multi-Agent Debate (MAD) framework: two or more debaters argue opposing positions across rounds; a judge agent manages the debate and renders the final decision rather than the debaters self-converging.
- Adversarial framing is explicit — debaters are prompted to argue their assigned side rather than to seek agreement.

## Key Findings
- Adversarial "tit for tat" framing preserves more solution diversity across debate rounds than symmetric consensus debate, directly counteracting degeneration-of-thought.
- Confirms that naive multi-agent debate (as in [[du2023debate]]) can silently fail via premature convergence — a failure mode invisible unless you look at intermediate rounds, not just the final answer.

## Relation to Other Papers
- Direct failure-mode analysis of [[du2023debate]]'s debate mechanism.
- Conceptually related to the "checks and balances" role of a judge in [[zhuge2024agentasjudge]], though that paper applies judge-agents to evaluation rather than to steering debate itself.

## Notes
One of the few papers in this corpus that is explicitly a critique-and-fix of an earlier mechanism rather than a new architecture — useful as the canonical citation whenever an argument needs "debate can fail silently."
