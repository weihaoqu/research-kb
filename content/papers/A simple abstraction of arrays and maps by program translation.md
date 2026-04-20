---
title: "A simple abstraction of arrays and maps by program translation"
authors: ["David Monniaux", "Francesco Alberti"]
year: 2015
type: article
tags: [paper, arrays, program-analysis]
status: unread
doi: 10.48550/arXiv.1506.04161
url: http://arxiv.org/abs/1506.04161
created: 2026-04-18
---

# A simple abstraction of arrays and maps by program translation

**Authors:** David Monniaux, Francesco Alberti
**Published:** 2015
**Type:** article
**DOI:** 10.48550/arXiv.1506.04161
**URL:** http://arxiv.org/abs/1506.04161

## Abstract

We present an approach for the static analysis of programs handling arrays, with a Galois connection between the semantics of the array program and semantics of purely scalar operations. The simplest way to implement it is by automatic, syntactic transformation of the array program into a scalar program followed analysis of the scalar program with any static analysis technique (abstract interpretation, acceleration, predicate abstraction,.. .). The scalars invariants thus obtained are translated back onto the original program as universally quantified array invariants. We illustrate our approach on a variety of examples, leading to the " Dutch flag " algorithm.

## Key Contributions

- Establishes a Galois connection between array program semantics and purely scalar semantics, providing a sound abstraction framework for array reasoning
- Reduces array verification to scalar verification via automatic syntactic program transformation, enabling reuse of any existing scalar analysis technique (abstract interpretation, CEGAR, predicate abstraction, acceleration)
- The scalar invariants discovered are automatically lifted back to universally quantified array invariants, bridging the gap between scalar and array domains
- Demonstrates the approach on non-trivial examples including Dijkstra's Dutch National Flag algorithm, showing practical applicability beyond toy programs
- The translation-based approach is modular: improvements to scalar analyzers immediately benefit array analysis without any changes to the array abstraction layer

## Methodology

- Program transformation: array programs are syntactically rewritten into scalar programs that track representative array elements and their indices
- The transformation introduces scalar variables to represent array cells and maintains relationships between indices and values
- Soundness is guaranteed via a formal Galois connection: any invariant proved on the scalar program corresponds to a valid universally quantified property of the original array program
- The approach is tool-agnostic -- the transformed scalar program can be fed to any off-the-shelf verifier
- Evaluated on benchmarks including initialization loops, copy loops, partition algorithms, and the Dutch Flag algorithm

## Notes


## Gap Filled

- Addresses the fundamental difficulty of reasoning about unbounded data structures (arrays) by reducing the problem to well-understood scalar analysis
- Provides a lightweight alternative to dedicated array logics or specialized abstract domains for arrays, lowering the barrier to entry for array verification
- Complements Horn clause-based approaches by offering a preprocessing step that eliminates array operations before CHC encoding

## Connections

- Related papers:
  - [[An encoding of array verification problems into array-free Horn clauses]] -- same lead author (Monniaux), same core idea of eliminating arrays, but targets CHC solvers specifically rather than general scalar analyzers
  - [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]] -- another array-to-scalar reduction strategy for Horn clause solving
  - [[SMT-Based Array Invariant Generation]] -- alternative approach using SMT solvers directly for array invariants
  - [[Verifying Array Manipulating Programs with Full-Program Induction]] -- tackles the same problem domain with inductive reasoning
  - [[Data-driven Verification of Procedural Programs with Integer Arrays]] -- data-driven approach to the same class of programs
  - [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]] -- general data abstraction framework that subsumes array abstraction
- Related to my research: Directly relevant to CHC-based program verification -- this translation can serve as a frontend preprocessing step before CHC encoding, making array programs amenable to standard CHC solvers

## Summary

