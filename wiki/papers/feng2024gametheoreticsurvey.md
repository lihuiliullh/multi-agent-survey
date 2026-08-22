# A Survey on Large Language Model-Based Social Agents in Game-Theoretic Scenarios

**Authors:** Xiachong Feng, Longxu Dou, Ella Li, Qinghao Wang, Haochuan Wang, Yu Guo, Chang Ma, Lingpeng Kong
**Venue / Year:** Transactions on Machine Learning Research, 2025
**Links:** [arXiv:2412.03920](https://arxiv.org/abs/2412.03920) · [Local PDF](../../papers/feng2024gametheoreticsurvey.pdf)
**Category:** [[../categories/Category-Negotiation-and-Game-Theory]]
**Tags:** #survey #game-theory #social-intelligence #taxonomy

## Summary
Systematically reviews LLM-based social agents evaluated in game-theoretic scenarios, organizing the field into three components: Game Framework (Choice-Focusing games like prisoner's dilemma, poker, auctions vs. Communication-Focusing games like negotiation, diplomacy, Werewolf, Avalon), Social Agent (preference, belief, and reasoning modules, plus their triangular interaction), and Evaluation Protocol (game-agnostic and game-specific metrics).

## Method / Architecture
- Game Framework taxonomy splits into Choice-Focusing (minimal/no communication, e.g. iterated prisoner's dilemma, poker, auctions) and Communication-Focusing (negotiation, diplomacy, social-deduction games like Werewolf/Avalon).
- Social Agent taxonomy: Preference Module (intrinsic preferences, preference-following), Belief Module (internal belief, enhancement, revision), Reasoning Module (classic, theory-of-mind, reinforcement-learning-based).
- Evaluation Protocol: game-agnostic metrics (usable across scenarios) vs. game-specific metrics (tailored to one game's structure).

## Key Findings
- Existing research is scattered across many bespoke game setups with no unifying comparison; this survey is explicitly positioned as filling that gap.
- GPT-3.5 vs. GPT-4 show divergent tendencies even in identical classic games (e.g. one paper finds GPT-3.5 more human-like/fair, another finds GPT-4 more rigid) — model identity, not just prompting, materially shapes strategic behavior.

## Relation to Other Papers
- Provides the taxonomic umbrella under which [[abdelnabi2023negotiation]], [[bianchi2024negotiationarena]], and [[wu2024shallweteamup]] all sit as specific instances (negotiation and choice-focusing games respectively).

## Notes
The clearest single reference for anyone wanting to place a new negotiation/game-theoretic agent paper within the field's existing taxonomy rather than reinventing categories.
