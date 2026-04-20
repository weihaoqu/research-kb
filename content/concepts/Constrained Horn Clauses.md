---
tags: [research, concept, verification, logic, SMT]
---

# Constrained Horn Clauses

## Definition

Constrained Horn Clauses (CHCs) are a fragment of first-order logic where each clause has at most one positive (head) predicate and a conjunction of negative (body) predicates constrained by a formula from a background theory (e.g., linear arithmetic). A CHC system is satisfiable iff there exists an interpretation of the uninterpreted predicates that makes all clauses valid. CHCs serve as a *lingua franca* for software verification, reducing diverse verification problems to a uniform satisfiability problem.

## Intuition

Think of CHCs as "fill in the blanks" for program invariants. Each uninterpreted predicate is a blank representing an unknown invariant at a program point. The clauses encode the program's semantics: initiation (base case), consecution (inductive step), and safety (property check). A CHC solver's job is to find concrete formulas for each blank such that every clause holds — if it succeeds, the program is safe; if it finds no solution, it produces a counterexample.

## Key Properties

- **Expressiveness**: Can encode safety, liveness (with ranking functions), and relational properties (via product programs or extended CHC formats)
- **Decidability**: Undecidable in general (reduces to Turing machine halting); decidable for restricted theories/program classes
- **Modularity**: Verification conditions from different procedures compose naturally — each procedure's summary is just more clauses
- **Theory-agnostic**: The background theory can be swapped (LIA, LRA, arrays, bitvectors) without changing the framework
- **Limitations**: Standard CHCs struggle with existential quantification (need extensions like $\exists$-CHCs for liveness) and with hyperproperties (need multi-trace extensions)

## Variants & Extensions

- **Existential CHCs ($\exists$-CHCs)**: Allow existential quantifiers in clause bodies; needed for liveness and termination
- **Multi-trace CHCs**: Extend to reason about multiple program executions simultaneously for hyperproperties
- **Non-linear CHCs**: Allow multiple uninterpreted predicates in clause heads; used for concurrent programs
- **CHCs modulo algebraic data types**: Extend background theory to handle recursive data structures
- **Recursive CHCs**: Allow recursive predicate definitions for handling recursive programs naturally

## Used In

- [[Spacer]] — primary CHC solver based on IC3/PDR
- [[CEGAR]] — CHC solvers often use CEGAR internally
- [[IC3-PDR]] — algorithmic backbone of modern CHC solvers
- [[Weakest Precondition]] — WP-based VCGen produces CHCs as output

## Related Concepts

- [[Interpolation in Verification]] — interpolants used to generalize in CHC solving
- [[Refinement Types]] — liquid types reduce type inference to CHC solving
- [[Quantified Invariants]] — universally quantified CHCs for arrays
- [[k-safety Properties]] — multi-trace CHC extensions for k-safety
- [[pfwCSP]] — extends CHCs with predicate-unknown functions and well-foundedness constraints for richer verification targets
- [[PCSat]] — solver for pfwCSP, the extended CHC format
