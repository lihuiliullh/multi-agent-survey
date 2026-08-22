# Multi-Agent LLM Systems — Research Wiki

A wiki organizing 58 papers on multi-agent LLM systems (collected in `../references.bib`, PDFs in `../papers/`), read and analyzed to accompany the literature review in `../multi_agent_llm_literature_review.tex`. Every paper below has its own page with a summary, method, key findings, and links to related papers. Links use standard relative Markdown paths, so this wiki is readable in any plain Markdown viewer (VS Code preview, GitHub, etc.) — the `[[...]]` styling in link text is just a visual convention, not a special syntax.

**57 of 58 papers have a local PDF** in `../papers/`; the one exception ([[papers/li2024workflow]]) is a Springer journal article behind an access gate rather than an arXiv preprint.

## Browse by Category

| Category | Count | What it covers |
|---|---|---|
| [[categories/Category-Foundational-Architectures]] | 11 | The frameworks defining how an agent team is organized (AutoGen, MetaGPT, ChatDev, CAMEL, AgentVerse, Generative Agents, and successors) |
| [[categories/Category-Reasoning-and-Coordination]] | 12 | Mechanisms for better answers via multiple LLM calls: debate, reflection, persona-switching, ensembling, learned topology |
| [[categories/Category-Evaluation-and-Benchmarks]] | 6 | Benchmarks and diagnostic methods for scoring agents and multi-agent systems, and for localizing why they fail |
| [[categories/Category-Embodied-Tool-Use-and-Planning]] | 3 | Agents grounded in tools, code, or physical/game environments rather than pure text |
| [[categories/Category-Negotiation-and-Game-Theory]] | 4 | Strategic interaction under partial conflict of interest: negotiation, price competition, classic games |
| [[categories/Category-Social-Simulation]] | 3 | Believable or scientifically useful simulation of human/social behavior, from 25 to 10,000+ agents |
| [[categories/Category-Safety-and-Security]] | 3 | Attacks on inter-agent communication and the resulting jailbreak/infection propagation risks |
| [[categories/Category-Domain-Applications]] | 5 | Generic mechanisms transplanted into finance, medicine, and software engineering |
| [[categories/Category-Surveys]] | 11 | Secondary sources — the field's own self-taxonomies, from 6 different organizing angles |

*(Categories overlap in spirit, not in membership — every paper is filed under exactly one primary category, with cross-links to related papers elsewhere.)*

## Suggested Reading Order

If you're new to this corpus, this path builds understanding roughly in the order concepts depend on each other:

1. **Start with architecture**: [[papers/wu2023autogen]] → [[papers/hong2023metagpt]] → [[papers/chen2023agentverse]] (the rigid-pipeline vs. dynamic-composition debate)
2. **Then the shared vocabulary**: [[papers/sumers2023coala]] and [[papers/wang2023autonomousagentssurvey]] (how to talk about any of these systems on common terms)
3. **Then reasoning mechanisms**: [[papers/du2023debate]] → [[papers/liang2023divergent]] → [[papers/shinn2023reflexion]]
4. **Then scale**: [[papers/qian2024macnet]] and [[papers/li2025adaptivegraphpruning]] (what changes past 10 agents)
5. **Then evaluation**: [[papers/liu2023agentbench]] → [[papers/zhu2025multiagentbench]] (single-agent vs. multi-agent-native benchmarking)
6. **Then the sharp edges**: [[papers/tian2023evilgeniuses]] → [[papers/lee2024promptinfection]] (safety) and [[papers/zhou2025whyhumanlanguage]] (a challenge to the field's core communication assumption)
7. **Finish with the synthesis**: [[papers/qi2026collaborationsurvey]] (ties architecture → collaboration → failure attribution → self-evolution into one causal progression)

## Cross-Cutting Findings (synthesized across the corpus)

- **Rigid vs. dynamic architecture is unsettled.** [[papers/hong2023metagpt]]/[[papers/qian2023chatdev]] (fixed SOP pipelines) and [[papers/chen2023agentverse]]/[[papers/wu2023autogen]] (dynamic composition) each have independent empirical support on different task families, with no direct head-to-head comparison in this corpus.
- **Topology at scale is under-tested.** Nearly every architecture paper stops at 2–10 agents; only [[papers/qian2024macnet]] (1000+ agents) and [[papers/li2025adaptivegraphpruning]] (learned, task-adaptive topology) push meaningfully past that range.
- **Evaluation is fragmented.** [[papers/liu2023agentbench]], [[papers/zhu2025multiagentbench]], and [[papers/wang2024battleagentbench]] define incompatible environments and metrics; none is cross-validated against another.
- **Security lags architecture badly.** Only 3 of 58 papers ([[papers/he2025redteam]], [[papers/tian2023evilgeniuses]], [[papers/lee2024promptinfection]]) treat inter-agent communication security as their primary subject, against roughly a dozen papers that expand that same attack surface.
- **Natural language itself may be the wrong communication medium.** [[papers/zhou2025whyhumanlanguage]] argues the field's default choice — agents talking to each other in natural language — has a non-zero, structurally unavoidable information-loss cost, a premise no architecture paper in this corpus questions.
- **Persona-based self-collaboration confounds "more agents" claims.** [[papers/dong2023selfcollab]] and [[papers/wang2023cognitivesynergy]] show a single model switching personas captures much of the gain attributed elsewhere to genuinely separate agent instances — worth checking before attributing a result to "multi-agent" per se.

## Files in This Project
- `../multi_agent_llm_literature_review.tex` — the formal LaTeX literature review (21-source core corpus, prose + literature matrix + gap analysis)
- `../references.bib` — full 58-entry bibliography
- `../papers/` — 57 downloaded PDFs
- `../CLAUDE.md` — project build/architecture notes for this repo
