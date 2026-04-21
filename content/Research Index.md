---
title: Research Knowledge Base
tags: [research, index, MOC]
created: 2026-04-19
---

# Research Knowledge Base

## How to Use This KB
- **Topics** — synthesis notes that give the big picture of each research area (living literature reviews)
- **Concepts** — atomic notes defining key ideas, techniques, and tools (dense interlinked reference)
- **Papers** — individual paper notes with metadata, contributions, and connections

## Research Topics
(link to each topic MOC in research/topics/)
- [[CHC-based Verification]] — constraint-based program verification via Horn clause solving
- [[Array Verification]] — proving properties of programs that manipulate arrays and data structures
- [[Hyperproperty Verification]] — verifying relational and k-safety properties across multiple executions
- [[Robustness and Sensitivity Analysis]] — quantitative reasoning about program stability and adversarial resilience
- [[Higher-Order and Probabilistic Verification]] — verification techniques for higher-order and probabilistic programs

## Key Concepts
(organized by category, link to each concept note in research/concepts/)

### Verification Frameworks
- [[Constrained Horn Clauses]] | [[IC3-PDR]] | [[Spacer]] | [[CEGAR]]

### Program Logics
- [[Relational Hoare Logic]] | [[Weakest Precondition]] | [[Refinement Types]]

### Properties & Abstractions
- [[Hyperproperties]] | [[k-safety Properties]] | [[Program Robustness]]
- [[Cell Morphing]] | [[Catamorphisms]] | [[Quantified Invariants]]

### Techniques
- [[Self-Composition]] | [[Prophecy Variables]] | [[Interpolation in Verification]]
- [[Game Semantics for Verification]]

### Sensitivity & Robustness
- [[Lipschitz Continuity]] | [[Differential Privacy]] | [[Adversarial Robustness]]

## Papers by Theme
(group all 31 papers under their primary theme with wikilinks)

### CHC & Solving
- [[Hyperproperty Verification as CHC Satisfiability]]
- [[Catamorphic Abstractions for Constrained Horn Clause Satisfiability]]
- [[Inductive Approach to Spacer]]
- [[Automating Induction for Solving Horn Clauses - Springer Nature Link]]
- [[On Solving Universally Quantified Horn Clauses]]

### Array & Data Structure Verification
- [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]]
- [[A simple abstraction of arrays and maps by program translation]]
- [[An encoding of array verification problems into array-free Horn clauses]]
- [[SMT-Based Array Invariant Generation]]
- [[Verifying Array Manipulating Programs with Full-Program Induction]]
- [[Counterexample-Guided Prophecy for Model Checking Modulo the Theory of Arrays]]
- [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]]
- [[Data-driven Verification of Procedural Programs with Integer Arrays]]
- [[Quantified Invariant Generation Using an Interpolating Saturation Prover]]
- [[Finding Universally Quantified Heap Invariants by Horn Clause Transformations]]
- [[Transformations for Verifying Programs with Heap-Allocated Data Structures]]

### Hyperproperties & Relational Verification
- [[Cartesian hoare logic for verifying k-safety properties]]
- [[Automated Property Directed Self Composition]]
- [[Prophecy Variables for Hyperproperty Verification]]
- [[Verifying Hyperliveness]]
- [[The future is ours- prophecy variables in separation logic]]
- [[Thirty-seven years of relational Hoare logic- remarks on its principles and hist]]

### Robustness & Sensitivity
- [[Proving programs robust]]
- [[Type-based Sensitivity Analysis]]
- [[Beyond Local Sensitivity via Down Sensitivity]]
- [[Towards Deep Learning Models Resistant to Adversarial Attacks]]
- [[Adversarial Robustness of Supervised Sparse Coding]]
- [[Analytical bounds on the local Lipschitz constants of ReLU networks]]
- [[DifferentialPrivacy.org]]

### Higher-Order & Probabilistic
- [[Automated Verification of Higher-Order Probabilistic Programs via a Dependent Re]]
- [[Higher-Order Weakest Precondition Transformers via a CPS Transformation]]

## Q's Active Research

- [[Relational Cell Morphing]] — active project targeting ARRAY 2026 / POPL 2027; extends cell morphing to verify relational properties of array programs
- [[PCSat]] — the pfwCSP solver powering all constraint encodings
- [[pfwCSP]] — constraint language extending CHC with predicate-unknown functions and well-foundedness constraints
- [[Cell re-selection]] — dynamic cell selection mechanism (formerly PickK) using prophecy for d0 guessing
- [[HIT-MISS dichotomy]] — encoding-level split in the cell morphing framework (HIT = index match, MISS = index mismatch)
- See also: `relcm/` folder — 24 detailed encoding notes covering the full relational cell morphing pipeline

## Statistics
- Topics: 5
- Concepts: 20
- Papers: 31
- Last updated: 2026-04-19
