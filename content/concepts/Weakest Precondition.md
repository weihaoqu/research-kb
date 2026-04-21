---
tags: [research, concept, verification, semantics, logic]
---

# Weakest Precondition

## Definition

The weakest precondition $\text{wp}(S, Q)$ of a statement $S$ with respect to postcondition $Q$ is the *largest* (weakest) set of initial states from which execution of $S$ is guaranteed to terminate in a state satisfying $Q$. Introduced by Dijkstra (1975) as a predicate transformer semantics, WP provides a systematic, compositional method for generating verification conditions: to prove $\{P\}\ S\ \{Q\}$, show $P \Rightarrow \text{wp}(S, Q)$.

## Intuition

WP works backward from what you want to what you need. If your postcondition is "x > 0" and your statement is "x := x + 1", then WP gives you "x > -1" — the weakest thing you need to assume beforehand. For a sequence of statements, you chain WP backward through each one. At the end, you get a formula over the initial variables: if the precondition implies this formula, the program is correct. The "weakest" part matters — any stronger precondition also works, but WP captures exactly the states that suffice, nothing more.

## Key Properties

- **Compositionality**: $\text{wp}(S_1; S_2, Q) = \text{wp}(S_1, \text{wp}(S_2, Q))$ — sequential composition chains naturally
- **Exact**: WP computes the *precise* set of valid initial states (unlike over-approximate methods)
- **Conjunctive**: $\text{wp}(S, Q_1 \wedge Q_2) = \text{wp}(S, Q_1) \wedge \text{wp}(S, Q_2)$
- **Loop handling**: Requires loop invariants (not computed by WP itself); loops are the bottleneck
- **Limitations**: For loops/recursion, WP needs externally supplied invariants; WP of a loop is infinitary without them; computing WP for concurrent programs is intractable

## Variants & Extensions

- **Weakest liberal precondition (wlp)**: Like WP but does not require termination — partial correctness
- **Quantitative WP**: Maps postconditions to expected values over program distributions; foundation of probabilistic program verification
- **Incorrectness logic**: Dual — "strongest postcondition of reachable errors"; under-approximate reasoning for bug finding
- **WP for probabilistic programs**: Transforms expectations rather than predicates (Kozen, McIver & Morgan)

## Used In

- [[Constrained Horn Clauses]] — WP-based VCGen produces CHCs as output
- [[Refinement Types]] — type checking generates WP-style verification conditions
- [[Interpolation in Verification]] — WP provides the formula decomposition for interpolation

## Related Concepts

- [[CEGAR]] — WP provides the VCs that CEGAR-based tools check and refine
- [[IC3-PDR]] — IC3's blocking step approximates backward WP computation
- [[Relational Hoare Logic]] — can be given a relational WP semantics
- [[Prophecy Variables]] — WP naturally handles backward reasoning; prophecy enables forward alternatives
