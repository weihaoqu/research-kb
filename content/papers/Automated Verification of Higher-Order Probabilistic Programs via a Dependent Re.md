---
title: "Automated Verification of Higher-Order Probabilistic Programs via a Dependent Refinement Type System"
authors: ["Satoshi Kura", "Hiroshi Unno"]
year: 2024
type: article
tags: [paper, verification, probabilistic, type-systems]
status: unread
doi: 10.48550/arXiv.2407.02975
url: http://arxiv.org/abs/2407.02975
created: 2026-04-18
---

# Automated Verification of Higher-Order Probabilistic Programs via a Dependent Refinement Type System

**Authors:** Satoshi Kura, Hiroshi Unno
**Published:** 2024
**Type:** article
**DOI:** 10.48550/arXiv.2407.02975
**URL:** http://arxiv.org/abs/2407.02975

## Abstract

Verification of higher-order probabilistic programs is a challenging problem. We present a verification method that supports several quantitative properties of higher-order probabilistic programs. Usually, extending verification methods to handle the quantitative aspects of probabilistic programs often entails extensive modifications to existing tools, reducing compatibility with advanced techniques developed for qualitative verification. In contrast, our approach necessitates only small amounts of modification, facilitating the reuse of existing techniques and implementations. On the theoretical side, we propose a dependent refinement type system for a generalised higher-order fixed point logic (HFL). Combined with continuation-passing style encodings of properties into HFL, our dependent refinement type system enables reasoning about several quantitative properties, including weakest pre-expectations, expected costs, moments of cost, and conditional weakest pre-expectations for higher-order probabilistic programs with continuous distributions and conditioning. The soundness of our approach is proved in a general setting using a framework of categorical semantics so that we don't have to repeat similar proofs for each individual problem. On the empirical side, we implement a type checker for our dependent refinement type system that reduces the problem of type checking to constraint solving. We introduce admissible predicate variables and integrable predicate variables to constrained Horn clauses (CHC) so that we can soundly reason about the least fixed points and samplings from probability distributions. Our implementation demonstrates that existing CHC solvers developed for non-probabilistic programs can be extended to a solver for the extended CHC with only small efforts. We also demonstrate the ability of our type checker to verify various concrete examples.

## Key Contributions

- Proposes a dependent refinement type system for generalized Higher-order Fixed point Logic (HFL) that enables automated verification of quantitative properties of higher-order probabilistic programs
- Supports a broad spectrum of quantitative properties: weakest pre-expectations, expected costs, cost moments, and conditional weakest pre-expectations -- all within a single unified framework
- Introduces admissible and integrable predicate variables as extensions to Constrained Horn Clauses (CHC), enabling sound reasoning about least fixed points and sampling from probability distributions within the CHC framework
- Demonstrates that existing CHC solvers for non-probabilistic programs can be extended with minimal effort to handle probabilistic verification, maximizing reuse of mature verification infrastructure
- Proves soundness via categorical semantics in a general setting, avoiding the need to repeat soundness proofs for each quantitative property individually

## Methodology

- Encodes quantitative properties of probabilistic programs into Higher-order Fixed point Logic (HFL) using continuation-passing style (CPS) transformations
- The dependent refinement type system for HFL serves as the bridge: type checking a program in this system implies the target quantitative property holds
- Type checking is reduced to constraint solving over an extended CHC system that includes admissible predicate variables (for least fixed-point soundness) and integrable predicate variables (for soundness of sampling/expectation operations)
- The extended CHC constraints are discharged by augmenting existing CHC solvers (e.g., based on CEGAR or predicate abstraction) with side conditions for admissibility and integrability
- Evaluated on concrete examples including random walks, Bayesian inference programs, and probabilistic recursive programs with continuous distributions and conditioning

## Notes


## Gap Filled

- Fills the critical gap between qualitative verification of higher-order programs (well-studied via refinement types + CHC) and quantitative verification of probabilistic programs (previously requiring specialized tools)
- The CPS encoding + refinement type approach avoids the need to build probabilistic verification tools from scratch, instead layering probability on top of existing non-probabilistic infrastructure
- Extends the CHC paradigm to a new domain (probabilistic programs) while preserving compatibility with existing solvers

## Connections

- Related papers:
  - [[Higher-Order Weakest Precondition Transformers via a CPS Transformation]] -- same intellectual lineage: CPS-based encoding of verification conditions for higher-order programs
  - [[Hyperproperty Verification as CHC Satisfiability]] -- another extension of CHC solving to handle richer property classes (hyperproperties vs. probabilistic properties here)
  - [[Automating Induction for Solving Horn Clauses - Springer Nature Link]] -- induction techniques for CHC that could strengthen the fixed-point reasoning needed here
  - [[Catamorphic Abstractions for Constrained Horn Clause Satisfiability]] -- CHC abstraction techniques potentially applicable to the extended CHC system proposed here
  - [[Type-based Sensitivity Analysis]] -- related type-theoretic approach to quantitative program properties
- Related to my research: Highly relevant -- this paper extends the CHC paradigm (central to Q's research) to probabilistic programs via refinement types. The admissible/integrable predicate variable extensions to CHC are a novel contribution to the CHC solving landscape. Connects type systems and CHC solving, two of Q's core research areas.

## Summary

