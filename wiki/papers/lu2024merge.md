# Merge, Ensemble, and Cooperate! A Survey on Collaborative Strategies in the Era of Large Language Models

**Authors:** Jinliang Lu, Ziliang Pang, Min Xiao, Yaochen Zhu, Rui Xia, Jiajun Zhang
**Venue / Year:** arXiv preprint, 2024
**Links:** [arXiv:2407.06089](https://arxiv.org/abs/2407.06089) · [Local PDF](../../papers/lu2024merge.pdf)
**Category:** [[../categories/Category-Surveys]]
**Tags:** #survey #ensemble #merging #core-corpus

## Summary
Part of the original 21-source core corpus (see `../../multi_agent_llm_literature_review.tex`). Takes the widest lens among the surveys in this corpus: situates multi-agent cooperation as just one of three families of LLM-combination strategy, alongside parameter-space **Merging** (integrating multiple LLMs' weights) and output **Ensembling** (combining multiple LLMs' outputs without touching weights or requiring dialogue).

## Key Findings
- A useful reminder that multi-agent conversational coordination — the focus of most of this wiki — is a design *choice* competing with simpler, cheaper alternatives (merging, ensembling), not the only way to combine multiple models' strengths.

## Relation to Other Papers
- [[wang2024moa]]'s Mixture-of-Agents sits at the boundary between this survey's "Ensemble" and "Cooperate" categories (aggregators do lightweight synthesis of proposer outputs, without a full multi-turn dialogue).
- Complements the more MAS-specific taxonomies of [[yan2025beyondselftalk]] and [[qi2026collaborationsurvey]] by keeping non-agentic alternatives (merging, ensembling) in view as a baseline.

## Notes
See the full annotated-bibliography entry for this paper in the accompanying LaTeX literature review (Appendix A) for its original screening/quality assessment.
