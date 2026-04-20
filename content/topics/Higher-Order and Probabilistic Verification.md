---
tags:
  - research
  - topic-moc
  - higher-order
  - probabilistic-programs
  - refinement-types
  - CPS
  - weakest-precondition
---

# Higher-Order and Probabilistic Verification

## Overview

Extending automated verification to higher-order and probabilistic programs represents one of the deepest challenges in the field. Higher-order functions, closures, and continuations break the assumptions of first-order verification tools: programs no longer have fixed call graphs, invariants must quantify over function arguments, and the state space becomes inherently infinite-dimensional. Probabilistic programming adds another layer of complexity: correctness properties involve expected values, distribution relationships, and almost-sure termination, requiring reasoning about measure theory within the verification framework.

The most promising approach to this combined challenge comes from type theory. Dependent refinement types can express rich specifications directly in the type language, and type checking becomes verification. The key insight of [[Automated Verification of Higher-Order Probabilistic Programs via a Dependent Refinement Type System]] is that a carefully designed refinement type system can automate verification of higher-order probabilistic programs by reducing type checking to constraint solving over a decidable theory. This represents a sweet spot: the type system is expressive enough to capture interesting probabilistic properties (bounds on expected values, distribution couplings) while structured enough to admit automated checking.

Complementary to the type-based approach, [[Higher-Order Weakest Precondition Transformers via a CPS Transformation]] develops weakest precondition reasoning for higher-order programs through a CPS (continuation-passing style) transformation. The CPS transformation is a classic technique from programming language theory, and using it to define weakest preconditions is a beautiful example of how PL theory provides verification infrastructure. The transformed program makes control flow explicit, enabling first-order-style wp reasoning on the CPS output. Together, these two papers illustrate the two main strategies for higher-order verification: internalize the complexity in the type system, or transform the program to expose structure that simpler tools can handle.

## Key Research Questions

- **Automation of refinement type inference**: Current systems require significant annotation. How much of the refinement type can be inferred automatically for probabilistic programs?
- **Expressiveness vs. decidability tradeoff**: What probabilistic properties can be expressed in decidable refinement type fragments? Where does the decidability boundary lie?
- **Continuous distributions**: Most current work handles discrete distributions. Extending to continuous distributions requires measure-theoretic foundations that don't fit cleanly into SMT-based constraint solving.
- **Higher-order probabilistic effects**: How do probabilistic effects interact with other effects (state, nondeterminism, concurrency) in higher-order settings?
- **Termination and productivity**: Almost-sure termination of probabilistic programs is undecidable in general. What decidable fragments are practically useful?

## Paper Landscape

This MOC is more focused than the others, centering on two complementary approaches to a shared challenge.

[[Automated Verification of Higher-Order Probabilistic Programs via a Dependent Refinement Type System]] represents the type-based strategy. The system assigns dependent refinement types to probabilistic programs, where refinements express quantitative properties of distributions (e.g., expected value bounds). Type checking reduces to constraint generation and solving, achieving automation without sacrificing the expressiveness needed for interesting probabilistic properties. The dependent types handle higher-order functions naturally, since function types can express relational properties between inputs and outputs, including probabilistic relationships.

[[Higher-Order Weakest Precondition Transformers via a CPS Transformation]] represents the transformation-based strategy. By CPS-transforming the program, continuations become explicit first-class values, and the weakest precondition transformer can be defined over the CPS-converted program using standard techniques. This is technically elegant: the CPS transformation does the heavy lifting of making higher-order control flow explicit, and then wp reasoning proceeds as in the first-order case. The approach is general (not specific to probabilistic programs) but applies directly to the probabilistic setting when combined with expectation-based wp transformers.

These two papers are complementary rather than competing. The type-based approach provides compositional, modular reasoning (each function is verified in isolation against its type). The CPS-based approach provides whole-program reasoning with precise wp computation. A mature verification toolchain would likely use both: types for modular specification and CPS-based wp for precise analysis of critical code paths.

**Connections to other MOCs**: The refinement type system connects to [[CHC-based Verification]] because type checking refinement types generates constraints that are essentially Horn clauses. The probabilistic properties connect to [[Robustness and Sensitivity Analysis]] because sensitivity of probabilistic programs is central to differential privacy. The higher-order aspect connects to the functional programming verification tradition that underlies much of [[Hyperproperty Verification]].

## Technical Evolution

```
Refinement types (Freeman & Pfenning 1991)
    |
    +---> Liquid types (Rondon et al. 2008)
    |         |
    |         +---> Dependent refinement for probabilistic programs
    |               [[Automated Verification of Higher-Order
    |                 Probabilistic Programs via a Dependent
    |                 Refinement Type System]]
    |
Weakest precondition calculus (Dijkstra 1975)
    |
    +---> Probabilistic wp (Kozen 1985, Morgan et al. 1996)
    |
    +---> Higher-order wp via CPS
          [[Higher-Order Weakest Precondition Transformers
            via a CPS Transformation]]

    Both threads:
    - Handle higher-order programs
    - Reduce to constraint solving
    - Aim for automation
```

The type-based thread builds on liquid types (which automated refinement type inference for first-order programs) and extends to dependent refinements for probabilistic programs. The wp thread builds on the classical Dijkstra-style wp calculus and its probabilistic extension by Kozen, using CPS transformation to handle higher-order programs. Both converge on constraint-based automation.

## Your Research Angle

*Q: Position your work here. Key questions to answer:*
- *How does your type system research connect to refinement types for probabilistic programs?*
- *Are you developing new type systems, extending existing ones, or building tools?*
- *What is the relationship between your CHC work and refinement type checking (since both reduce to constraint solving)?*
- *Which probabilistic properties are you most interested in verifying (privacy, fairness, convergence)?*

## Open Problems & Future Directions

1. **Refinement types for deep probabilistic programming**: Modern PPLs (Pyro, Stan, Gen) use complex higher-order patterns (stochastic recursion, learned guide programs) that push beyond current refinement type systems.
2. **Verified probabilistic inference**: Can we verify that inference algorithms (MCMC, variational inference) correctly approximate posterior distributions? This requires verifying meta-level probabilistic properties.
3. **Effect handlers for probability**: Algebraic effect handlers provide a clean interface for probabilistic programming. Verification of effectful higher-order programs is an active area.
4. **Expectation refinement types**: Types that track expected values, variances, and higher moments through program composition, enabling automated differential privacy verification.
5. **CPS-based verification for effectful languages**: Extending the CPS transformation approach to handle state, exceptions, and concurrency alongside probability.
6. **Connection to Bayesian program synthesis**: If types specify distributions over program behavior, type inhabitation becomes probabilistic program synthesis. This is a deep connection worth exploring.
7. **Scaling to real-world probabilistic code**: Bridging the gap between theoretical type systems and practical verification of probabilistic ML pipelines.
