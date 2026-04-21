---
title: "Prophecy Variables for Hyperproperty Verification"
authors: ["Raven Beutner", "Bernd Finkbeiner"]
year: 2022
type: article
tags: [paper, verification, hyperproperties, program-logic]
status: unread
doi: 10.48550/arXiv.2206.01797
url: http://arxiv.org/abs/2206.01797
created: 2026-04-18
---

# Prophecy Variables for Hyperproperty Verification

**Authors:** Raven Beutner, Bernd Finkbeiner
**Published:** 2022
**Type:** article
**DOI:** 10.48550/arXiv.2206.01797
**URL:** http://arxiv.org/abs/2206.01797

## Abstract

Temporal logics for hyperproperties like HyperLTL use trace quantifiers to express properties that relate multiple system runs. In practice, the verification of such specifications is mostly limited to formulas without quantifier alternation, where verification can be reduced to checking a trace property over the self-composition of the system. Quantifier alternations like $\forall π. \exists π'. φ$, can either be solved by complementation or with an interpretation as a two-person game between a $\forall$-player, who incrementally constructs the trace $π$, and an $\exists$-player, who constructs $π'$ in such a way that $π$ and $π'$ together satisfy $φ$. The game-based approach is significantly cheaper but incomplete because the $\exists$-player does not know the future moves of the $\forall$-player. In this paper, we establish that the game-based approach can be made complete by adding ($ω$-regular) temporal prophecies. Our proof is constructive, yielding an effective algorithm for the generation of a complete set of prophecies.

## Key Contributions

- Proves that the game-based approach to verifying ∀∃ HyperLTL properties can be made complete by augmenting the system with omega-regular temporal prophecy variables — resolving a key limitation of game-based hyperproperty verification
- Provides a constructive proof that yields an effective algorithm for generating a complete set of prophecies, making the result practically applicable
- Shows that prophecy variables compensate for the ∃-player's lack of knowledge about the ∀-player's future moves, restoring completeness without the exponential cost of full complementation
- Establishes a clean theoretical foundation connecting prophecy (future-dependent auxiliary variables) with hyperproperty verification

## Methodology

- Models ∀∃ HyperLTL verification as a two-player game: the ∀-player incrementally constructs trace π, the ∃-player constructs π' to jointly satisfy the property φ
- Identifies incompleteness source: the ∃-player must commit to moves without seeing the ∀-player's future — prophecy variables "predict" these future choices
- Constructs omega-regular prophecies from the automaton structure of the HyperLTL formula, ensuring the prophecy language is expressive enough for completeness
- Proves soundness (adding prophecies does not introduce false positives) and completeness (every valid ∀∃ property has a proof using the generated prophecies)

## Notes

- The key insight is that prophecy variables are the dual of history variables: history variables record the past for refinement, prophecy variables predict the future for commitment — together they are complete for hyperproperty reasoning
- This paper focuses on the theoretical completeness result; practical implementation and scalability remain open challenges

## Gap Filled

- The game-based approach to ∀∃ hyperproperties was known to be incomplete; this paper precisely characterizes what is missing (future information) and provides the minimal augmentation (prophecy) to restore completeness
- Avoids the complementation-based approach which has doubly-exponential complexity, offering a more tractable path to complete ∀∃ verification
- Connects the classical concept of prophecy variables (Abadi & Lamport, 1991) to modern hyperproperty verification, bridging two previously separate research threads

## Connections

- Related papers: [[Hyperproperty Verification as CHC Satisfiability]] (complementary approach: encodes the same ∀∃ problem as CHCs rather than using prophecy variables), [[Verifying Hyperliveness]] (hyperliveness verification — prophecy variables are also relevant there), [[The future is ours- prophecy variables in separation logic]] (prophecy variables in a different verification context — separation logic), [[Cartesian hoare logic for verifying k-safety properties]] (handles the simpler ∀-only fragment without needing prophecy), [[Counterexample-Guided Prophecy for Model Checking Modulo the Theory of Arrays]] (prophecy in array model checking)
- Related to my research: Relevant to understanding the theoretical limits of CHC-based hyperproperty verification — the prophecy approach is an alternative to the CHC encoding in Itzhaky et al., and understanding both clarifies the design space

## Summary

