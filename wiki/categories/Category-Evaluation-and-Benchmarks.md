# Category: Evaluation & Benchmarks

**6 papers** · [[../Home|Back to Home]]

How multi-agent systems (and the agents inside them) get scored — and how you find out which agent, or which step, caused a failure after the fact. The single biggest structural problem in this category, named explicitly in the accompanying literature review: **the benchmarks don't agree with each other.** AgentBench, MultiAgentBench, and BattleAgentBench each define incompatible environments, metrics, and topology vocabularies, so a state-of-the-art result on one carries no established translation to the others.

| Paper | One-line take |
|---|---|
| [[../papers/liu2023agentbench]] | First broad single-agent benchmark across 8 environment types |
| [[../papers/zhu2025multiagentbench]] | Multi-agent-native: milestone KPIs + explicit topology comparison |
| [[../papers/wang2024battleagentbench]] | 7 sub-stages, 3 difficulty tiers, isolates where coordination breaks down |
| [[../papers/zhuge2024agentasjudge]] | Judge is itself agentic; scores intermediate steps, not just final output |
| [[../papers/hartmann2024complextaskssurvey]] | Task-taxonomy survey: what property does each benchmark actually stress? |
| [[../papers/ma2025failureattribution]] | Causal-inference failure attribution; names "Performance Causal Inversion" |

## Cross-cutting thread
The **fragmented-evaluation gap**: no paper here cross-validates its topology or coordination claims against another benchmark's task set. [[../papers/zhu2025multiagentbench]]'s "graph beats star/chain/tree" finding and [[../papers/qian2024macnet]]'s "irregular beats regular" finding (see [[Category-Reasoning-and-Coordination]]) are consistent with each other but were never tested on shared tasks.

## Related categories
[[Category-Reasoning-and-Coordination]] (topologies/mechanisms being evaluated) · [[Category-Safety-and-Security]] (a distinct failure mode — adversarial rather than accidental) · [[Category-Surveys]] (`qi2026collaborationsurvey`'s "Find faults through attribution" stage)
