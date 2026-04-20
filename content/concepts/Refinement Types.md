---
tags: [research, concept, type-theory, verification, SMT]
---

# Refinement Types

## Definition

Refinement types enrich base types with logical predicates that constrain the set of values inhabiting the type. A refinement type $\{x : \tau \mid \phi(x)\}$ denotes values of type $\tau$ satisfying predicate $\phi$. Subtyping between refinement types reduces to logical implication, and type checking reduces to validity queries in the refinement logic (typically decided by SMT). Refinement types bridge the gap between lightweight type checking and heavyweight theorem proving.

## Intuition

A regular type like `int` says "this is an integer." A refinement type like `{x : int | x > 0}` says "this is a *positive* integer." The type checker ensures that every function expecting a positive integer actually receives one, by generating SMT queries at each call site. The beauty is that this is *modular*: each function has a type signature that serves as its contract, and checking is compositional. Liquid types automate this further by *inferring* the predicates from a set of qualifiers, so you don't even write them.

## Key Properties

- **Decidable checking**: Given type annotations, subtyping checks reduce to SMT queries — fully automatic
- **Inference (Liquid Types)**: Predicate abstraction over a finite set of qualifiers enables automatic refinement inference via [[Constrained Horn Clauses]]
- **Expressiveness**: Can encode array bounds checking, sortedness, data structure invariants, resource usage bounds
- **Modularity**: Function signatures serve as contracts; verification is compositional across module boundaries
- **Limitations**: Limited to the expressiveness of the refinement logic; higher-order reasoning requires careful encoding; termination checking is separate

## Variants & Extensions

- **Liquid Types**: Restrict predicates to conjunctions from a qualifier set; inference reduces to CHC solving (Rondon, Kawaguchi, Jhala)
- **Indexed types**: Dependent ML-style types indexed by terms; precursor to refinement types
- **Bounded refinement types**: Bound type variables with refinement predicates for higher-order polymorphism
- **Relational refinement types**: Combine with [[Relational Hoare Logic]] for 2-safety properties
- **Two-state refinement types**: Track pre/post state for stateful verification
- **Probabilistic refinement types**: Extend to reason about distributions

## Used In

- [[Constrained Horn Clauses]] — liquid type inference reduces to CHC satisfiability
- [[Spacer]] — used as backend solver for liquid type systems

## Related Concepts

- [[Weakest Precondition]] — refinement type checking generates verification conditions similar to WP
- [[Interpolation in Verification]] — interpolation can discover refinement predicates
- [[CEGAR]] — liquid type inference uses a form of abstraction refinement
- [[Relational Hoare Logic]] — relational refinement types combine both approaches
