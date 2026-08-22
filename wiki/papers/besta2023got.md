# Graph of Thoughts: Solving Elaborate Problems with Large Language Models

**Authors:** Maciej Besta, Nils Blach, Ales Kubicek, Robert Gerstenberger, Michal Podstawski, Lukas Gianinazzi, Joanna Gajda, Tomasz Lehmann, Hubert Niewiadomski, Piotr Nyczyk, Torsten Hoefler
**Venue / Year:** AAAI 2024 (arXiv 2023)
**Links:** [arXiv:2308.09687](https://arxiv.org/abs/2308.09687) · [Local PDF](../../papers/besta2023got.pdf)
**Category:** [[../categories/Category-Reasoning-and-Coordination]]
**Tags:** #reasoning #graph #single-agent #scaffold

## Summary
Generalizes reasoning scaffolds one step further than [[yao2023tot]]: instead of a tree (each thought has one parent), Graph of Thoughts models LLM-generated information as an arbitrary graph, where "thoughts" are vertices and arbitrary dependency edges let thoughts be combined, aggregated, or refined via feedback loops rather than only branching and pruning.

## Method / Architecture
- Thoughts are graph vertices; edges represent arbitrary dependencies, including merging multiple prior thoughts into one (not expressible in a tree).
- Supports operations like aggregation (combining several thoughts into a stronger one) and feedback loops (revisiting and refining an existing thought), on top of the branch/prune operations ToT already supports.

## Key Findings
- On sorting tasks, GoT improves quality by 62% over ToT while simultaneously cutting cost by over 31%, showing the extra graph structure isn't just more expressive — it's also more efficient because it avoids redundant re-derivation of shared sub-results.

## Relation to Other Papers
- Direct generalization of [[yao2023tot]]'s tree structure to a graph.
- Conceptually anticipates treating agent communication topology itself as a learnable graph, the approach taken at the multi-agent-system level by [[li2025adaptivegraphpruning]].

## Notes
Like ToT, this is a single-model reasoning scaffold rather than a multi-agent system, but it's the direct conceptual bridge to graph-structured multi-agent communication topologies covered elsewhere in this wiki.
