# AgentBench: Evaluating LLMs as Agents

**Authors:** Xiao Liu, Hao Yu, Hanchen Zhang, Yifan Xu, Xuanyu Lei, Hanyu Lai, Yu Gu, Hangliang Ding, Kaiwen Men, Kejuan Yang, Shudan Zhang, Xiang Deng, Aohan Zeng, Zhengxiao Du, Chenhui Zhang, Sheng Shen, Tianjun Zhang, Yu Su, Huan Sun, Minlie Huang, Yuxiao Dong, Jie Tang
**Venue / Year:** ICLR 2024 (arXiv 2023)
**Links:** [arXiv:2308.03688](https://arxiv.org/abs/2308.03688) · [Local PDF](../../papers/liu2023agentbench.pdf)
**Category:** [[../categories/Category-Evaluation-and-Benchmarks]]
**Tags:** #benchmark #single-agent #environments

## Summary
The first broad benchmark evaluating LLMs specifically *as agents* (not just as chat models) across eight genuinely diverse interactive environments: operating system control, database querying, a code-grounded knowledge-graph task, digital card games, lateral-thinking puzzles, household simulation (ALFWorld-style), web shopping, and web browsing (Mind2Web). Each environment is scored with its own task-specific success metric.

## Method / Architecture
- Eight independent environments spanning OS, DB, KG, game, puzzle, embodied, and web-grounded task types.
- Evaluates single agents interacting with each environment over multiple rounds of reason-and-act, not multi-agent coordination.

## Key Findings
- Leading commercial LLMs show a strong ability to act as agents in complex environments, but there is a significant performance gap versus open-source models no larger than 70B parameters.
- Poor long-term reasoning, decision-making, and instruction-following are identified as the main obstacles to usable LLM agents — not raw knowledge or single-turn capability.
- Code training shows mixed effects across different agent tasks, contrary to prior assumptions that code-heavy pretraining uniformly helps agentic behavior.

## Relation to Other Papers
- The single-agent baseline that [[zhu2025multiagentbench]] and [[wang2024battleagentbench]] explicitly position themselves against, arguing single-agent benchmarks miss coordination/competition dynamics entirely.
- Its task landscape overlaps with the broader survey in [[hartmann2024complextaskssurvey]], which catalogs many of the same environment families (web, embodied, tool/API) across a wider range of papers.

## Notes
Despite the "agent" framing, this is a single-agent evaluation suite — a common point of confusion worth flagging when citing it in a multi-agent-specific argument.
