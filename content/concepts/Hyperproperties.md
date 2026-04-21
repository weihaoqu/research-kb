---
tags: [research, concept, hyperproperties, security, verification]
---

# Hyperproperties

## Definition

Hyperproperties are properties defined over *sets of traces* rather than individual traces. Introduced by Clarkson and Schneider (2010), they generalize trace properties: while a trace property is a set of traces $T \subseteq \Sigma^\omega$, a hyperproperty is a set of sets of traces $H \subseteq 2^{\Sigma^\omega}$. A system satisfies a hyperproperty if its set of possible traces is a member of $H$. Most interesting security properties (noninterference, observational determinism, declassification policies) are hyperproperties but not trace properties.

## Intuition

A trace property says "every individual execution is okay." A hyperproperty says "the *collection* of all possible executions is okay." Consider noninterference: no single trace is "bad" on its own — the problem only appears when you compare two traces with the same public input but different secrets and observe different public outputs. You need to look at the *set* of all possible runs to check this. Hyperproperties are the mathematical framework for "properties you can only check by comparing runs."

## Key Properties

- **Strict generalization**: Every trace property is a hyperproperty, but not vice versa (e.g., noninterference)
- **Hypersafety/hyperliveness decomposition**: Every hyperproperty can be decomposed into a hypersafety and a hyperliveness component (analogous to safety/liveness for trace properties)
- **Verification hardness**: Checking hyperproperties is fundamentally harder than trace properties — even model checking finite-state hyperproperties can require exponential blowup
- **Expressiveness**: Can capture information flow, opacity, robustness, fairness, and many other properties inexpressible as trace properties
- **Limitations**: General hyperproperties resist automated verification; practical tools focus on subclasses like [[k-safety Properties]]

## Variants & Extensions

- **HyperLTL/HyperCTL***: Temporal logics for specifying hyperproperties with explicit trace quantifiers ($\forall\pi_1. \forall\pi_2. \phi$)
- **Probabilistic hyperproperties**: Extend to probabilistic systems; needed for [[Differential Privacy]]
- **Quantitative hyperproperties**: Measure *distance* between traces rather than Boolean agreement
- **Asynchronous hyperproperties**: Allow traces to be aligned with stuttering, not just lock-step comparison

## Used In

- [[k-safety Properties]] — the most tractable subclass of hyperproperties
- [[Self-Composition]] — technique for reducing hyperproperties to trace properties
- [[Relational Hoare Logic]] — proof system for a subclass of hyperproperties
- [[Differential Privacy]] — a quantitative, probabilistic hyperproperty

## Related Concepts

- [[Program Robustness]] — a quantitative hyperproperty
- [[Adversarial Robustness]] — local robustness as a hyperproperty
- [[Prophecy Variables]] — needed for hyperproperties with existential trace quantifiers
