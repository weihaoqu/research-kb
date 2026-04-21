---
tags: [research, concept, verification, hyperproperties, security]
---

# Self-Composition

## Definition

Self-composition is a verification technique that reduces relational (multi-execution) properties to standard single-execution safety properties by composing a program with a renamed copy of itself. To verify a 2-safety property like noninterference, you sequentially compose program $P$ with a copy $P'$ (using renamed variables), then prove a standard safety assertion over the composed program $P;P'$. This lets existing single-program verifiers handle relational properties without modification.

## Intuition

You want to prove "any two runs with the same public input produce the same public output." Instead of building a special two-execution verifier, just run the program twice — literally paste a renamed copy after the original. Now you have one program with variables $(x, y, \ldots)$ from the first run and $(x', y', \ldots)$ from the second. Assert at the end: "if public inputs matched, public outputs match." Standard Hoare logic handles the rest. You've turned a 2-trace problem into a 1-trace problem through a syntactic trick.

## Key Properties

- **Soundness & completeness**: For deterministic programs, self-composition is both sound and complete for 2-safety
- **Tool reuse**: Any off-the-shelf safety verifier can be used — no specialized relational reasoning needed
- **Scalability challenge**: The composed program is ~2x the size, and crucially, relational invariants linking $(x, x')$ must be discovered, which is often harder than finding invariants of either copy alone
- **Generalizes to k**: For k-safety, compose k copies — but complexity grows linearly in k
- **Limitations**: Nondeterministic programs require [[Prophecy Variables]] or product constructions to achieve completeness; naive composition over-approximates nondeterministic choice

## Variants & Extensions

- **Product programs**: More sophisticated than sequential composition — interleave statements from both copies to preserve relational structure and enable better invariant discovery
- **Cartesian Hoare Logic**: Generalize to k copies with shared loop structure
- **Lazy self-composition**: Only duplicate the parts of the program that differ in the two executions
- **Conditional self-composition**: Add early termination when the two executions provably agree

## Used In

- [[k-safety Properties]] — self-composition is the standard reduction from k-safety to safety
- [[Constrained Horn Clauses]] — self-composed programs produce CHCs amenable to standard solvers
- [[Differential Privacy]] — compose two adjacent-database executions to verify DP bounds

## Related Concepts

- [[Relational Hoare Logic]] — a native logic for relational properties (avoids composition overhead)
- [[Hyperproperties]] — self-composition targets the k-safety subclass
- [[Prophecy Variables]] — needed for completeness under nondeterminism
- [[Program Robustness]] — self-composition with quantitative assertions for robustness
