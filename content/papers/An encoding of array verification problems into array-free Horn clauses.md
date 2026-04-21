---
title: "An encoding of array verification problems into array-free Horn clauses"
authors: ["David Monniaux", "Laure Gonnord"]
year: 
type: article-journal
tags: [paper, CHC, verification, arrays]
status: unread
doi: 
url: 
created: 2026-04-18
---

# An encoding of array verification problems into array-free Horn clauses

**Authors:** David Monniaux, Laure Gonnord
**Published:** 
**Type:** article-journal



## Abstract

Automatically verifying safety properties of programs is hard, and it is even harder if the program acts upon arrays or other forms of maps. Many approaches exist for verifying programs operating upon Boolean and integer values (e.g. abstract interpretation, counterexample-guided abstraction reﬁnement using interpolants), but transposing them to array properties has been fraught with diﬃculties.

## Key Contributions

- Proposes a systematic encoding that transforms array verification problems into array-free Constrained Horn Clauses, making them solvable by standard CHC solvers without native array support
- The encoding preserves universally quantified array properties by introducing auxiliary scalar variables that represent arbitrary array elements, effectively reducing array reasoning to scalar reasoning within the CHC framework
- Demonstrates that existing CHC solvers (which handle only scalar arithmetic) can verify non-trivial array programs after the encoding, without any modifications to the solver itself
- Provides a formal soundness argument: any solution to the encoded array-free CHC system corresponds to a valid invariant (including universally quantified array properties) for the original program
- Handles common array manipulation patterns including initialization, copying, searching, and partitioning

## Methodology

- Programs with array operations are first modeled as CHC systems that include array-sort constraints (select/store from the theory of arrays)
- A transformation eliminates array variables by introducing "cell variables" -- scalars that represent the value of the array at a symbolically chosen index
- Universal quantification over array indices is captured by the non-deterministic choice of cell indices in the transformed system
- The resulting array-free CHCs contain only linear integer arithmetic constraints, enabling the use of off-the-shelf solvers like Z3/Spacer, Eldarica, etc.
- Evaluated on standard array verification benchmarks from SV-COMP and related suites

## Notes


## Gap Filled

- Directly addresses the limitation that most CHC solvers cannot reason about arrays or quantified invariants natively
- Provides a clean separation of concerns: array reasoning is handled at the encoding level, while the solver focuses on scalar invariant inference
- Bridges the gap between array-aware verification tools and the broader CHC solving ecosystem

## Connections

- Related papers:
  - [[A simple abstraction of arrays and maps by program translation]] -- same lead author (Monniaux), same conceptual approach (array elimination via translation), but targets general static analyzers rather than CHC solvers specifically
  - [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]] -- closely related technique for array elimination in CHCs using cell morphing transformations
  - [[Quantified Invariant Generation Using an Interpolating Saturation Prover]] -- alternative approach to generating quantified array invariants using interpolation
  - [[SMT-Based Array Invariant Generation]] -- SMT-based alternative that works directly with array theories
  - [[Verifying Array Manipulating Programs with Full-Program Induction]] -- induction-based approach for the same problem class
  - [[Catamorphic Abstractions for Constrained Horn Clause Satisfiability]] -- another CHC transformation technique for handling complex data structures
  - [[On Solving Universally Quantified Horn Clauses]] -- tackles universally quantified CHCs directly rather than eliminating them
- Related to my research: Core paper for CHC-based verification -- directly relevant to Q's work on encoding program verification problems into CHC and solving them with automated tools

## Summary

