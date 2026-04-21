---
title: "Counterexample-Guided Prophecy for Model Checking Modulo the Theory of Arrays"
authors: ["Makai Mann", "Ahmed Irfan", "Alberto Griggio", "Oded Padon", "Clark Barrett"]
year: 
type: article-journal
tags: [paper, arrays, program-logic]
status: unread
doi: 
url: 
created: 2026-04-18
---

# Counterexample-Guided Prophecy for Model Checking Modulo the Theory of Arrays

**Authors:** Makai Mann, Ahmed Irfan, Alberto Griggio, Oded Padon, Clark Barrett
**Published:** 
**Type:** article-journal



## Abstract

We develop a framework for model checking inﬁnite-state systems by automatically augmenting them with auxiliary variables, enabling quantiﬁer-free induction proofs for systems that would otherwise require quantiﬁed invariants. We combine this mechanism with a counterexample-guided abstraction reﬁnement scheme for the theory of arrays. Our framework can thus, in many cases, reduce inductive reasoning with quantiﬁers and arrays to quantiﬁer-free and array-free reasoning. We evaluate the approach on a wide set of benchmarks from the literature. The results show that our implementation often outperforms state-of-the-art tools, demonstrating its practical potential.

## Key Contributions

- Develops a framework for model checking infinite-state systems with arrays by automatically introducing prophecy (auxiliary) variables that enable quantifier-free inductive proofs for properties that normally require quantified invariants
- Combines prophecy variable introduction with counterexample-guided abstraction refinement (CEGAR) specifically tailored for the theory of arrays
- Reduces the hard problem of finding quantified array invariants to the much simpler problem of finding quantifier-free, array-free invariants — a significant practical simplification
- Outperforms state-of-the-art array verification tools on a wide benchmark suite, demonstrating the practical viability of the approach
- Provides a general framework: the prophecy variable mechanism is not tied to a specific verification algorithm and can be integrated with various model checking back-ends

## Methodology

- Augments the transition system with prophecy variables — auxiliary variables that "predict" future array accesses, effectively witnessing universal quantifiers in invariants
- Uses CEGAR to iteratively refine the set of prophecy variables: when a spurious counterexample is found, analyzes it to determine which new prophecy variables to introduce
- The refinement loop terminates when either a real counterexample is found or the prophecy variables are sufficient to prove the property with quantifier-free reasoning
- Evaluates on benchmarks from the array verification literature, comparing against tools like MCMT, IE, and others that handle array-manipulating systems
- Implements the approach on top of existing model checking infrastructure (Pono, based on SMT solving)

## Notes


## Gap Filled

- Previous array model checking approaches either required users to supply quantified invariants manually or used incomplete heuristics; this work automates the process via CEGAR-driven prophecy
- Bridges the gap between quantifier-free model checking (which is well-supported by SMT) and the quantified reasoning needed for arrays
- Fills a theoretical gap by showing that prophecy variables (traditionally used in concurrency verification) are effective for array reasoning

## Connections

- Related papers: [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]], [[An encoding of array verification problems into array-free Horn clauses]], [[SMT-Based Array Invariant Generation]], [[Quantified Invariant Generation Using an Interpolating Saturation Prover]], [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]], [[The future is ours- prophecy variables in separation logic]], [[Prophecy Variables for Hyperproperty Verification]]
- Related to my research: Connects to CHC-based verification since array model checking problems can be encoded as CHCs; the prophecy variable technique offers an alternative to quantified Horn clause solving

## Summary

