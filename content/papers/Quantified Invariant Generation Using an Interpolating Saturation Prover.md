---
title: "Quantified Invariant Generation Using an Interpolating Saturation Prover"
authors: ["K. L. McMillan"]
year: 2008
type: chapter
tags: [paper, program-analysis]
status: unread
doi: 10.1007/978-3-540-78800-3_31
url: http://link.springer.com/10.1007/978-3-540-78800-3_31
created: 2026-04-18
---

# Quantified Invariant Generation Using an Interpolating Saturation Prover

**Authors:** K. L. McMillan
**Published:** 2008 | Tools and Algorithms for the Construction and Analysis of Systems
**Type:** chapter
**DOI:** 10.1007/978-3-540-78800-3_31
**URL:** http://link.springer.com/10.1007/978-3-540-78800-3_31

## Abstract

Interpolating provers have a variety of applications in veriﬁcation, including invariant generation and abstraction reﬁnement. Here, we extended these methods to produce universally quantiﬁed interpolants and invariants, allowing the veriﬁcation of programs manipulating arrays and heap data structures. We show how a paramodulation-based saturation prover, such as SPASS, can be modiﬁed in a simple way to produce a ﬁrst-order interpolating prover that is complete for universally quantiﬁed interpolants. Using a partial axiomatization of the theory of arrays with transitive closure, we show that the method can verify properties of simple programs manipulating arrays and linked lists.

## Key Contributions

- Extends interpolation-based verification to produce universally quantified interpolants, enabling automatic verification of programs that manipulate arrays and heap-allocated data structures
- Shows how a paramodulation-based saturation prover (SPASS) can be modified in a simple way to produce first-order interpolants, achieving completeness for the class of universally quantified interpolants
- Demonstrates that the combination of saturation-based theorem proving with interpolation yields a practical method for generating quantified loop invariants — a notoriously difficult problem
- Verifies properties of programs manipulating arrays and linked lists using a partial axiomatization of the theory of arrays with transitive closure

## Methodology

- Modifies the SPASS saturation prover to track proof structure in a way that enables extraction of Craig interpolants from refutation proofs
- Uses paramodulation (equality reasoning) as the core inference mechanism, which naturally handles the theory of arrays and pointer equality
- Employs a partial axiomatization of arrays with transitive closure to model linked list reachability — a pragmatic choice balancing expressiveness and decidability
- Integrates with a CEGAR (counterexample-guided abstraction refinement) loop: failed verification attempts produce spurious counterexamples whose refutations yield quantified interpolants as refined invariants

## Notes

- This is a seminal TACAS 2008 paper by McMillan — one of the first to show that quantified invariants can be generated automatically via interpolation, opening up verification of array/heap programs
- The approach is complementary to CHC solving: interpolants generated here can serve as candidate solutions for universally quantified CHC constraints

## Gap Filled

- Prior interpolation-based methods (McMillan's own earlier work) were limited to quantifier-free interpolants, which cannot express properties like "all array elements are positive"
- Fills the gap between propositional/ground interpolation (sufficient for finite-state or scalar programs) and the first-order reasoning needed for unbounded data structures
- Provides the missing link between saturation-based theorem proving and software model checking, showing these communities' techniques are synergistic

## Connections

- Related papers: [[On Solving Universally Quantified Horn Clauses]] (extends this work's ideas to the CHC framework — McMillan is an author on both), [[SMT-Based Array Invariant Generation]] (alternative approach to array invariant generation using SMT rather than saturation provers), [[Data-driven Verification of Procedural Programs with Integer Arrays]] (data-driven invariant generation for arrays), [[Verifying Array Manipulating Programs with Full-Program Induction]] (array verification via induction — a complementary technique)
- Related to my research: Foundational for quantified CHC solving — the interpolation techniques here are precursors to the quantified invariant inference used in modern CHC solvers like Spacer and Eldarica

## Summary

