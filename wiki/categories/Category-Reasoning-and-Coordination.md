# Category: Reasoning & Coordination Mechanisms

**12 papers** · [[../Home|Back to Home]]

Mechanisms for turning multiple LLM calls into a *better* answer than any one call alone: debate, reflection, persona-switching, synthesis, and — increasingly — learned communication topology. Two sub-threads stand out: (1) debate/reflection papers that improve reasoning quality per-task, and (2) a smaller, more recent thread asking what happens to these mechanisms when agent count grows past the 2–10 range almost everything else in this corpus stops at.

| Paper | One-line take |
|---|---|
| [[../papers/du2023debate]] | Founding multi-agent-debate paper: propose, see others, revise, converge |
| [[../papers/liang2023divergent]] | Fixes "degeneration-of-thought" via adversarial tit-for-tat debate + judge |
| [[../papers/shinn2023reflexion]] | Single-agent verbal self-critique stored in an episodic buffer |
| [[../papers/yin2023eot]] | Taxonomy of 4 communication paradigms: Memory, Report, Relay, Debate |
| [[../papers/yao2023tot]] | Single-agent tree-structured search over intermediate "thoughts" |
| [[../papers/besta2023got]] | Generalizes ToT's tree to an arbitrary thought-graph (merge, feedback loops) |
| [[../papers/dong2023selfcollab]] | One model, multiple software-team personas, single self-dialogue |
| [[../papers/wang2023cognitivesynergy]] | Generalizes persona self-collaboration beyond code generation |
| [[../papers/wang2024moa]] | Layered proposer/aggregator ensemble; SOTA on AlpacaEval 2.0 with open models |
| [[../papers/qian2024macnet]] | Scales to 1000+ agents; finds a logistic "collaborative scaling law" |
| [[../papers/li2025adaptivegraphpruning]] | Learns both agent count and topology jointly, per task, very token-cheap |
| [[../papers/wang2024devilsadvocate]] | Moves reflection *before* action (anticipatory) instead of only after failure |

## Cross-cutting thread
[[../papers/qian2024macnet]], [[../papers/liu2023dylan]] (see [[Category-Foundational-Architectures]]), and [[../papers/li2025adaptivegraphpruning]] converge on the same insight from different angles: **fixed team size/topology is a real bottleneck**, and adaptively right-sizing the team improves both accuracy and cost. This is one of the clearest emergent findings across the whole corpus.

## Related categories
[[Category-Foundational-Architectures]] · [[Category-Evaluation-and-Benchmarks]] (how these mechanisms get scored) · [[Category-Domain-Applications]] (debate/role-mechanisms transplanted into finance/medicine)
