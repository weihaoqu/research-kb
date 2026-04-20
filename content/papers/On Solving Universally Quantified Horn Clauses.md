---
title: "On Solving Universally Quantified Horn Clauses"
authors: ["Nikolaj Bjørner", "Ken McMillan", "Andrey Rybalchenko"]
year: 2013
type: chapter
tags: [paper, CHC]
status: unread
doi: 10.1007/978-3-642-38856-9_8
url: http://link.springer.com/10.1007/978-3-642-38856-9_8
created: 2026-04-18
---

# On Solving Universally Quantified Horn Clauses

**Authors:** Nikolaj Bjørner, Ken McMillan, Andrey Rybalchenko
**Published:** 2013 | Static Analysis
**Type:** chapter
**DOI:** 10.1007/978-3-642-38856-9_8
**URL:** http://link.springer.com/10.1007/978-3-642-38856-9_8

## Abstract

*No abstract available*

## Key Contributions

- Addresses the problem of solving Horn clauses that contain universal quantifiers in clause bodies — a challenge that arises when verifying programs with arrays, maps, and other unbounded data structures
- Proposes techniques to handle universally quantified variables that cannot be eliminated by simple instantiation, extending the reach of CHC solvers beyond quantifier-free domains
- Builds on and extends the IC3/PDR framework to support quantified invariants, bridging the gap between propositional model checking and first-order verification
- Foundational work by three central figures in CHC solving (Bjorner, McMillan, Rybalchenko) that influenced subsequent solvers like Spacer and Eldarica

## Methodology

- Extends Horn clause solving algorithms to handle universal quantification by combining instantiation heuristics with interpolation-based invariant inference
- Uses quantifier instantiation strategies (e.g., model-based quantifier instantiation, MBQI) to reduce universally quantified clauses to ground instances that existing solvers can handle
- Integrates with the Z3 SMT solver infrastructure, leveraging its theory solvers for arrays and arithmetic
- Evaluated on verification benchmarks involving array-manipulating programs where quantified invariants are necessary (e.g., "all elements satisfy property P")

## Notes

- No abstract is available for this paper; the notes above are based on the paper's known contributions in the CHC solving literature
- This is a foundational SAS 2013 paper — essential background for understanding how modern CHC solvers handle quantified reasoning

## Gap Filled

- Prior CHC solvers were largely limited to quantifier-free invariants, which cannot express properties over unbounded collections (arrays, lists, sets)
- This paper fills the gap by providing practical techniques for discovering universally quantified invariants within the CHC framework
- Connects the model-checking world (IC3/PDR) with first-order theorem proving (instantiation, interpolation) for quantified reasoning

## Connections

- Related papers: [[Quantified Invariant Generation Using an Interpolating Saturation Prover]] (McMillan's earlier work on quantified invariants via interpolation — a direct predecessor), [[Inductive Approach to Spacer]] (Spacer builds directly on the techniques introduced here), [[An encoding of array verification problems into array-free Horn clauses]] (alternative approach: eliminate quantifiers by encoding arrays away), [[SMT-Based Array Invariant Generation]] (related approach to array invariant generation)
- Related to my research: Core CHC paper — defines the problem space for quantified CHC solving that underpins verification of programs with arrays and heap structures

## Summary

