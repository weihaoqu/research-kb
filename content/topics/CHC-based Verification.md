---
tags:
  - research
  - topic-moc
  - CHC
  - horn-clauses
  - verification
  - model-checking
---

# CHC-based Verification

## Overview

Constrained Horn Clauses (CHCs) have emerged as a powerful unifying intermediate representation for software verification, abstracting away the details of specific programming languages and verification methodologies. The key insight is elegant: a verification problem reduces to finding interpretations for unknown predicates such that all clauses are satisfied. This reduction subsumes classical approaches like predicate abstraction, CEGAR, and interpolation-based methods under a single logical framework, enabling solvers like Spacer, Eldarica, and Z3's CHC engine to serve as general-purpose verification backends.

The foundational strength of the CHC framework lies in its compositionality and extensibility. Standard safety verification maps naturally onto linear CHCs, but the community has progressively extended the framework to handle richer verification targets. Quantified invariants, hyperproperties, array reasoning, and heap analysis have all been encoded within the CHC paradigm, each extension revealing both the expressiveness of the framework and the solver challenges that arise when moving beyond propositional or linear arithmetic theories.

A critical tension runs through this literature: expressiveness versus decidability. Richer encodings (universally quantified clauses, catamorphic abstractions, array-to-scalar reductions) push CHC solvers into undecidable territory, requiring careful abstraction design. The most impactful work in this space develops abstractions that are both precise enough to verify real programs and structured enough to admit effective solving strategies. This is where the interplay between theory and engineering becomes most visible, and where Q's research program can make distinctive contributions.

## Key Research Questions

- **Scalability of quantified CHC solving**: Current solvers struggle with universally quantified Horn clauses. How can we design solving strategies that handle quantifier alternation without blowing up?
- **Abstraction selection for domain-specific CHC encodings**: When encoding arrays, heaps, or hyperproperties as CHCs, which abstraction gives the best precision/cost tradeoff? Can we learn this automatically?
- **Completeness of CHC reductions**: When we reduce a verification problem to CHC satisfiability, what do we lose? Are there classes of programs where the reduction is complete?
- **Integration of induction principles**: Horn clause solving fundamentally requires discovering inductive invariants. How do different induction strategies (structural, well-founded, cyclic) interact with CHC solving?
- **CHC for liveness and termination**: The framework is most natural for safety. Extending to liveness requires ranking functions or fairness constraints that don't map cleanly to standard CHC.

## Paper Landscape

The landscape organizes around a core framework and several extension directions.

**Core CHC solving infrastructure** is addressed by [[Inductive Approach to Spacer]], which details the architecture of the Spacer solver and its property-directed approach to CHC satisfiability. This provides the algorithmic foundation that most other papers in this MOC build upon or target as their backend.

**Induction and invariant discovery** form a major thread. [[Automating Induction for Solving Horn Clauses]] tackles the fundamental challenge of automatically discovering inductive invariants within the CHC framework, while [[Catamorphic Abstractions for CHC Satisfiability]] introduces a structured approach to abstraction based on catamorphisms (folds over algebraic data types), providing a principled way to handle recursive data structures.

**Quantifier handling** is addressed directly by [[On Solving Universally Quantified Horn Clauses]], which confronts the solver-level challenges that arise when CHCs contain universal quantifiers, a necessity for array and heap verification. This connects tightly to the array verification thread.

**Domain-specific encodings** extend CHCs to new verification targets. [[An encoding of array verification problems into array-free Horn clauses]] and [[Data-driven Verification of Procedural Programs with Integer Arrays]] both tackle the array verification problem but from different angles: the former through syntactic transformation, the latter through data-driven invariant inference. [[Finding Universally Quantified Heap Invariants by Horn Clause Transformations]] extends the transformation approach to heap-allocated data, showing that the CHC framework can absorb heap reasoning through clause-level transformations rather than solver-level extensions.

**Hyperproperties** represent the most ambitious extension. [[Hyperproperty Verification as CHC Satisfiability]] shows that k-safety hyperproperties can be encoded as CHC problems, unifying hyperproperty verification with the standard CHC pipeline. This paper sits at the intersection of this MOC and the [[Hyperproperty Verification]] MOC.

## Technical Evolution

```
Early IC3/PDR (Bradley 2011)
    |
    v
CHC as verification IR (Grebenshchikov et al. 2012)
    |
    +---> Spacer solver architecture
    |     [[Inductive Approach to Spacer]]
    |
    +---> Induction automation
    |     [[Automating Induction for Solving Horn Clauses]]
    |
    +---> Abstraction theory
    |     [[Catamorphic Abstractions for CHC Satisfiability]]
    |
    +---> Quantified extensions
    |     [[On Solving Universally Quantified Horn Clauses]]
    |         |
    |         +---> Array encodings
    |         |     [[An encoding of array verification problems into array-free Horn clauses]]
    |         |     [[Data-driven Verification of Procedural Programs with Integer Arrays]]
    |         |
    |         +---> Heap encodings
    |               [[Finding Universally Quantified Heap Invariants by Horn Clause Transformations]]
    |
    +---> Hyperproperty encodings
          [[Hyperproperty Verification as CHC Satisfiability]]
```

The evolution follows a clear pattern: establish the CHC framework as a verification IR, build effective solvers (Spacer), then systematically extend the framework to handle richer verification targets. Each extension requires both theoretical work (encoding correctness) and practical work (making solvers handle the new clause forms).

## Your Research Angle

Q's work extends the CHC framework via [[pfwCSP]], a constraint language that generalizes CHCs with predicate-unknown functions and well-foundedness constraints. The solver [[PCSat]] handles pfwCSP using a CEGIS-based approach. This enables richer verification targets — including relational array properties — within a CHC-compatible pipeline. The [[Relational Cell Morphing]] project encodes relational array verification as pfwCSP problems, which PCSat then solves.

## Open Problems & Future Directions

1. **CHC modulo theories beyond LIA/LRA**: Arrays and heaps have been partially addressed, but strings, floating point, and bitvectors remain challenging targets for CHC encodings.
2. **Parallel and distributed CHC solving**: Current solvers are largely sequential. The clause structure of CHC problems suggests opportunities for parallelism that remain unexploited.
3. **CHC for concurrent programs**: Thread interleaving creates an explosion in the CHC encoding. Partial-order reduction and modular reasoning at the CHC level are open problems.
4. **Learning-guided CHC solving**: Can ML techniques predict good abstractions, lemma shapes, or proof strategies for CHC problems? Early work on data-driven invariant inference points in this direction.
5. **Certified CHC solving**: Producing machine-checkable certificates from CHC solver runs would bridge the gap between automated verification and proof assistants.
6. **Tight integration with type systems**: Type-directed CHC generation could produce more structured clause sets that are easier to solve, connecting Q's type-system expertise to solver performance.
