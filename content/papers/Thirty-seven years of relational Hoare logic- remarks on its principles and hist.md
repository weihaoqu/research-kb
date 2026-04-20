---
title: "Thirty-seven years of relational Hoare logic: remarks on its principles and history"
authors: ["David A. Naumann"]
year: 2022
type: article
tags: [paper, program-logic]
status: unread
doi: 10.48550/arXiv.2007.06421
url: http://arxiv.org/abs/2007.06421
created: 2026-04-18
---

# Thirty-seven years of relational Hoare logic: remarks on its principles and history

**Authors:** David A. Naumann
**Published:** 2022
**Type:** article
**DOI:** 10.48550/arXiv.2007.06421
**URL:** http://arxiv.org/abs/2007.06421

## Abstract

Relational Hoare logics extend the applicability of modular, deductive verification to encompass important 2-run properties including dependency requirements such as confidentiality and program relations such as equivalence or similarity between program versions. A considerable number of recent works introduce different relational Hoare logics without yet converging on a core set of proof rules. This paper looks backwards to little known early work. This brings to light some principles that clarify and organize the rules as well as suggesting a new rule and a new notion of completeness.

## Key Contributions

- Provides a comprehensive historical survey tracing relational Hoare logic (RHL) from its origins (Benton 2004, but roots in 1985 work by Yang) through the explosion of variants in the 2010s–2020s
- Identifies core principles that unify the many proposed RHL rule sets, clarifying which rules are derivable from others and which represent genuinely distinct reasoning power
- Proposes a new proof rule and a new notion of completeness for relational Hoare logics, advancing the theoretical foundations
- Argues that the proliferation of RHL variants stems from underappreciation of early work, and that revisiting those roots yields a cleaner, more principled design space
- Clarifies the relationship between self-composition (reducing 2-run properties to 1-run properties) and native relational rules, showing when each is preferable

## Methodology

- Historical and meta-logical analysis: surveys the development of RHL across three decades, comparing rule sets from different authors and identifying redundancies
- Proves derivability and independence results for core RHL rules, establishing which combinations form complete or minimal rule sets
- Uses semantic arguments (based on denotational and operational semantics of the underlying language) to justify soundness and completeness claims
- Compares RHL to alternative approaches for 2-safety properties: self-composition, product programs, and type-based methods
- Examines case studies in information flow (noninterference) and program equivalence to illustrate the practical impact of different rule choices

## Notes


## Connections

- Directly foundational for [[Cartesian hoare logic for verifying k-safety properties]], which generalizes RHL from 2-safety to k-safety properties
- The self-composition technique discussed here is automated in [[Automated Property Directed Self Composition]]
- Relevant to [[Hyperproperty Verification as CHC Satisfiability]], which encodes relational properties (the same class RHL targets) as CHC problems
- Connects to [[Verifying Hyperliveness]], which extends beyond safety to liveness hyperproperties — RHL is limited to 2-safety
- The prophecy variable work in [[The future is ours- prophecy variables in separation logic]] extends Hoare-style reasoning in a complementary direction (concurrency rather than relational properties)
- Central to Q's research: RHL is a key framework for formally verifying information flow, program equivalence, and sensitivity — all connected to type systems for security

## Gap Filled

- Fills a historiographic gap: much early work on relational reasoning (1985–2000s) was scattered and not well cited by later RHL papers, leading to repeated rediscovery
- Identifies that many "new" RHL rules in recent papers are in fact derivable from a small core, reducing apparent complexity
- The proposed completeness notion fills a theoretical gap — prior RHL completeness results were either absent or used notions inherited from standard Hoare logic that do not fully apply to the relational setting
- Bridges the gap between the formal verification and programming languages communities, which developed overlapping but disconnected relational reasoning frameworks

## Summary

