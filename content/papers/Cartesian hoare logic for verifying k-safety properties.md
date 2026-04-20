---
title: "Cartesian hoare logic for verifying k-safety properties"
authors: ["Marcelo Sousa", "Isil Dillig"]
year: 2016
type: paper-conference
tags: [paper, verification, hyperproperties, program-logic]
status: unread
doi: 10.1145/2908080.2908092
url: https://dl.acm.org/doi/10.1145/2908080.2908092
created: 2026-04-18
---

# Cartesian hoare logic for verifying k-safety properties

**Authors:** Marcelo Sousa, Isil Dillig
**Published:** 2016 | Proceedings of the 37th ACM SIGPLAN Conference on Programming Language Design and Implementation
**Type:** paper-conference
**DOI:** 10.1145/2908080.2908092
**URL:** https://dl.acm.org/doi/10.1145/2908080.2908092

## Abstract

Unlike safety properties which require the absence of a “bad” program trace, k-safety properties stipulate the absence of a “bad” interaction between k traces. Examples of k-safety properties include transitivity, associativity, anti-symmetry, and monotonicity. This paper presents a sound and relatively complete calculus, called Cartesian Hoare Logic (CHL), for verifying k-safety properties. We also present an automated verification algorithm based on CHL and implement it in a tool called DESCARTES. We use DESCARTES to analyze user-defined relational operators in Java and demonstrate that DESCARTES is effective at verifying (or finding violations of) multiple k-safety properties.

## Key Contributions

- Introduces Cartesian Hoare Logic (CHL), a sound and relatively complete proof system for verifying k-safety hyperproperties — properties that relate k execution traces of a program (e.g., transitivity, associativity, anti-symmetry, monotonicity)
- Provides an automated verification algorithm that reduces k-safety verification to standard safety checking by composing k copies of a program and reasoning about their joint state
- Implements the approach in DESCARTES, a tool targeting Java programs, and demonstrates it can verify (or refute) relational properties of user-defined comparators and operators
- Achieves relative completeness by leveraging a lockstep product construction that avoids the exponential blowup of naive self-composition approaches
- Extends Hoare logic to the relational/hyper setting in a way that naturally supports properties involving more than two executions (going beyond binary relational properties)

## Methodology

- Constructs a k-fold product program that synchronizes k copies of the original program, enabling reasoning about relationships among k executions simultaneously
- Uses Cartesian predicates (conjunctions of properties over individual program copies) as loop invariants, which keeps the invariant search tractable
- Employs a verification condition generator that produces proof obligations dischargeable by SMT solvers
- Evaluates on Java programs with user-defined relational operators, checking properties like transitivity of comparators and monotonicity of arithmetic functions
- Compares against self-composition baselines to demonstrate the precision and scalability advantages of CHL

## Notes


## Gap Filled

- Prior relational verification approaches (self-composition, relational Hoare logic) were limited to 2-safety; CHL generalizes cleanly to arbitrary k, filling the gap for properties like transitivity (3-safety) and associativity (3-safety)
- Provides a practical automated tool where previous k-safety work remained largely theoretical
- Bridges the gap between hyperproperties research (which identified k-safety as important) and automated verification (which lacked tools for k > 2)

## Connections

- Related papers: [[Hyperproperty Verification as CHC Satisfiability]], [[Automated Property Directed Self Composition]], [[Proving programs robust]], [[Prophecy Variables for Hyperproperty Verification]], [[Verifying Hyperliveness]], [[Thirty-seven years of relational Hoare logic- remarks on its principles and hist]]
- Related to my research: Directly relevant to CHC-based hyperproperty verification — CHL's product construction can be encoded as CHCs, connecting to your work on CHC solving and relational verification

## Summary

