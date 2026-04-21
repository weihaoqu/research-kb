---
title: "Verifying Hyperliveness"
authors: ["Norine Coenen", "Bernd Finkbeiner", "César Sánchez", "Leander Tentrup"]
year: 2019
type: chapter
tags: [paper, verification, hyperproperties]
status: unread
doi: 10.1007/978-3-030-25540-4_7
url: http://arxiv.org/abs/2005.07425
created: 2026-04-18
---

# Verifying Hyperliveness

**Authors:** Norine Coenen, Bernd Finkbeiner, César Sánchez, Leander Tentrup
**Published:** 2019
**Type:** chapter
**DOI:** 10.1007/978-3-030-25540-4_7
**URL:** http://arxiv.org/abs/2005.07425

## Abstract

HyperLTL is an extension of linear-time temporal logic for the specification of hyperproperties, i.e., temporal properties that relate multiple computation traces. HyperLTL can express information flow policies as well as properties like symmetry in mutual exclusion algorithms or Hamming distances in error-resistant transmission protocols. Previous work on HyperLTL model checking has focussed on the alternation-free fragment of HyperLTL, where verification reduces to checking a standard trace property over an appropriate self-composition of the system. The alternation-free fragment does, however, not cover general hyperliveness properties. Universal formulas, for example, cannot express the secrecy requirement that for every possible value of a secret variable there exists a computation where the value is different while the observations made by the external observer are the same. In this paper, we study the more difficult case of hyperliveness properties expressed as HyperLTL formulas with quantifier alternation. We reduce existential quantification to strategic choice and show that synthesis algorithms can be used to eliminate the existential quantifiers automatically. We furthermore show that this approach can be extended to reactive system synthesis, i.e., to automatically construct a reactive system that is guaranteed to satisfy a given HyperLTL formula.

## Key Contributions

- First automated verification approach for hyperliveness properties expressed in HyperLTL with quantifier alternation (∀∃ formulas), going beyond the alternation-free fragment handled by prior work
- Reduces existential quantification in HyperLTL to strategic choice, showing that synthesis algorithms can be repurposed to eliminate existential trace quantifiers automatically
- Extends the approach to reactive system synthesis: automatically constructing systems guaranteed to satisfy a given HyperLTL specification, not just verifying existing ones
- Handles important security properties that require quantifier alternation, such as generalized noninterference (for every trace with a secret value, there exists a trace with a different secret but identical observable behavior)
- Provides a clean theoretical framework connecting hyperproperty verification to the well-studied area of reactive synthesis

## Methodology

- Encodes the ∀∃ HyperLTL model checking problem as a game: the universal quantifier is controlled by an adversary choosing traces, and the existential quantifier is controlled by a strategy that must find a matching trace
- Leverages bounded synthesis techniques to find strategies (Skolem functions) that witness the existential quantifiers, reducing the problem to constraint solving
- Uses self-composition to handle universal quantifiers (following prior work on alternation-free HyperLTL), then applies synthesis for the existential layer
- For reactive synthesis, constructs a system implementation that simultaneously satisfies the universal-existential hyperproperty by design
- Evaluates on case studies including information flow policies (GNI), symmetry properties of mutual exclusion protocols, and error-resistant transmission protocols (Hamming distance requirements)

## Notes


## Connections

- Directly extends the hyperproperty verification landscape studied in [[Hyperproperty Verification as CHC Satisfiability]], which encodes hyperproperties as CHC problems but focuses on safety hyperproperties
- Complements [[Cartesian hoare logic for verifying k-safety properties]], which handles k-safety (universally quantified) hyperproperties; this work tackles the harder liveness case with quantifier alternation
- The self-composition component connects to [[Automated Property Directed Self Composition]]
- Related to [[Prophecy Variables for Hyperproperty Verification]], which uses prophecy variables for a similar class of existentially quantified hyperproperty reasoning
- The information flow properties verified here (GNI) are the same class studied in [[Thirty-seven years of relational Hoare logic- remarks on its principles and hist]], but expressed temporally rather than relationally
- Core to Q's research: connects hyperproperties, temporal logic, synthesis, and security — particularly relevant for CHC-based approaches to information flow verification

## Gap Filled

- Prior HyperLTL model checking was limited to the alternation-free fragment (pure ∀ or pure ∃); this work handles the crucial ∀∃ alternation needed for liveness hyperproperties
- Fills the verification gap for generalized noninterference and similar properties that cannot be expressed as safety hyperproperties
- Bridges hyperproperty verification and reactive synthesis, two areas that were studied independently despite their natural connection through strategic reasoning
- Provides the missing algorithmic foundation for verifying that systems satisfy existential guarantees about trace behavior, not just universal constraints

## Summary

