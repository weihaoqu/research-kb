---
title: "Data Abstraction: A General Framework to Handle Program Verification of Data Structures"
authors: ["Julien Braine", "Laure Gonnord", "David Monniaux"]
year: 2021
type: chapter
tags: [paper, verification, program-analysis]
status: unread
doi: 10.1007/978-3-030-88806-0_11
url: https://link.springer.com/10.1007/978-3-030-88806-0_11
created: 2026-04-18
---

# Data Abstraction: A General Framework to Handle Program Verification of Data Structures

**Authors:** Julien Braine, Laure Gonnord, David Monniaux
**Published:** 2021 | Static Analysis
**Type:** chapter
**DOI:** 10.1007/978-3-030-88806-0_11
**URL:** https://link.springer.com/10.1007/978-3-030-88806-0_11

## Abstract

Proving properties on programs accessing data structures such as arrays often requires universally quantiﬁed invariants, e.g., “all elements below index i are nonzero”. In this research report, we propose a general data abstraction scheme operating on Horn formulas, into which we recast previously published abstractions. We show our instantiation scheme is relatively complete: the generated purely scalar Horn clauses have a solution (inductive invariants) if and only if the original problem has one expressible by the abstraction.

## Key Contributions

- Proposes a general data abstraction framework operating on Horn clauses that recasts previously published array/data-structure abstractions (cell morphing, flat arrays, etc.) as instances of a single unified scheme
- Proves relative completeness: the generated purely scalar Horn clauses have a solution if and only if the original problem (with data structures) has a solution expressible within the abstraction — no precision is lost beyond the abstraction's inherent limitations
- Demonstrates that the framework handles not just arrays but general data structures, making it applicable to programs manipulating linked lists, trees, and other heap structures
- Shows that universally quantified invariants (e.g., "all elements below index i are nonzero") can be systematically reduced to scalar invariants through the abstraction
- Provides a clean theoretical foundation that separates the abstraction design from the solving, enabling modular combination of abstractions with different CHC solvers

## Methodology

- Formalizes data abstraction as a transformation on CHC systems: given CHCs with data-structure predicates, produces equisatisfiable CHCs over scalar (integer/Boolean) variables
- Defines an instantiation scheme parameterized by the choice of "views" into the data structure (which elements to track explicitly vs. abstract away)
- Proves the relative completeness theorem: if an inductive invariant expressible within the abstraction exists, the scalar CHC system is satisfiable
- Recasts cell morphing (Monniaux & Gonnord) and other prior abstractions as specific instantiations of the framework, demonstrating its generality
- Evaluates the framework on standard array verification benchmarks, showing the scalar CHCs are solvable by existing tools

## Notes


## Gap Filled

- Prior data-structure abstractions were developed in isolation with ad-hoc correctness arguments; this work provides a unifying framework with a clean completeness result
- Fills the theoretical gap between specific array abstraction techniques and general-purpose CHC solving by providing a formal bridge
- Addresses the limitation that most CHC solvers only handle linear arithmetic — the framework systematically eliminates data-structure reasoning while preserving verification power

## Connections

- Related papers: [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]], [[An encoding of array verification problems into array-free Horn clauses]], [[Catamorphic Abstractions for Constrained Horn Clause Satisfiability]], [[SMT-Based Array Invariant Generation]], [[Data-driven Verification of Procedural Programs with Integer Arrays]], [[Counterexample-Guided Prophecy for Model Checking Modulo the Theory of Arrays]]
- Related to my research: Central to CHC-based program verification research — the general abstraction framework directly connects to your work on program analysis and type-system-guided verification of programs with complex data structures

## Summary

