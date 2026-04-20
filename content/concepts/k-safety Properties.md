---
tags: [research, concept, hyperproperties, verification, security]
---

# k-safety Properties

## Definition

A k-safety property is a hyperproperty that relates *k* execution traces of a program (or k programs) using only universal quantification over trace tuples. Formally, a property $H$ is k-safety if violations can always be witnessed by a finite set of *k* finite trace prefixes. Standard safety properties are 1-safety; noninterference and program equivalence are 2-safety; associativity of floating-point operations is 3-safety.

## Intuition

A regular safety property says "nothing bad happens in *one* run." A k-safety property says "nothing bad happens when you look at *k* runs together." For example, noninterference says: take *any two* runs that start with the same public inputs (but different secrets) — they must produce the same public outputs. You can't state this by looking at one run alone; you need to compare pairs. The key simplification over general hyperproperties is that k-safety only uses "for all" — no "there exists" quantification over traces.

## Key Properties

- **Reducible to safety**: k-safety properties can be reduced to standard safety verification via [[Self-Composition]] or product programs
- **Finite witnessability**: Every violation is witnessed by k finite trace prefixes — this is what makes them "safety" (as opposed to liveness)
- **Closure under conjunction**: The conjunction of k-safety properties is k-safety
- **Strict hierarchy**: (k+1)-safety strictly subsumes k-safety — there are properties expressible with k+1 traces but not k
- **Limitations**: Cannot express properties with existential trace quantification (e.g., generalized noninterference requires $\forall\exists$ and is *not* k-safety)

## Variants & Extensions

- **Hyperliveness**: The dual — properties requiring infinite traces to witness, with existential quantifiers
- **k-hypersafety**: Generalization where the k traces can come from *different* programs
- **Quantitative k-safety**: Bounding the *difference* between k executions rather than requiring exact agreement (connects to [[Program Robustness]])
- **$\forall\exists$-hyperproperties**: Generalize k-safety with mixed quantifiers; strictly more expressive

## Used In

- [[Self-Composition]] — primary technique for reducing k-safety to safety
- [[Relational Hoare Logic]] — native logic for reasoning about 2-safety (and k-safety via generalization)
- [[Differential Privacy]] — ($\epsilon$,$\delta$)-DP is a quantitative 2-safety property

## Related Concepts

- [[Hyperproperties]] — k-safety is a subclass of hyperproperties
- [[Program Robustness]] — quantitative relaxation of k-safety (bounded output difference)
- [[Adversarial Robustness]] — local robustness of ML models is a quantitative 2-safety property
- [[Prophecy Variables]] — needed when reducing non-k-safety hyperproperties to trace properties
