---
tags: [research, concept, verification, tool, CHC-solver]
---

# Spacer

## Definition

Spacer is a CHC (Constrained Horn Clauses) solver integrated into the Z3 SMT solver framework. It implements a generalization of the [[IC3-PDR]] algorithm lifted from hardware model checking (propositional/SAT) to software verification (first-order/SMT). Spacer incrementally computes procedure summaries as solutions to CHC systems, supporting theories including linear arithmetic, arrays, algebraic data types, and (limited) quantifiers. It is one of the most competitive CHC solvers and serves as the verification backend for several program analysis tools.

## Intuition

Think of Spacer as IC3/PDR that speaks SMT instead of SAT. Where hardware IC3 manipulates Boolean cubes to block bad states, Spacer manipulates SMT formulas. Given a program encoded as CHCs, Spacer tries to find an interpretation for each uninterpreted predicate (= procedure summary or loop invariant) that makes all clauses valid. It does this by: (1) checking if the property can be violated, (2) blocking predecessors of bad states with learned lemmas (formulas), (3) propagating lemmas forward across frames, and (4) converging when consecutive frames coincide.

## Key Properties

- **Theory-aware**: Leverages Z3's theory solvers for arithmetic, arrays, bitvectors, and combinations
- **Procedure summaries**: Handles interprocedural verification by computing and reusing function summaries
- **Underapproximate-overapproximate duality**: Maintains both under-approximations (reachable states) and over-approximations (frame clauses) to guide search
- **Quantified invariants**: Limited support for [[Quantified Invariants]] via model-based quantifier instantiation (MBQI)
- **Competitive performance**: Consistently strong in CHC-COMP (CHC solver competition)
- **Limitations**: May diverge on programs requiring complex quantified invariants or nonlinear arithmetic; performance sensitive to encoding choices

## Variants & Extensions

- **Spacer with global guidance**: Use global properties of the CHC system to direct local decisions
- **Spacer + machine learning**: ML-guided lemma generalization and predicate selection
- **FreqHorn**: Extension that combines Spacer with syntax-guided synthesis for invariant templates
- **Spacer for multi-trace CHCs**: Extensions for [[k-safety Properties]] via multi-trace CHC encodings

## Used In

- [[Constrained Horn Clauses]] — Spacer is the primary CHC solver
- [[IC3-PDR]] — Spacer implements the SMT-lifted version
- [[Refinement Types]] — backend solver for liquid type inference tools

## Related Concepts

- [[CEGAR]] — Spacer uses CEGAR-like refinement internally
- [[Interpolation in Verification]] — some Spacer variants use interpolation for generalization
- [[Quantified Invariants]] — Spacer's frontier: discovering quantified solutions
- [[Cell Morphing]] — preprocessing that simplifies programs before Spacer solves them
