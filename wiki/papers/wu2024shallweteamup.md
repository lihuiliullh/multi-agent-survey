# Shall We Team Up: Exploring Spontaneous Cooperation of Competing LLM Agents

**Authors:** Zengqing Wu, Run Peng, Shuyuan Zheng, Qianying Liu, Xu Han, Brian Inhyuk Kwon, Makoto Onizuka, Shaojie Tang, Chuan Xiao
**Venue / Year:** Findings of EMNLP 2024
**Links:** [arXiv:2402.12327](https://arxiv.org/abs/2402.12327) · [Local PDF](../../papers/wu2024shallweteamup.pdf)
**Category:** [[../categories/Category-Negotiation-and-Game-Theory]]
**Tags:** #social-simulation #cooperation #bias-elimination #deliberate-reasoning

## Summary
Questions whether carefully crafted instructions are actually needed to get realistic social-simulation behavior from LLM agents. Instead of prompting agents to cooperate, the authors deliberately strip cooperative hints and instructive keywords from prompts, then ask whether cooperation emerges *spontaneously* from agents' in-context reasoning as interactions unfold — across three competitive scenarios: Keynesian beauty contest, Bertrand price competition, and emergency evacuation.

## Method / Architecture
- A four-phase per-round simulation loop (communication → planning → action → update), run consistently across all three scenarios for systematic comparison.
- Carefully avoids both explicit cooperative instructions ("you may cooperate") and scenario-revealing keywords ("price war") to isolate genuinely emergent behavior from prompt-induced behavior.
- Uses SABM, a lightweight simulation framework, as the experimental backbone (compared against LangChain, AutoGen, AgentVerse as alternatives).
- Evaluates both qualitatively (coding communication logs for cooperative language) and quantitatively (variance of choices, converged prices, evacuation balance, with/without communication).

## Key Findings
- Spontaneous cooperation reliably emerges across all three competitive scenarios, tracking human behavioral data reasonably closely, without any explicit cooperative instruction.
- Eliminating instructive bias from prompts is methodologically important for computational social science: biased prompts risk manufacturing the very cooperative behavior a simulation is supposed to be testing for.

## Relation to Other Papers
- Directly relevant to the game-theoretic social-agent taxonomy in [[feng2024gametheoreticsurvey]] (covers exactly the "choice-focusing" and mixed cooperation/competition scenarios that survey catalogs).
- A useful methodological counterpoint to [[bianchi2024negotiationarena]]'s and [[abdelnabi2023negotiation]]'s more instruction-driven negotiation setups.

## Notes
Its bias-elimination methodology (deliberately avoiding cooperative or scenario-revealing language) is a good template for anyone designing a new agent-behavior study who wants to avoid demand characteristics.
