---
title: "Verifying Array Manipulating Programs with Full-Program Induction"
authors: ["Supratik Chakraborty", "Ashutosh Gupta", "Divyesh Unadkat"]
year: 2020
type: article
tags: [paper, verification, arrays, program-analysis]
status: unread
doi: 10.48550/arXiv.2002.09857
url: http://arxiv.org/abs/2002.09857
created: 2026-04-18
---

# Verifying Array Manipulating Programs with Full-Program Induction

**Authors:** Supratik Chakraborty, Ashutosh Gupta, Divyesh Unadkat
**Published:** 2020
**Type:** article
**DOI:** 10.48550/arXiv.2002.09857
**URL:** http://arxiv.org/abs/2002.09857

## Abstract

We present a full-program induction technique for proving (a sub-class of) quantified as well as quantifier-free properties of programs manipulating arrays of parametric size N. Instead of inducting over individual loops, our technique inducts over the entire program (possibly containing multiple loops) directly via the program parameter N. Significantly, this does not require generation or use of loop-specific invariants. We have developed a prototype tool Vajra to assess the efficacy of our technique. We demonstrate the performance of Vajra vis-a-vis several state-of-the-art tools on a set of array manipulating benchmarks.

## Key Contributions

- Introduces full-program induction: instead of finding loop invariants individually, induct over the entire program's parameter N (array size), avoiding the need for loop-specific invariant generation entirely
- Handles both quantified properties (∀i. 0 ≤ i < N → P(A[i])) and quantifier-free properties of array-manipulating programs, covering a broad class of specifications
- Develops the Vajra prototype tool implementing this technique and demonstrates competitive or superior performance against state-of-the-art array verification tools
- Shows that for programs with parametric array size, mathematical induction on the parameter is often simpler and more natural than finding complex quantified loop invariants
- The technique applies to programs with multiple loops, where finding mutually consistent loop invariants is especially difficult for traditional approaches

## Methodology

- Models array-manipulating programs as parameterized by array size N, then proves the property for N=0 (base case) and shows that correctness for N implies correctness for N+1 (inductive step)
- The inductive step relates the execution of the program on arrays of size N+1 to its execution on arrays of size N, typically by showing the last iteration of each loop processes only the new element
- Reduces the inductive step to a bounded verification problem (single loop iteration), which can be discharged by SMT solvers without quantified invariants
- Implements the approach in Vajra and benchmarks against tools like Booster, VAPHOR, VeriAbs, and others on SV-COMP array benchmarks
- Handles programs where the relationship between consecutive sizes is more complex by introducing auxiliary lemmas about individual loop behaviors

## Notes


## Connections

- Directly complementary to [[SMT-Based Array Invariant Generation]], which takes the traditional approach of synthesizing quantified loop invariants — full-program induction sidesteps that entirely
- Related to [[An encoding of array verification problems into array-free Horn clauses]] and [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]], which transform array programs to eliminate arrays before verification; full-program induction is an orthogonal strategy
- Connects to [[Automating Induction for Solving Horn Clauses - Springer Nature Link]], which also uses induction but within the CHC solving framework
- The benchmark comparison includes tools based on [[Data-driven Verification of Procedural Programs with Integer Arrays]] and [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]]
- Relevant to Q's program analysis research: offers a fundamentally different proof strategy for array programs that could complement CHC-based approaches

## Gap Filled

- Traditional array verification requires quantified loop invariants, which are hard to discover automatically; full-program induction eliminates this bottleneck for parametric programs
- Prior induction-based approaches inducted over individual loops; this work shows that inducting over the whole program is both simpler and more powerful for multi-loop programs
- Fills the gap between manual proof strategies (where human provers naturally use induction on data size) and automated verification (which had not exploited this strategy)
- Provides an alternative verification paradigm that works well precisely where invariant-based methods struggle: programs with complex quantified properties over arrays

## Summary

