---
tags: [research, concept, abstraction, functional-programming, verification]
---

# Catamorphisms

## Definition

A catamorphism is the unique homomorphism from an initial algebra to any other algebra — concretely, it is the *fold* operation over an algebraic data type. For lists, it is `foldr`; for trees, it is a bottom-up recursive traversal that replaces each constructor with a function. In verification, catamorphisms serve as principled abstractions that collapse recursive data structures into scalar summaries (e.g., length, sum, sorted-ness) while preserving compositional reasoning.

## Intuition

Every algebraic data type (list, tree, AST) is built from constructors. A catamorphism replaces each constructor with a user-chosen function, collapsing the structure into a single value. For a list `[1,2,3]` = `Cons(1, Cons(2, Cons(3, Nil)))`, the catamorphism `foldr(f, z)` replaces `Cons` with `f` and `Nil` with `z`. If `f = (+)` and `z = 0`, you get the sum. For verification, this is powerful: instead of tracking the full data structure, track the catamorphism (the sum, the length, the minimum) — a scalar that captures exactly the property you care about.

## Key Properties

- **Uniqueness**: For each algebra, there is exactly one catamorphism — this is the universal property of initial algebras
- **Compositionality**: Catamorphisms compose — a catamorphism applied to a structure built by an anamorphism yields a hylomorphism (deforestation)
- **Fusion law**: $h \circ \text{cata}(\phi) = \text{cata}(\psi)$ when $h$ commutes with the algebra; enables optimization and abstraction refinement
- **Abstractions for verification**: Catamorphic abstractions are sound for properties expressible in terms of the fold — e.g., length abstraction is sound for bounds checking
- **Limitations**: Not all useful properties are catamorphic (e.g., "the list is a palindrome" is not a simple fold); higher-order catamorphisms or paramorphisms may be needed

## Variants & Extensions

- **Paramorphisms**: Like catamorphisms but each step also has access to the original substructure (not just the recursive result)
- **Anamorphisms**: Dual — unfolds that *build* structures; together with catamorphisms form hylomorphisms
- **Mutumorphisms**: Mutual recursion between two folds
- **Catamorphic abstraction for CHCs**: Replace data structure constraints with catamorphic summaries in [[Constrained Horn Clauses]]

## Used In

- [[Constrained Horn Clauses]] — catamorphic abstractions simplify CHCs over algebraic data types
- [[Cell Morphing]] — related abstraction: arrays to scalars, catamorphisms: recursive structures to scalars

## Related Concepts

- [[Cell Morphing]] — analogous abstraction technique for arrays
- [[Quantified Invariants]] — alternative approach: keep the structure, quantify over elements
- [[Refinement Types]] — refinement types over data types often track catamorphic measures (e.g., list length)
- [[CEGAR]] — catamorphic abstractions can be refined in a CEGAR loop
