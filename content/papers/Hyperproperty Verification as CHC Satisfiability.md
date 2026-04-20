---
title: "Hyperproperty Verification as CHC Satisfiability"
authors: ["Shachar Itzhaky", "Sharon Shoham", "Yakir Vizel"]
year: 2024
type: article
tags: [paper, CHC, verification, hyperproperties]
status: unread
doi: 10.48550/arXiv.2304.12588
url: http://arxiv.org/abs/2304.12588
created: 2026-04-18
---

# Hyperproperty Verification as CHC Satisfiability

**Authors:** Shachar Itzhaky, Sharon Shoham, Yakir Vizel
**Published:** 2024
**Type:** article
**DOI:** 10.48550/arXiv.2304.12588
**URL:** http://arxiv.org/abs/2304.12588

## Abstract

Hyperproperties govern the behavior of a system or systems across multiple executions, and are being recognized as an important extension of regular temporal properties. So far, such properties have resisted comprehensive treatment by modern software model-checking approaches such as IC3/PDR, due to the need to find not only an inductive invariant but also a \emph{total} alignment of different executions that facilitates simpler inductive invariants. We show how this treatment is achieved via a reduction from the verification problem of $\forall^k\exists^l$ properties to Constrained Horn Clauses. The approach is based on combining the inference of an alignment and inductive invariant in a single CHC encoding; and, for existential quantification over traces, incorporating also inference of a witness function for the existential choices, based on a game semantics with a sound-and-complete encoding to CHCs as well.

## Key Contributions

- First comprehensive reduction of hyperproperty verification (for the full ∀^k∃^l fragment) to CHC satisfiability, enabling the use of existing CHC solvers (e.g., Spacer, Eldarica) for hyperproperty checking
- Co-encodes alignment inference and inductive invariant discovery in a single CHC system, avoiding the need for a separate alignment step that prior approaches required
- Handles existential trace quantifiers by incorporating witness-function synthesis via a game-semantic formulation, with a sound-and-complete encoding into CHCs
- Brings hyperproperties (noninterference, observational determinism, robust declassification) within reach of IC3/PDR-based model checking for the first time

## Methodology

- Models ∀∃ hyperproperties as a two-player game: the universal player picks traces and the existential player must respond with witnesses satisfying the property
- Encodes the game into CHCs where unknown predicates simultaneously represent the inductive invariant, the alignment relation, and the existential witness (Skolem) functions
- Proves soundness and completeness of the encoding: a solution to the CHCs corresponds exactly to a valid proof of the hyperproperty
- Evaluates on standard hyperproperty benchmarks including noninterference, generalized noninterference (GNI), and observational determinism

## Notes

- This is a landmark paper for CHC-based verification — it significantly extends the class of properties expressible in the CHC framework beyond traditional safety/liveness
- The game-semantic encoding is elegant: it avoids explicit quantifier alternation by internalizing the ∃-player's strategy as an unknown function in the CHC system

## Gap Filled

- Prior CHC-based verification was limited to trace properties (single-execution safety/reachability); this paper extends CHCs to multi-trace hyperproperties
- Closes the gap between hyperproperty verification (previously requiring specialized tools like HyPA or self-composition) and mainstream CHC solving infrastructure
- Solves the incompleteness of naive game-based approaches for ∀∃ hyperproperties by encoding the full witness-function synthesis problem

## Connections

- Related papers: [[Prophecy Variables for Hyperproperty Verification]] (complementary approach using prophecy variables instead of CHC encoding for ∀∃ hyperproperties), [[Verifying Hyperliveness]] (hyperliveness verification — a related but distinct class of hyperproperties), [[Cartesian hoare logic for verifying k-safety properties]] (k-safety is the ∀-only fragment this paper generalizes), [[Automated Property Directed Self Composition]] (self-composition for hyperproperties, which this paper subsumes), [[Counterexample-Guided Prophecy for Model Checking Modulo the Theory of Arrays]] (prophecy-based model checking with arrays)
- Related to my research: Core CHC paper — directly advances the expressiveness of CHC-based verification; the encoding pattern (game → CHC) is a reusable technique for other relational properties

## Summary

