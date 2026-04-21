---
title: "Cell Morphing: From Array Programs to Array-Free Horn Clauses"
authors: ["David Monniaux", "Laure Gonnord"]
year: 2016
type: chapter
tags: [paper, CHC, arrays]
status: unread
doi: 10.1007/978-3-662-53413-7_18
url: http://link.springer.com/10.1007/978-3-662-53413-7_18
created: 2026-04-18
---

# Cell Morphing: From Array Programs to Array-Free Horn Clauses

**Authors:** David Monniaux, Laure Gonnord
**Published:** 2016 | Static Analysis
**Type:** chapter
**DOI:** 10.1007/978-3-662-53413-7_18
**URL:** http://link.springer.com/10.1007/978-3-662-53413-7_18

## Abstract

Automatically verifying safety properties of programs is hard. Many approaches exist for verifying programs operating on Boolean and integer values (e.g. abstract interpretation, counterexampleguided abstraction reﬁnement using interpolants), but transposing them to array properties has been fraught with diﬃculties. Our work addresses that issue with a powerful and ﬂexible abstraction, parametric both in precision and in the back-end analysis used.

## Key Contributions

- Introduces "cell morphing," a parametric abstraction that transforms array programs into array-free Horn clauses, enabling verification by standard scalar CHC solvers
- The abstraction is parametric in two dimensions: the number of distinguished array cells tracked (precision parameter) and the back-end analysis used (solver-agnostic)
- Achieves soundness and, under certain conditions, completeness — the array-free CHCs are satisfiable if and only if the original array program is safe (relative to the chosen abstraction granularity)
- Demonstrates that many existing array abstractions (e.g., tracking specific indices, partitioning arrays into segments) can be viewed as instances of the cell morphing framework
- Provides a practical path for leveraging mature scalar verification tools (abstract interpretation, CEGAR with interpolants) for array program verification without modifying the tools themselves

## Methodology

- Selects a fixed number of "distinguished" array cells and abstracts all other cells into summary values, transforming array reads/writes into scalar operations over the distinguished cells
- Encodes the abstracted program as a set of Horn clauses over integer variables (no array theory), which can be fed to any CHC solver
- Parameterizes the abstraction so that increasing the number of distinguished cells increases precision, providing a refinement hierarchy
- Evaluates on standard array verification benchmarks, comparing against native array-reasoning tools
- The approach is implemented as a source-to-source transformation, making it composable with different back-end solvers and analysis techniques

## Notes


## Gap Filled

- Prior array verification techniques required solvers to natively support array theories (quantified invariants, array decision procedures); cell morphing decouples the array reasoning from the solver
- Unifies several ad-hoc array abstraction techniques under a single parametric framework, showing they are special cases of cell morphing
- Fills the practical gap of making array verification accessible to the large ecosystem of scalar CHC solvers

## Connections

- Related papers: [[An encoding of array verification problems into array-free Horn clauses]], [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]], [[Counterexample-Guided Prophecy for Model Checking Modulo the Theory of Arrays]], [[SMT-Based Array Invariant Generation]], [[Data-driven Verification of Procedural Programs with Integer Arrays]], [[Verifying Array Manipulating Programs with Full-Program Induction]]
- Related to my research: Directly relevant to CHC-based program verification — demonstrates how domain-specific abstractions (arrays) can be reduced to core CHC solving, connecting to your research on program analysis and formal verification

## Summary

