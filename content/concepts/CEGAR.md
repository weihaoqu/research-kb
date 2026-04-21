---
tags: [research, concept, verification, abstraction, model-checking]
---

# CEGAR

## Definition

Counterexample-Guided Abstraction Refinement (CEGAR) is a verification paradigm that iterates between abstract model checking and abstraction refinement. Starting with a coarse abstraction, it model-checks the abstract system: if safe, the concrete system is safe (soundness); if a counterexample is found, it checks feasibility in the concrete system. A feasible counterexample is a real bug; an infeasible (spurious) one drives refinement — the abstraction is made more precise to eliminate the spurious path, and the loop repeats.

## Intuition

CEGAR is "lazy verification." Instead of analyzing every detail of a program upfront, you start with a blurry picture (coarse abstraction) and only add detail where the blurriness causes confusion. If the blurry picture shows no bugs, great — you're done cheaply. If it shows a bug, you check if it's real. If it's a mirage caused by blurriness, you sharpen exactly the part of the picture that was confusing. Each iteration adds only the detail needed to rule out one class of false alarms. Over time, you build a "just right" abstraction — precise enough to prove safety, coarse enough to be tractable.

## Key Properties

- **Soundness**: If CEGAR reports "safe," the concrete system is safe (the abstraction is an over-approximation)
- **Progress**: Each refinement step eliminates at least the current spurious counterexample
- **Termination**: Not guaranteed in general for infinite-state systems; guaranteed for finite predicate domains
- **Modularity**: The abstract model checker, feasibility checker, and refinement engine are independent components
- **Limitations**: May diverge for infinite-state systems; refinement can add too many predicates, leading to state space explosion; quality of refinement heuristics is critical

## Variants & Extensions

- **Predicate abstraction + CEGAR**: Boolean programs as abstractions; predicates from [[Interpolation in Verification]] (SLAM, BLAST)
- **CEGAR for CHCs**: Abstraction and refinement of CHC solutions
- **Trace abstraction refinement**: Refine by adding infeasible traces to the proof (Ultimate Automizer)
- **CEGAR for neural networks**: Abstract interpretation of neural networks with CEGAR-style refinement for [[Adversarial Robustness]] certification
- **Lazy abstraction**: Refine only along the current path, not globally (IMPACT algorithm)

## Used In

- [[Constrained Horn Clauses]] — many CHC solvers use CEGAR internally
- [[IC3-PDR]] — IC3 can be viewed as a specialized form of CEGAR
- [[Cell Morphing]] — cell morphing abstraction refined via CEGAR
- [[Interpolation in Verification]] — interpolation provides the refinement step

## Related Concepts

- [[Weakest Precondition]] — WP generates the verification conditions checked in CEGAR
- [[Refinement Types]] — liquid type inference uses a form of CEGAR (qualifier-based refinement)
- [[Spacer]] — uses CEGAR-like techniques in its CHC solving algorithm
- [[Catamorphisms]] — catamorphic abstractions can be refined in a CEGAR loop
- [[PCSat]] — CEGIS-based solver for pfwCSP; uses counterexample-guided inductive synthesis, a closely related paradigm
