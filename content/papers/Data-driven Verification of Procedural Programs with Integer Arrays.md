---
title: "Data-driven Verification of Procedural Programs with Integer Arrays"
authors: ["Ahmed Bouajjani", "Wael-Amine Boutglay", "Peter Habermehl"]
year: 2025
type: article
tags: [paper, verification, arrays]
status: unread
doi: 10.48550/arXiv.2505.15958
url: http://arxiv.org/abs/2505.15958
created: 2026-04-18
---

# Data-driven Verification of Procedural Programs with Integer Arrays

**Authors:** Ahmed Bouajjani, Wael-Amine Boutglay, Peter Habermehl
**Published:** 2025
**Type:** article
**DOI:** 10.48550/arXiv.2505.15958
**URL:** http://arxiv.org/abs/2505.15958

## Abstract

We address the problem of verifying automatically procedural programs manipulating parametric-size arrays of integers, encoded as a constrained Horn clauses solving problem. We propose a new algorithmic method for synthesizing loop invariants and procedure pre/post-conditions represented as universally quantified first-order formulas constraining the array elements and program variables. We adopt a data-driven approach that extends the decision tree Horn-ICE framework to handle arrays. We provide a powerful learning technique based on reducing a complex classification problem of vectors of integer arrays to a simpler classification problem of vectors of integers. The obtained classifier is generalized to get universally quantified invariants and procedure pre/post-conditions. We have implemented our method and shown its efficiency and competitiveness w.r.t. state-of-the-art tools on a significant benchmark.

## Key Contributions

- Proposes a data-driven approach to synthesizing universally quantified loop invariants and procedure pre/post-conditions for programs manipulating integer arrays, encoded as a CHC solving problem
- Extends the Horn-ICE (Implication CounterExample) framework — previously limited to scalar programs — to handle arrays, a significant generalization
- Introduces a key reduction technique: transforms the complex classification problem over vectors of integer arrays into a simpler classification problem over vectors of integers, making machine learning applicable
- The learned scalar classifier is then generalized back to universally quantified formulas over arrays, bridging the gap between data-driven learning and quantified reasoning
- Demonstrates competitiveness with state-of-the-art array verification tools, showing the data-driven approach is practical for real benchmarks

## Methodology

- Encodes array programs (including procedures with parameters) as constrained Horn clauses, with unknown predicates representing loop invariants and procedure summaries
- Samples concrete program states (array configurations + scalar variables) as positive, negative, and implication examples following the ICE learning framework
- Reduces array examples to scalar examples by projecting each array to a finite set of derived integer features (e.g., element values at specific indices, array length), enabling standard decision tree learning
- Learns a decision tree classifier on the scalar projection, then lifts it back to a universally quantified formula over array elements
- Iterates between the learner and a CHC-based verifier that provides counterexamples, converging when the invariant is inductive

## Notes


## Gap Filled

- Prior data-driven invariant synthesis (ICE learning, decision tree learning) was limited to scalar programs; this work extends the paradigm to quantified array properties
- Fills the gap between the success of machine-learning-based invariant synthesis for simple programs and the need for quantified invariants in array-manipulating code
- Addresses the limitation of purely symbolic CHC solvers that struggle with quantifier instantiation for array properties, offering a complementary data-driven alternative

## Connections

- Related papers: [[An encoding of array verification problems into array-free Horn clauses]], [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]], [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]], [[SMT-Based Array Invariant Generation]], [[Quantified Invariant Generation Using an Interpolating Saturation Prover]], [[Verifying Array Manipulating Programs with Full-Program Induction]]
- Related to my research: Combines CHC solving with machine learning for invariant synthesis — connects to your interests in program analysis and could inform type-directed approaches that use data-driven techniques to infer refinement types over arrays

## Summary

