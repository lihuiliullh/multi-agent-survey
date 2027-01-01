# 🤖 A Comprehensive Survey of LLM-based Multi-Agent Systems

A curated, actively-maintained reading list of **58 papers** on large language model (LLM) based multi-agent systems — frameworks, coordination mechanisms, evaluation benchmarks, and applications — organized by theme with one-line takes and links to fuller notes.

Every entry here was read in full and cross-checked against its arXiv abstract page or publisher record before being added; nothing in this list is a scraped or fabricated citation. Companion per-paper notes live in [`wiki/`](wiki/Home.md), and the full BibTeX is in [`references.bib`](references.bib).

## 📌 Table of Contents

- [🏗️ Foundational Architectures](#foundational-architectures)
- [🧠 Reasoning & Coordination Mechanisms](#reasoning-coordination-mechanisms)
- [📊 Evaluation & Benchmarks](#evaluation-benchmarks)
- [🦾 Embodied, Tool-Use & Planning Agents](#embodied-tool-use-planning-agents)
- [♟️ Negotiation & Game-Theoretic Interaction](#negotiation-game-theoretic-interaction)
- [🏙️ Social Simulation at Scale](#social-simulation-at-scale)
- [🛡️ Safety & Security](#safety-security)
- [💼 Domain Applications](#domain-applications)
- [📚 Surveys (General & Meta)](#surveys-general-meta)

## 🔍 Cross-Cutting Findings

Synthesized by reading all 58 papers together (full detail in [`wiki/Home.md`](wiki/Home.md#cross-cutting-findings-synthesized-across-the-corpus)):

- **Rigid vs. dynamic architecture is unsettled.** [MetaGPT](wiki/papers/hong2023metagpt.md)/[ChatDev](wiki/papers/qian2023chatdev.md) (fixed SOP pipelines) and [AgentVerse](wiki/papers/chen2023agentverse.md)/[AutoGen](wiki/papers/wu2023autogen.md) (dynamic composition) each have independent empirical support on different task families, with no direct head-to-head comparison in this corpus.
- **Topology at scale is under-tested.** Nearly every architecture paper stops at 2–10 agents; only [MacNet](wiki/papers/qian2024macnet.md) (1000+ agents) and [Adaptive Graph Pruning](wiki/papers/li2025adaptivegraphpruning.md) (learned, task-adaptive topology) push meaningfully past that range.
- **Evaluation is fragmented.** [AgentBench](wiki/papers/liu2023agentbench.md), [MultiAgentBench](wiki/papers/zhu2025multiagentbench.md), and [BattleAgentBench](wiki/papers/wang2024battleagentbench.md) define incompatible environments and metrics; none is cross-validated against another.
- **Security lags architecture badly.** Only 3 of 58 papers ([Red-Teaming Multi-Agent Systems](wiki/papers/he2025redteam.md), [Evil Geniuses](wiki/papers/tian2023evilgeniuses.md), [Prompt Infection](wiki/papers/lee2024promptinfection.md)) treat inter-agent communication security as their primary subject, against roughly a dozen papers that expand that same attack surface.
- **Natural language itself may be the wrong communication medium.** [Why do AI Agents Communicate in Human Language?](wiki/papers/zhou2025whyhumanlanguage.md) argues the field's default choice has a non-zero, structurally unavoidable information-loss cost, a premise no architecture paper in this corpus questions.
- **Persona-based self-collaboration confounds "more agents" claims.** [Self-collaboration Code Generation](wiki/papers/dong2023selfcollab.md) and [Cognitive Synergy](wiki/papers/wang2023cognitivesynergy.md) show a single model switching personas captures much of the gain attributed elsewhere to genuinely separate agent instances.

## 📖 Papers by Category

### 🏗️ Foundational Architectures

The frameworks that define *how* a group of LLM instances is organized into a working system: who plays which role, whether that role is fixed or dynamically assigned, and what artifact (chat message, structured document, memory stream) coordinates the group. The central tension running through this category is **rigid role pipelines vs. dynamic composition** — MetaGPT and ChatDev commit hard to the former; AutoGen and AgentVerse commit to the latter; nobody in this corpus directly settles which wins and when.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2023 | **AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation** | Wu et al. | General conversable-agent abstraction; prescribes no single collaboration protocol | [paper](https://arxiv.org/abs/2308.08155) · [notes](wiki/papers/wu2023autogen.md) |
| 2024 | **MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework** | Hong et al. | Encodes human SOPs into a fixed software-engineering role pipeline | [paper](https://arxiv.org/abs/2308.00352) · [notes](wiki/papers/hong2023metagpt.md) |
| 2024 | **ChatDev: Communicative Agents for Software Development** | Qian et al. | "Chat chain" of atomic role dialogues + dehallucination for software dev | [paper](https://aclanthology.org/2024.acl-long.810/) · [notes](wiki/papers/qian2023chatdev.md) |
| 2023 | **CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society** | Li et al. | Two-agent role-play with "inception prompting," minimal human supervision | [paper](https://arxiv.org/abs/2303.17760) · [notes](wiki/papers/li2023camel.md) |
| 2024 | **AgentVerse: Facilitating Multi-Agent Collaboration and Exploring Emergent Behaviors** | Chen et al. | Dynamic group composition; documents emergent group behavior, good and bad | [paper](https://arxiv.org/abs/2308.10848) · [notes](wiki/papers/chen2023agentverse.md) |
| 2023 | **Generative Agents: Interactive Simulacra of Human Behavior** | Park et al. | Memory-stream + reflection architecture for believable social simulacra | [paper](https://arxiv.org/abs/2304.03442) · [notes](wiki/papers/park2023generative.md) |
| 2023 | **Cognitive Architectures for Language Agents** | Sumers et al. | Unifying theory: memory / action-space / decision-procedure vocabulary | [paper](https://arxiv.org/abs/2309.02427) · [notes](wiki/papers/sumers2023coala.md) |
| 2023 | **Agents Meet OKR: An Object and Key Results Driven Agent System with Hierarchical Self-Collaboration and Self-Evaluation** | Zheng et al. | Corporate OKR ontology as a domain-agnostic hierarchical coordination scheme | [paper](https://arxiv.org/abs/2311.16542) · [notes](wiki/papers/zheng2023okragent.md) |
| 2023 | **MetaAgents: Simulating Interactions of Human Behaviors for LLM-based Task-oriented Coordination via Collaborative Generative Agents** | Li et al. | Task-oriented coordination case study (job fair); reports where it breaks down | [paper](https://arxiv.org/abs/2310.06500) · [notes](wiki/papers/li2023metaagents.md) |
| 2024 | **Internet of Agents: Weaving a Web of Heterogeneous Agents for Collaborative Intelligence** | Chen et al. | Internet-style protocol for distributed, heterogeneous, third-party agents | [paper](https://arxiv.org/abs/2407.07061) · [notes](wiki/papers/chen2024internetofagents.md) |
| 2023 | **Dynamic LLM-Agent Network: An LLM-agent Collaboration Framework with Agent Team Optimization** | Liu et al. | Dynamic team formation + inference-time deactivation of weak agents | [paper](https://arxiv.org/abs/2310.02170) · [notes](wiki/papers/liu2023dylan.md) |

### 🧠 Reasoning & Coordination Mechanisms

Mechanisms for turning multiple LLM calls into a *better* answer than any one call alone: debate, reflection, persona-switching, synthesis, and — increasingly — learned communication topology. Two sub-threads stand out: (1) debate/reflection papers that improve reasoning quality per-task, and (2) a smaller, more recent thread asking what happens to these mechanisms when agent count grows past the 2–10 range almost everything else in this corpus stops at.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2024 | **Improving Factuality and Reasoning in Language Models through Multiagent Debate** | Du et al. | Founding multi-agent-debate paper: propose, see others, revise, converge | [paper](https://arxiv.org/abs/2305.14325) · [notes](wiki/papers/du2023debate.md) |
| 2024 | **Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate** | Liang et al. | Fixes "degeneration-of-thought" via adversarial tit-for-tat debate + judge | [paper](https://arxiv.org/abs/2305.19118) · [notes](wiki/papers/liang2023divergent.md) |
| 2023 | **Reflexion: Language Agents with Verbal Reinforcement Learning** | Shinn et al. | Single-agent verbal self-critique stored in an episodic buffer | [paper](https://arxiv.org/abs/2303.11366) · [notes](wiki/papers/shinn2023reflexion.md) |
| 2023 | **Exchange-of-Thought: Enhancing Large Language Model Capabilities through Cross-Model Communication** | Yin et al. | Taxonomy of 4 communication paradigms: Memory, Report, Relay, Debate | [paper](https://aclanthology.org/2023.emnlp-main.936/) · [notes](wiki/papers/yin2023eot.md) |
| 2023 | **Tree of Thoughts: Deliberate Problem Solving with Large Language Models** | Yao et al. | Single-agent tree-structured search over intermediate "thoughts" | [paper](https://arxiv.org/abs/2305.10601) · [notes](wiki/papers/yao2023tot.md) |
| 2024 | **Graph of Thoughts: Solving Elaborate Problems with Large Language Models** | Besta et al. | Generalizes ToT's tree to an arbitrary thought-graph (merge, feedback loops) | [paper](https://arxiv.org/abs/2308.09687) · [notes](wiki/papers/besta2023got.md) |
| 2023 | **Self-collaboration Code Generation via ChatGPT** | Dong et al. | One model, multiple software-team personas, single self-dialogue | [paper](https://arxiv.org/abs/2304.07590) · [notes](wiki/papers/dong2023selfcollab.md) |
| 2024 | **Unleashing the Emergent Cognitive Synergy in Large Language Models: A Task-Solving Agent through Multi-Persona Self-Collaboration** | Wang et al. | Generalizes persona self-collaboration beyond code generation | [paper](https://arxiv.org/abs/2307.05300) · [notes](wiki/papers/wang2023cognitivesynergy.md) |
| 2024 | **Mixture-of-Agents Enhances Large Language Model Capabilities** | Wang et al. | Layered proposer/aggregator ensemble; SOTA on AlpacaEval 2.0 with open models | [paper](https://arxiv.org/abs/2406.04692) · [notes](wiki/papers/wang2024moa.md) |
| 2025 | **Scaling Large Language Model-based Multi-Agent Collaboration** | Qian et al. | Scales to 1000+ agents; finds a logistic "collaborative scaling law" | [paper](https://arxiv.org/abs/2406.07155) · [notes](wiki/papers/qian2024macnet.md) |
| 2025 | **Adaptive Graph Pruning for Multi-Agent Communication** | Li et al. | Learns both agent count and topology jointly, per task, very token-cheap | [paper](https://arxiv.org/abs/2506.02951) · [notes](wiki/papers/li2025adaptivegraphpruning.md) |
| 2024 | **Devil's Advocate: Anticipatory Reflection for LLM Agents** | Wang et al. | Moves reflection *before* action (anticipatory) instead of only after failure | [paper](https://arxiv.org/abs/2405.16334) · [notes](wiki/papers/wang2024devilsadvocate.md) |

### 📊 Evaluation & Benchmarks

How multi-agent systems (and the agents inside them) get scored — and how you find out which agent, or which step, caused a failure after the fact. The single biggest structural problem in this category, named explicitly in the accompanying literature review: **the benchmarks don't agree with each other.** AgentBench, MultiAgentBench, and BattleAgentBench each define incompatible environments, metrics, and topology vocabularies, so a state-of-the-art result on one carries no established translation to the others.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2024 | **AgentBench: Evaluating LLMs as Agents** | Liu et al. | First broad single-agent benchmark across 8 environment types | [paper](https://arxiv.org/abs/2308.03688) · [notes](wiki/papers/liu2023agentbench.md) |
| 2025 | **MultiAgentBench: Evaluating the Collaboration and Competition of LLM Agents** | Zhu et al. | Multi-agent-native: milestone KPIs + explicit topology comparison | [paper](https://arxiv.org/abs/2503.01935) · [notes](wiki/papers/zhu2025multiagentbench.md) |
| 2024 | **BattleAgentBench: A Benchmark for Evaluating Cooperation and Competition Capabilities of Language Models in Multi-Agent Systems** | Wang et al. | 7 sub-stages, 3 difficulty tiers, isolates where coordination breaks down | [paper](https://arxiv.org/abs/2408.15971) · [notes](wiki/papers/wang2024battleagentbench.md) |
| 2024 | **Agent-as-a-Judge: Evaluate Agents with Agents** | Zhuge et al. | Judge is itself agentic; scores intermediate steps, not just final output | [paper](https://arxiv.org/abs/2410.10934) · [notes](wiki/papers/zhuge2024agentasjudge.md) |
| 2024 | **A Survey on Complex Tasks for Goal-Directed Interactive Agents** | Hartmann et al. | Task-taxonomy survey: what property does each benchmark actually stress? | [paper](https://arxiv.org/abs/2409.18538) · [notes](wiki/papers/hartmann2024complextaskssurvey.md) |
| 2025 | **Automatic Failure Attribution and Critical Step Prediction Method for Multi-Agent Systems Based on Causal Inference** | Ma et al. | Causal-inference failure attribution; names "Performance Causal Inversion" | [paper](https://arxiv.org/abs/2509.08682) · [notes](wiki/papers/ma2025failureattribution.md) |

### 🦾 Embodied, Tool-Use & Planning Agents

Agents that act on something other than clean text: a specialist-model hub, a game world, or a physically-situated multi-agent household task. The smallest category in this wiki, and a useful reminder that most of this corpus assumes text-only I/O — grounding in tools, code, or sensors/actuators is comparatively under-represented.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2023 | **HuggingGPT: Solving AI Tasks with ChatGPT and its Friends in Hugging Face** | Shen et al. | One LLM controller dispatches many non-agentic specialist models (Hugging Face hub) | [paper](https://arxiv.org/abs/2303.17580) · [notes](wiki/papers/shen2023hugginggpt.md) |
| 2023 | **Voyager: An Open-Ended Embodied Agent with Large Language Models** | Wang et al. | Single-agent lifelong learning in Minecraft; code-as-skill-library memory | [paper](https://arxiv.org/abs/2305.16291) · [notes](wiki/papers/wang2023voyager.md) |
| 2024 | **Building Cooperative Embodied Agents Modularly with Large Language Models** | Zhang et al. | Multi-agent embodied cooperation under costly communication, raw sensor input | [paper](https://arxiv.org/abs/2307.02485) · [notes](wiki/papers/zhang2023coela.md) |

### ♟️ Negotiation & Game-Theoretic Interaction

Strategic multi-agent interaction under partial conflict of interest — negotiation, price competition, classic game-theoretic scenarios (prisoner's dilemma, poker, auctions) and social-deduction games (Werewolf, Avalon). Distinguished from [🧠 Reasoning & Coordination Mechanisms](#reasoning-coordination-mechanisms)'s debate mechanisms by goal structure: debate agents share a goal (find the right answer); these agents often don't.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2023 | **Cooperation, Competition, and Maliciousness: LLM-Stakeholders Interactive Negotiation** | Abdelnabi et al. | Scorable multi-issue negotiation testbed; measures cooperative/competitive/malicious postures | [paper](https://arxiv.org/abs/2309.17234) · [notes](wiki/papers/abdelnabi2023negotiation.md) |
| 2024 | **How Well Can LLMs Negotiate? NegotiationArena Platform and Analysis** | Bianchi et al. | 3 negotiation scenario types; finds cognitive biases + a "feigned desperation" exploit | [paper](https://arxiv.org/abs/2402.05863) · [notes](wiki/papers/bianchi2024negotiationarena.md) |
| 2024 | **Shall We Team Up: Exploring Spontaneous Cooperation of Competing LLM Agents** | Wu et al. | Bias-eliminated prompts; spontaneous cooperation emerges in 3 competitive scenarios | [paper](https://arxiv.org/abs/2402.12327) · [notes](wiki/papers/wu2024shallweteamup.md) |
| 2024 | **A Survey on Large Language Model-Based Social Agents in Game-Theoretic Scenarios** | Feng et al. | Taxonomy: choice-focusing vs. communication-focusing games, agent preference/belief/reasoning modules | [paper](https://arxiv.org/abs/2412.03920) · [notes](wiki/papers/feng2024gametheoreticsurvey.md) |

### 🏙️ Social Simulation at Scale

Agents whose purpose is believable or scientifically useful simulation of human/social behavior, rather than task completion. This category shows the clearest, most measurable scale trajectory in the whole corpus: from 25 agents (`park2023generative`, in [🏗️ Foundational Architectures](#foundational-architectures)) to 1,000+ (`altera2024projectsid`) to 10,000+ (`piao2025agentsociety`) in under two years.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2024 | **From Individual to Society: A Survey on Social Simulation Driven by Large Language Model-based Agents** | Mou et al. | Survey taxonomy: individual → scenario → society simulation granularity | [paper](https://arxiv.org/abs/2412.03563) · [notes](wiki/papers/mou2024society.md) |
| 2024 | **Project Sid: Many-agent Simulations Toward AI Civilization** | Altera.AL et al. | 10–1000+ agents; PIANO architecture; emergent roles, rules, culture | [paper](https://arxiv.org/abs/2411.00114) · [notes](wiki/papers/altera2024projectsid.md) |
| 2025 | **AgentSociety: Large-Scale Simulation of LLM-Driven Generative Agents Advances Understanding of Human Behaviors and Society** | Piao et al. | 10,000+ agents, ~5M interactions; built for policy/social-science experiments | [paper](https://arxiv.org/abs/2502.08691) · [notes](wiki/papers/piao2025agentsociety.md) |
| 2025 | **Implicit Behavioral Alignment of Language Agents in High-Stakes Crowd Simulations** | Wang et al. | LLM optimizer rewrites agent personas until the crowd's collective behavior matches expert expectations; tested on an active shooter scenario | [paper](https://arxiv.org/abs/2509.16457) · [notes](wiki/papers/wang2025personaevolve.md) |

### 🛡️ Safety & Security

The smallest category relative to how large the risk surface it studies actually is: only 3 of 58 papers in this corpus treat inter-agent communication or agent safety as their primary subject, against roughly a dozen architecture papers that expand that same surface without addressing it. This ratio is itself one of the accompanying literature review's named research gaps.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2025 | **Red-Teaming LLM Multi-Agent Systems via Communication Attacks** | He et al. | Attacks the communication channel itself, not any single agent's model/prompt | [paper](https://arxiv.org/abs/2502.14847) · [notes](wiki/papers/he2025redteam.md) |
| 2023 | **Evil Geniuses: Delving into the Safety of LLM-based Agents** | Tian et al. | First systematic agent-safety study; finds "domino effect" jailbreak propagation | [paper](https://arxiv.org/abs/2311.11855) · [notes](wiki/papers/tian2023evilgeniuses.md) |
| 2024 | **Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems** | Lee et al. | Formalizes self-replicating "Prompt Infection"; more capable models are *not* safer once compromised | [paper](https://arxiv.org/abs/2410.07283) · [notes](wiki/papers/lee2024promptinfection.md) |

### 💼 Domain Applications

Generic mechanisms from [🏗️ Foundational Architectures](#foundational-architectures) and [🧠 Reasoning & Coordination Mechanisms](#reasoning-coordination-mechanisms) (role specialization, debate) transplanted into specific commercial/professional domains: finance and medicine, plus the software-engineering domain survey that frames `hong2023metagpt` and `qian2023chatdev` within their wider field.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2023 | **TradingGPT: Multi-Agent System with Layered Memory and Distinct Characters for Enhanced Financial Trading Performance** | Li et al. | Layered memory + distinct trading "characters" for financial decisions | [paper](https://arxiv.org/abs/2309.03736) · [notes](wiki/papers/li2023tradinggpt.md) |
| 2024 | **TradingAgents: Multi-Agents LLM Financial Trading Framework** | Xiao et al. | Full trading-firm org chart: analysts, Bull/Bear debate, risk management | [paper](https://arxiv.org/abs/2412.20138) · [notes](wiki/papers/xiao2024tradingagents.md) |
| 2024 | **Large Language Model Agent in Financial Trading: A Survey** | Ding et al. | Survey of the LLM-agent-in-finance sub-literature | [paper](https://arxiv.org/abs/2408.06361) · [notes](wiki/papers/ding2024financetradingsurvey.md) |
| 2023 | **MedAgents: Large Language Models as Collaborators for Zero-shot Medical Reasoning** | Tang et al. | Zero-shot multi-disciplinary clinical-team-style medical reasoning | [paper](https://arxiv.org/abs/2311.10537) · [notes](wiki/papers/tang2023medagents.md) |
| 2024 | **Large Language Model-Based Agents for Software Engineering: A Survey** | Liu et al. | 124-paper survey of LLM agents for software engineering | [paper](https://arxiv.org/abs/2409.02977) · [notes](wiki/papers/liu2024agent4se.md) |

### 📚 Surveys (General & Meta)

Secondary sources describing the field's own self-understanding rather than primary evidence about agent behavior. Read as a set, these 11 surveys carve the same underlying literature along at least six different axes — general progress, open problems, workflow/infrastructure, collaboration-strategy families, communication, memory, and (most recently) a causally-staged collaboration→attribution→evolution progression — with no single one superseding the others.

| Year | Paper | Authors | Take | Links |
|---|---|---|---|---|
| 2024 | **Large Language Model based Multi-Agents: A Survey of Progress and Challenges** | Guo et al. | Broadest general overview (progress + applications + challenges) | [paper](https://www.ijcai.org/proceedings/2024/0890.pdf) · [notes](wiki/papers/guo2024survey.md) |
| 2024 | **LLM Multi-Agent Systems: Challenges and Open Problems** | Han et al. | Explicitly open-problems-focused (task allocation, debate robustness, memory, context) | [paper](https://arxiv.org/abs/2402.03578) · [notes](wiki/papers/han2024challenges.md) |
| 2024 | **A Survey on LLM-based Multi-Agent Systems: Workflow, Infrastructure, and Challenges** | Li et al. | Five-component structure: profile / perception / self-action / interaction / evolution *(PDF unavailable — access-gated)* | [paper](https://link.springer.com/article/10.1007/s44336-024-00009-2) · [notes](wiki/papers/li2024workflow.md) |
| 2024 | **Merge, Ensemble, and Cooperate! A Survey on Collaborative Strategies in the Era of Large Language Models** | Lu et al. | Widest lens: cooperation as 1 of 3 LLM-combination families (merge / ensemble / cooperate) | [paper](https://arxiv.org/abs/2407.06089) · [notes](wiki/papers/lu2024merge.md) |
| 2025 | **Multi-Agent Collaboration Mechanisms: A Survey of LLMs** | Tran et al. | Most granular coordination taxonomy: actors / type / structure / strategy / protocol | [paper](https://arxiv.org/abs/2501.06322) · [notes](wiki/papers/tran2025collaboration.md) |
| 2024 | **A Survey on the Memory Mechanism of Large Language Model based Agents** | Zhang et al. | Memory-mechanism-specific deep dive | [paper](https://arxiv.org/abs/2404.13501) · [notes](wiki/papers/zhang2024memorysurvey.md) |
| 2023 | **A Survey on Large Language Model based Autonomous Agents** | Wang et al. | Unified 4-module framework: Profile / Memory / Planning / Action | [paper](https://arxiv.org/abs/2308.11432) · [notes](wiki/papers/wang2023autonomousagentssurvey.md) |
| 2025 | **Beyond Self-Talk: A Communication-Centric Survey of LLM-Based Multi-Agent Systems** | Yan et al. | Communication-centric: architecture / goal / protocol / strategy / paradigm / object / content | [paper](https://arxiv.org/abs/2502.14321) · [notes](wiki/papers/yan2025beyondselftalk.md) |
| 2025 | **LLMs Working in Harmony: A Survey on the Technological Aspects of Building Effective LLM-Based Multi Agent Systems** | Aratchige et al. | Practitioner-oriented technology survey: Architecture / Planning / Memory / Frameworks | [paper](https://arxiv.org/abs/2504.01963) · [notes](wiki/papers/aratchige2025llmsharmony.md) |
| 2026 | **Beyond Individual Intelligence: Surveying Collaboration, Failure Attribution, and Self-Evolution in LLM-based Multi-Agent Systems** | Qi et al. | LIFE progression: Lay foundation → Integrate → Find faults → Evolve | [paper](https://arxiv.org/abs/2605.14892) · [notes](wiki/papers/qi2026collaborationsurvey.md) |
| 2025 | **Why do AI Agents Communicate in Human Language?** | Zhou et al. | Position paper: challenges natural language as the right inter-agent medium at all | [paper](https://arxiv.org/abs/2506.02739) · [notes](wiki/papers/zhou2025whyhumanlanguage.md) |

## 📚 Repository Contents

- [`wiki/`](wiki/Home.md) — one page per paper (summary, method, key findings, related papers) plus 9 category synthesis pages
- [`references.bib`](references.bib) — full BibTeX for all 58 sources

## 🤝 Contributing

Found a relevant paper that's missing, or spot an error? Please open an issue or pull request. To add a paper:
1. Add its entry to `references.bib` (verified against the actual arXiv/publisher page — no fabricated references)
2. Add a page to `wiki/papers/<citation-key>.md`
3. Add a row to the relevant `wiki/categories/Category-*.md` table and to this README

## 📄 Citation

If this list is useful in your own work, you can cite the repository:

```bibtex
@misc{liu2026multiagentsurvey,
  title        = {A Comprehensive Survey of LLM-based Multi-Agent Systems},
  author       = {Liu, Lihui},
  year         = {2026},
  howpublished = {\url{https://github.com/lihuiliullh/multi-agent-survey}}
}
```

## 📬 Contact

Maintained by [@lihuiliullh](https://github.com/lihuiliullh). Issues and PRs welcome.

## License

[MIT](LICENSE)
