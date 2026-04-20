---
title: "SMT-Based Array Invariant Generation"
authors: ["Daniel Larraz", "Enric Rodríguez-Carbonell", "Albert Rubio"]
year: 2013
type: chapter
tags: [paper, arrays, program-analysis]
status: unread
doi: 10.1007/978-3-642-35873-9_12
url: http://link.springer.com/10.1007/978-3-642-35873-9_12
created: 2026-04-18
---

# SMT-Based Array Invariant Generation

**Authors:** Daniel Larraz, Enric Rodríguez-Carbonell, Albert Rubio
**Published:** 2013 | Verification, Model Checking, and Abstract Interpretation
**Type:** chapter
**DOI:** 10.1007/978-3-642-35873-9_12
**URL:** http://link.springer.com/10.1007/978-3-642-35873-9_12

## Abstract

This paper presents a constraint-based method for generating universally quantiﬁed loop invariants over array and scalar variables. Constraints are solved by means of an SMT solver, thus leveraging recent advances in SMT solving for the theory of non-linear arithmetic. The method has been implemented in a prototype program analyzer, and a wide sample of examples illustrating its power is shown.

## Key Contributions

- Introduces a constraint-based method for automatically generating universally quantified loop invariants over both array and scalar variables, a notoriously hard problem in program verification
- Reduces invariant generation to constraint solving over non-linear arithmetic, delegating to SMT solvers rather than requiring custom fixed-point engines
- Supports invariants with nested quantifier structure (e.g., ∀i. 0 ≤ i < n → A[i] = f(i)), going beyond flat quantifier-free invariants common in earlier work
- Demonstrates broad applicability on classic array benchmarks (initialization, copy, partition, sorting) that challenge many existing tools

## Methodology

- Parameterizes candidate invariants as templates with unknown coefficients, then generates verification conditions whose satisfiability implies correctness of the invariant
- Encodes the resulting constraints (including Farkas' lemma applications for universally quantified implications) into non-linear arithmetic queries for SMT solvers
- Exploits the theory of non-linear real/integer arithmetic in modern SMT solvers (e.g., Z3) to solve the generated constraints
- Iteratively refines templates guided by counterexamples when initial templates are insufficient
- Implements the approach in a prototype analyzer and evaluates on standard array manipulation benchmarks

## Notes


## Connections

- Directly related to [[An encoding of array verification problems into array-free Horn clauses]] and [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]], which take a complementary approach of eliminating arrays entirely before solving Horn clauses
- Addresses the same class of problems as [[Verifying Array Manipulating Programs with Full-Program Induction]] and [[Data-driven Verification of Procedural Programs with Integer Arrays]], but uses constraint-based invariant synthesis rather than induction or data-driven learning
- The quantified invariant generation problem connects to [[Quantified Invariant Generation Using an Interpolating Saturation Prover]] and [[Finding Universally Quantified Heap Invariants by Horn Clause Transformations]]
- Relevant to CHC-based verification pipelines since generated invariants serve as solutions to the Horn clause constraints arising from array programs

## Gap Filled

- Bridges the gap between template-based invariant generation (typically limited to scalar programs) and the need for quantified reasoning over array contents
- Prior constraint-based methods could not handle universally quantified array properties; this work shows how Farkas' lemma and SMT solving over non-linear arithmetic close that gap
- Provides an alternative to abstract interpretation for array invariants that avoids the precision loss inherent in array abstraction domains
- Complements Horn clause transformation approaches by working directly with arrays rather than requiring a lossy encoding to array-free form

## Summary

