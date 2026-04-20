---
tags: [research, concept, verification, logic, invariant-generation]
---

# Interpolation in Verification

## Definition

Craig interpolation, applied to verification, is a technique for extracting program invariants from proofs of infeasibility. Given an unsatisfiable formula $A \wedge B$ (where $A$ encodes a path prefix and $B$ encodes a suffix leading to an error), a Craig interpolant $I$ satisfies: $A \Rightarrow I$, $I \wedge B$ is unsatisfiable, and $I$ uses only symbols common to $A$ and $B$. The interpolant $I$ serves as an over-approximation of reachable states — a candidate invariant that separates reachable states from error states.

## Intuition

Suppose you have a spurious counterexample — a path that the model checker thinks reaches an error but is actually infeasible. The SMT solver gives you a proof that this path is impossible. Interpolation *extracts from that proof* a formula that explains *why* the path is impossible at each cut point. These formulas are exactly the invariants you need to refine your abstraction. It's like asking "what did you learn from this failed path?" and getting invariants as the answer.

## Key Properties

- **Automatic invariant generation**: No user-provided templates needed — invariants emerge from infeasibility proofs
- **Theory support**: Available for linear arithmetic (LIA, LRA), uninterpreted functions, arrays (with restrictions), and combinations via Nelson-Oppen
- **Proof-sensitive**: Different proofs of the same unsatisfiable formula yield different interpolants; proof strategy affects quality
- **Symbiosis with CEGAR**: Interpolation provides the refinement step in [[CEGAR]] — each spurious counterexample yields new predicates
- **Limitations**: Not all theories admit interpolation (e.g., nonlinear integer arithmetic does not); interpolant quality varies; may not converge

## Variants & Extensions

- **Sequence interpolation**: Produce interpolants at every cut point along a path simultaneously
- **Tree interpolation**: Generalize to tree-structured formulas for programs with branching
- **Interpolation-based model checking (McMillan)**: Use interpolation as the primary invariant discovery mechanism, not just refinement
- **Property-directed interpolation**: Combine with [[IC3-PDR]] for targeted interpolant computation
- **Quantified interpolation**: Produce universally quantified interpolants for array-manipulating programs

## Used In

- [[CEGAR]] — interpolation provides the predicate refinement step
- [[IC3-PDR]] — some IC3 variants use interpolation for generalization
- [[Constrained Horn Clauses]] — interpolation-based CHC solvers (e.g., UFO, Whale)

## Related Concepts

- [[Weakest Precondition]] — WP computes exact preconditions; interpolation computes over-approximate ones
- [[Quantified Invariants]] — quantified interpolation for discovering array invariants
- [[Refinement Types]] — interpolants can serve as refinement predicates
