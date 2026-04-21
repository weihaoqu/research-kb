---
tags: [research, concept, verification, invariants, arrays]
---

# Quantified Invariants

## Definition

Quantified invariants are loop invariants containing universal (and sometimes existential) quantifiers, typically of the form $\forall i.\ 0 \leq i < n \Rightarrow P(a[i])$. They are essential for verifying programs that manipulate arrays and data structures, where the number of elements is unbounded and per-element properties must hold. Discovering quantified invariants automatically is significantly harder than finding quantifier-free ones, as the search space includes the quantifier structure, index expressions, and array element relationships.

## Intuition

When you initialize an array in a loop — say, setting every element to zero — the loop invariant must say "every element I've touched so far is zero." That's a universally quantified statement: $\forall i.\ 0 \leq i < j \Rightarrow a[i] = 0$, where $j$ is the loop counter. Without the quantifier, you can only talk about specific indices. Quantified invariants let you make claims about *all* elements (or all elements in a range), which is exactly what you need for array programs. The challenge is that automated tools must *synthesize* both the quantifier structure and the body.

## Key Properties

- **Expressiveness**: Can express sortedness, partitioning, permutation properties, and other array-wide invariants
- **Undecidability**: Inference of quantified invariants is undecidable in general
- **Array theory interaction**: Quantified invariants interact with the theory of arrays (select/store axioms), requiring specialized reasoning
- **Instantiation strategies**: Solvers often handle quantifiers via E-matching, MBQI (model-based quantifier instantiation), or finite instantiation guided by counterexamples
- **Limitations**: Nested quantifiers ($\forall i. \forall j.$) and alternating quantifiers ($\forall i. \exists j.$) are progressively harder; most tools handle only simple $\forall$ patterns

## Variants & Extensions

- **Quantified data automata**: Represent quantified invariants as automata over data words; enables decidable reasoning for certain classes
- **Property-directed quantified invariant inference**: Extend [[IC3-PDR]] with quantifier instantiation
- **Template-based inference**: Fix the quantifier structure, solve for the body using constraint solving
- **Quantified interpolation**: Use [[Interpolation in Verification]] with quantified formulas to discover invariants

## Used In

- [[Constrained Horn Clauses]] — quantified CHCs for array programs
- [[Spacer]] — supports quantified invariant discovery via MBQI
- [[IC3-PDR]] — extended with quantifier handling for array programs

## Related Concepts

- [[Cell Morphing]] — alternative approach: abstract arrays to scalars, avoiding quantifiers entirely
- [[Catamorphisms]] — abstract data structures to scalar summaries, avoiding quantifiers
- [[Interpolation in Verification]] — quantified interpolation for invariant discovery
- [[CEGAR]] — refinement can guide quantifier instantiation
