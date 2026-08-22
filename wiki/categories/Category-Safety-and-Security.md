# Category: Safety & Security

**3 papers** · [[../Home|Back to Home]]

The smallest category relative to how large the risk surface it studies actually is: only 3 of 58 papers in this corpus treat inter-agent communication or agent safety as their primary subject, against roughly a dozen architecture papers that expand that same surface without addressing it. This ratio is itself one of the accompanying literature review's named research gaps.

| Paper | One-line take |
|---|---|
| [[../papers/he2025redteam]] | Attacks the communication channel itself, not any single agent's model/prompt |
| [[../papers/tian2023evilgeniuses]] | First systematic agent-safety study; finds "domino effect" jailbreak propagation |
| [[../papers/lee2024promptinfection]] | Formalizes self-replicating "Prompt Infection"; more capable models are *not* safer once compromised |

## Cross-cutting thread
A clear escalation across the three: [[../papers/he2025redteam]] shows the channel is attackable → [[../papers/tian2023evilgeniuses]] shows one compromised agent triggers a domino effect across others → [[../papers/lee2024promptinfection]] formalizes that domino effect as a self-replicating, virus-like attack with concrete data-theft and stealth scenarios. Read in that order.

## Related categories
[[Category-Foundational-Architectures]] (the frameworks being attacked: CAMEL, MetaGPT, ChatDev) · [[Category-Evaluation-and-Benchmarks]] (`ma2025failureattribution`'s causal diagnosis targets accidental, not adversarial, failure — a useful contrast) · [[Category-Surveys]] (`yan2025beyondselftalk` names security as an open challenge; `zhou2025whyhumanlanguage` questions the natural-language communication medium these attacks exploit)
