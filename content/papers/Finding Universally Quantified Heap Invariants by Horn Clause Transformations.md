---
title: "Finding Universally Quantified Heap Invariants by Horn Clause Transformations"
authors: ["Zafer Esen", "Philipp Rümmer", "Tjark Weber"]
year: 2025
type: paper-conference
tags: [paper, CHC, program-analysis]
status: unread
doi: 10.1007/978-3-031-87054-5_4
url: 
created: 2026-04-18
---

# Finding Universally Quantified Heap Invariants by Horn Clause Transformations

**Authors:** Zafer Esen, Philipp Rümmer, Tjark Weber
**Published:** 2025 | Fundamentals of Software Engineering
**Type:** paper-conference
**DOI:** 10.1007/978-3-031-87054-5_4


## Abstract

A common approach in software verification is to encode a program as a set of Constrained Horn Clauses (CHCs), which are then processed and solved automatically by a CHC solver. To streamline this verification approach for the case of programs operating on mutable linked data-structures, we have in earlier work proposed a theory of heaps, defined within the SMT-LIB framework, which enables us to represent programs as CHCs with minimal loss of structural information. By preserving high-level program information in the encoding, the theory of heaps enables CHC solvers to apply various internal techniques for handling program heap; among others, to encode the heap further using the theory of arrays, to apply shape analysis, or to translate to a heap-less program with the help of invariants. This paper explores the third option, developing transformation rules that rewrite a set of CHCs into an equisatisfiable set of CHCs with additional predicates representing heap invariants. The proposed method generalises the notion of space invariants, which were previously introduced for verifying Java programs, by lifting the entire transformation process to the CHC level. The paper defines the transformation rules, provides detailed correctness proofs, and discusses the strengths and limitations of the approach. We also outline possible extensions of the method.

## Key Contributions

- Develops transformation rules that rewrite CHCs with heap predicates into equisatisfiable CHCs augmented with additional predicates representing universally quantified heap invariants
- Generalizes the notion of "space invariants" (previously specific to Java verification) by lifting the entire invariant discovery process to the CHC level, making it language-agnostic
- Builds on the authors' prior theory of heaps (defined within SMT-LIB) that encodes heap-manipulating programs as CHCs while preserving high-level structural information about linked data structures
- Provides detailed correctness proofs for the transformation rules, establishing that the rewritten CHC system is equisatisfiable with the original
- Identifies the strengths and limitations of the approach and outlines extensions, including handling of more complex heap topologies

## Methodology

- Starts from a CHC encoding of heap-manipulating programs using a theory of heaps that represents pointer structures, allocation, and dereferencing within the SMT-LIB framework
- Defines transformation rules that introduce new predicates capturing universally quantified properties over all reachable heap cells (e.g., "all nodes in a linked list satisfy property P")
- The transformation rewrites the original CHC system into one where heap operations are replaced by scalar constraints plus the new invariant predicates, yielding an array-free and heap-free system
- Proves equisatisfiability: the transformed system has a solution if and only if the original system does
- Discusses three possible approaches enabled by the theory of heaps — encoding via array theory, shape analysis, and invariant-based heap elimination — and focuses on the third

## Notes


## Gap Filled

- Prior CHC-based heap verification either required native heap/array support in the solver or used incomplete heuristics; this work systematically eliminates heap reasoning via sound transformations
- Fills the gap between Java-specific space invariant techniques and general-purpose CHC solving by abstracting the approach to the clause level
- Addresses the challenge of discovering universally quantified invariants for linked structures, which most CHC solvers cannot synthesize directly

## Connections

- Related papers: [[An encoding of array verification problems into array-free Horn clauses]], [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]], [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]], [[Catamorphic Abstractions for Constrained Horn Clause Satisfiability]], [[The future is ours- prophecy variables in separation logic]], [[On Solving Universally Quantified Horn Clauses]]
- Related to my research: Directly relevant to CHC-based program verification — the heap-to-scalar transformation extends the reach of CHC solvers to heap-manipulating programs, connecting to your work on type systems and program analysis for pointer-rich languages

## Summary

