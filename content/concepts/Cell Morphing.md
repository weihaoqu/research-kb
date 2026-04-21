---
tags: [research, concept, abstraction, arrays, verification]
---

# Cell Morphing

## Definition

Cell morphing is an abstraction technique that transforms array-manipulating programs into scalar programs by replacing array accesses with scalar variables, guided by the property being verified. It "morphs" each relevant array cell into a standalone scalar variable, enabling existing scalar-reasoning tools (e.g., CHC solvers) to verify array programs without native array theory support.

## Intuition

Imagine you have a program that initializes every element of an array to zero. Instead of reasoning about the entire array, cell morphing picks out the cells that matter for the property (say, an arbitrary index `i`) and tracks them as plain integer variables. The array `a[i]` becomes just a variable `a_i`. The loop body gets duplicated for the "interesting" index vs. "other" indices. Now your verifier only needs to find scalar invariants — a much easier problem.

## Key Properties

- **Soundness**: The scalar abstraction overapproximates the array program — if the scalar version is safe, so is the original
- **Completeness**: Not complete in general; the abstraction may lose precision, especially for properties requiring correlations between multiple array positions
- **Composability**: Can be combined with [[CEGAR]] — if the abstraction is too coarse, refine by tracking more cells
- **Solver independence**: Works as a preprocessing step; any downstream verifier can be used on the resulting scalar program
- **Limitations**: Struggles with properties that require reasoning about unbounded numbers of correlated array positions

## Variants & Extensions

- **Multi-cell morphing**: Track multiple distinguished indices simultaneously for relational array properties
- **Parametric cell morphing**: Let the number of tracked cells be guided by counterexample analysis
- **Cell morphing + quantified invariants**: Combine with [[Quantified Invariants]] for properties that need both scalar and quantified reasoning

## Used In

- [[Constrained Horn Clauses]] — cell-morphed programs produce standard (non-array) CHCs
- [[Spacer]] — can solve CHCs produced after cell morphing
- [[Relational Cell Morphing]] — extends cell morphing to relational (multi-program) settings for verifying hyperproperties of array programs
- [[Cell re-selection]] — dynamic cell selection mechanism that refines which cells to track during morphing
- [[HIT-MISS dichotomy]] — structural split in the encoding: HIT cases (index match) vs MISS cases (index mismatch)

## Related Concepts

- [[Quantified Invariants]] — alternative approach: keep arrays but find quantified invariants
- [[CEGAR]] — cell morphing can be embedded in a CEGAR loop for precision refinement
- [[Catamorphisms]] — another abstraction from structured data to scalars
