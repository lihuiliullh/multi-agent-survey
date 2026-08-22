# Exchange-of-Thought: Enhancing Large Language Model Capabilities through Cross-Model Communication

**Authors:** Zhangyue Yin, Qiushi Sun, Cheng Chang, Qipeng Guo, Junqi Dai, Xuanjing Huang, Xipeng Qiu
**Venue / Year:** EMNLP 2023
**Links:** [arXiv:2312.01823](https://arxiv.org/abs/2312.01823) · [Local PDF](../../papers/yin2023eot.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #communication-paradigms #cross-model

## Summary
Generalizes ad hoc debate into a taxonomy of four distinct communication paradigms an LLM team can use during problem-solving — Memory, Report, Relay, and Debate — arguing that LLM reasoning is otherwise constrained by each model's own intrinsic understanding and benefits from structured external insight exchange.

## Method / Architecture
- **Memory**: agents share a persistent pool of intermediate reasoning that all can draw on.
- **Report**: agents periodically summarize progress to a coordinator rather than exchanging full reasoning traces.
- **Relay**: reasoning is passed sequentially, each agent building directly on the previous agent's partial solution.
- **Debate**: agents argue competing positions (as in [[du2023debate]]).
- A confidence-evaluation mechanism screens exchanged information to counterbalance the risk of propagating an incorrect reasoning chain between paradigms.

## Key Findings
- Across diverse complex-reasoning tasks, structured cross-model communication (any of the four paradigms) outperforms baselines that reason without external insight, confirming that "which communication paradigm" is itself a meaningful design axis, not just "how many agents."

## Relation to Other Papers
- Positions [[du2023debate]]'s debate as one paradigm among several rather than the only option — directly relevant to the paradigm/strategy dimensions in [[yan2025beyondselftalk]]'s communication-centric taxonomy.
- Its confidence-evaluation safeguard addresses the same "incorrect reasoning chain propagation" risk that [[ma2025failureattribution]] later formalizes with causal inference.

## Notes
Useful as a bridging reference between the single-mechanism papers (debate, reflection) and the systems-level communication taxonomies in the survey category.
