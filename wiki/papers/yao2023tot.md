# Tree of Thoughts: Deliberate Problem Solving with Large Language Models

**Authors:** Shunyu Yao, Dian Yu, Jeffrey Zhao, Izhak Shafran, Thomas L. Griffiths, Yuan Cao, Karthik Narasimhan
**Venue / Year:** NeurIPS 2023
**Links:** [arXiv:2305.10601](https://arxiv.org/abs/2305.10601) · [Local PDF](../../papers/yao2023tot.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #search #single-agent #scaffold

## Summary
A single-model reasoning scaffold, not a multi-agent system, but foundational to how later multi-agent reasoning frameworks are described. Tree of Thoughts generalizes chain-of-thought prompting: instead of one linear left-to-right token stream, the model explores a tree of intermediate "thoughts," self-evaluating branches and backtracking, which enables genuine search and lookahead rather than committing irrevocably to the first decision.

## Method / Architecture
- Decomposes problem-solving into intermediate "thought" units rather than raw tokens.
- Supports multiple exploration strategies (breadth-first, depth-first) over the thought tree.
- Self-evaluation at each node decides whether to continue, backtrack, or prune a branch.

## Key Findings
- On tasks needing non-trivial planning or search (Game of 24, Creative Writing, Mini Crosswords), ToT dramatically outperforms chain-of-thought prompting — e.g. raising Game of 24 success from 4% (GPT-4 + CoT) to 74%.

## Relation to Other Papers
- Cited throughout this corpus (e.g. in [[aratchige2025llmsharmony]]'s planning section) as the conceptual origin of "search-based planning," which multi-agent frameworks like [[besta2023got]] and [[li2025adaptivegraphpruning]] generalize from a tree to a graph structure.
- Its self-evaluation/backtracking idea reappears, generalized to a full agent loop with anticipatory lookahead, in [[wang2024devilsadvocate]].

## Notes
Included in this corpus as essential background even though it predates and is architecturally distinct from genuine multi-agent debate — nearly every reasoning-mechanism paper here positions itself relative to ToT.
