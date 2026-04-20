---
title: "Automating Induction for Solving Horn Clauses | Springer Nature Link"
authors: []
year: 
type: webpage
tags: [paper, CHC, program-analysis]
status: unread
doi: 
url: https://link.springer.com/chapter/10.1007/978-3-319-63390-9_30
created: 2026-04-18
---

# Automating Induction for Solving Horn Clauses | Springer Nature Link

**Authors:** 
**Published:** 
**Type:** webpage

**URL:** https://link.springer.com/chapter/10.1007/978-3-319-63390-9_30

## Abstract

*No abstract available*

## Key Contributions

- Automates inductive reasoning within CHC (Constrained Horn Clause) solving, addressing the fundamental challenge that many CHC systems require inductive invariants that standard solvers cannot discover
- Proposes techniques to automatically identify when induction is needed and to select appropriate induction schemas, removing the need for manual annotation of induction hypotheses
- Integrates induction into the CHC solving loop, allowing solvers to handle recursive data structures, loops with complex termination arguments, and programs requiring mathematical induction over integers
- Demonstrates that induction-augmented CHC solving can verify programs that are beyond the reach of standard interpolation-based or abstract interpretation-based CHC solvers
- The approach is solver-agnostic in principle: the induction transformation produces standard CHCs that any backend solver can process

## Methodology

- Detects unsolvable CHC patterns that indicate the need for induction (e.g., recursive predicate definitions where no finite unfolding suffices)
- Applies induction schemas by transforming the CHC system: introduces strengthened clauses that encode the induction hypothesis and step, reducing the problem to proving the base case and inductive step as standard CHC satisfiability
- The induction variable and schema are selected heuristically based on the structure of the recursive predicates and the arithmetic constraints in the clauses
- The transformed (strengthened) CHC system is then solved by a standard CHC solver, making the approach a preprocessor/wrapper around existing tools
- Evaluated on benchmarks from program verification (loop invariants, recursive functions) where standard CHC solvers fail

## Notes


## Gap Filled

- Addresses a fundamental limitation of CHC solvers: the inability to discover inductive invariants without external guidance, which is the main bottleneck for verifying programs with loops or recursion
- Provides an automated alternative to manual invariant strengthening, which is error-prone and requires verification expertise
- Bridges the gap between CHC solving (which excels at safety checking with given invariants) and inductive theorem proving (which excels at discovering inductive arguments)

## Connections

- Related papers:
  - [[Inductive Approach to Spacer]] -- related work on adding induction to the Spacer CHC solver specifically
  - [[Verifying Array Manipulating Programs with Full-Program Induction]] -- applies induction specifically to array programs, a key application domain for inductive CHC solving
  - [[Catamorphic Abstractions for Constrained Horn Clause Satisfiability]] -- another approach to enriching CHC solving with structural reasoning (catamorphisms vs. induction)
  - [[On Solving Universally Quantified Horn Clauses]] -- universally quantified CHCs often require induction for solution
  - [[An encoding of array verification problems into array-free Horn clauses]] -- the encoded CHCs may require induction to solve, making this paper's techniques directly applicable
  - [[Automated Verification of Higher-Order Probabilistic Programs via a Dependent Re]] -- extends CHC with new predicate variable kinds; induction could strengthen the fixed-point reasoning
- Related to my research: Core CHC paper -- automating induction is one of the key open problems in CHC solving and directly relevant to Q's research on program analysis via constrained Horn clauses

## Summary

