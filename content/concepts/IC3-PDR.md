---
tags: [research, concept, verification, model-checking, algorithm]
---

# IC3-PDR

## Definition

IC3 (Incremental Construction of Inductive Clauses from Counterexamples) / PDR (Property-Directed Reachability) is a SAT/SMT-based model checking algorithm that incrementally constructs an inductive invariant by maintaining a sequence of clause sets (frames) $F_0, F_1, \ldots, F_N$ that over-approximate reachable states at each step bound. It strengthens frames by blocking predecessors of bad states, propagates learned clauses forward, and terminates when two consecutive frames coincide (proving safety) or a concrete counterexample trace is found.

## Intuition

Imagine building a proof of safety layer by layer. Frame $F_i$ represents "states reachable in at most $i$ steps." You start by checking if the property holds in $F_0$ (initial states). When you find a state in some frame that could reach a bad state, you block it by learning a clause — a lemma saying "states like this can't be here." You push these lemmas forward to later frames when possible. If frame $F_i$ and $F_{i+1}$ become identical, you've found an inductive invariant. The beauty is that you never unroll the transition relation — you work with single steps and let the clauses accumulate.

## Key Properties

- **Incremental**: Learns clauses on-demand, guided by counterexample-to-induction (CTI) queries
- **Property-directed**: Only discovers invariant facts relevant to the property being checked — no wasted work on irrelevant state space
- **No unrolling**: Unlike BMC, operates on single transition steps; avoids the depth-bound problem
- **Convergence**: Guaranteed to terminate for finite-state systems; for infinite-state (via SMT), termination is not guaranteed but works well in practice
- **Generalization**: Learned clauses are generalized (minimized) to block as many states as possible, accelerating convergence
- **Limitations**: Performance depends heavily on generalization heuristics; can struggle with deep counterexamples requiring many frames

## Variants & Extensions

- **IC3 with interpolation**: Use [[Interpolation in Verification]] for clause generalization instead of syntactic minimization
- **IC3 for software (Spacer)**: Lift from hardware (SAT) to software (SMT) with support for procedures, arrays, and quantifiers — see [[Spacer]]
- **IC3 with implicit abstraction**: Combine with predicate abstraction for additional generalization
- **Dual IC3**: Work backward from the property rather than forward from initial states
- **IC3 for liveness**: Extend with ranking functions and fairness constraints

## Used In

- [[Spacer]] — IC3/PDR adapted for CHC solving over SMT theories
- [[Constrained Horn Clauses]] — IC3/PDR is the dominant algorithmic approach for CHC solvers
- [[CEGAR]] — IC3 subsumes some CEGAR functionality; some hybrid approaches exist

## Related Concepts

- [[Interpolation in Verification]] — alternative/complementary invariant generation technique
- [[Weakest Precondition]] — IC3's blocking step computes a form of approximate precondition
- [[Quantified Invariants]] — extending IC3 to discover quantified invariants is an active research area
