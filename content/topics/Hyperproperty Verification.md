---
tags:
  - research
  - topic-moc
  - hyperproperties
  - k-safety
  - information-flow
  - relational-reasoning
---

# Hyperproperty Verification

## Overview

Hyperproperties generalize trace properties by relating multiple execution traces of a program simultaneously. While a trace property (like "the program never crashes") can be checked by examining each execution in isolation, hyperproperties like noninterference ("no two executions that agree on public inputs can disagree on public outputs") inherently require comparing executions. This makes hyperproperty verification fundamentally harder than standard safety verification, but also fundamentally more expressive: information-flow security, determinism, robustness, and fairness are all hyperproperties that cannot be captured as trace properties.

The dominant verification strategy for the safety fragment (k-safety hyperproperties) is *self-composition*: reduce k-safety to standard safety by composing k copies of the program and verifying a standard property on the product program. This reduction is elegant but creates verification problems that are k times larger, and the key research challenge is taming this blowup through alignment strategies, relational invariants, and property-directed decomposition. Cartesian Hoare Logic formalizes the relational reasoning needed for k-safety in a deductive setting, while more automated approaches use CHC encodings or CEGAR to discover the relational invariants.

The frontier of the field is moving beyond safety. Hyperliveness properties (like generalized noninterference, which includes a universal-existential quantifier alternation over traces) require fundamentally different techniques because the existential quantifier demands witness construction, not just invariant discovery. Prophecy variables, which predict future behavior, have emerged as the key technical tool for handling existential quantifiers in both hyperproperties and standard liveness. The connection between prophecy in the hyperproperty setting and prophecy in separation logic points toward a deeper unification of these verification paradigms.

## Key Research Questions

- **Automated alignment for self-composition**: How should k program copies be aligned (lockstep, semantic alignment, mixed) to minimize the invariant complexity? Can this be automated?
- **Beyond k-safety**: What verification infrastructure do we need for hyperproperties with quantifier alternation (e.g., generalized noninterference)?
- **Compositionality**: Can we verify hyperproperties of composed systems from hyperproperties of components?
- **Quantitative hyperproperties**: Properties like differential privacy involve quantitative relationships between trace probabilities. How do deterministic hyperproperty techniques extend to the probabilistic setting?
- **Tool maturity**: Existing tools handle small programs. What engineering and algorithmic advances are needed for industrial-scale hyperproperty verification?

## Paper Landscape

This MOC tells a coherent story from foundational theory through increasingly automated and expressive verification techniques.

**Foundational theory** begins with [[Thirty-seven years of relational Hoare logic]], which surveys three decades of deductive approaches to relating multiple program executions. This paper provides the historical and theoretical context for everything else in this MOC. Relational Hoare logic is the proof-theoretic foundation, and every automated approach can be understood as an attempt to mechanize or approximate relational reasoning.

**Deductive frameworks** are refined by [[Cartesian Hoare Logic for k-safety]], which introduces a compositional proof system specifically for k-safety hyperproperties. The "Cartesian" aspect refers to reasoning about k executions by composing single-execution reasoning steps, which is more modular than naive self-composition. This work sets the deductive standard that automated approaches aim to match.

**Automation via self-composition** is pursued by [[Automated Property Directed Self Composition]], which automates the self-composition reduction using property-directed techniques (in the spirit of IC3/PDR). The key contribution is an algorithm for automatically discovering relational invariants over the product program, avoiding the need for user-provided specifications.

**CHC-based automation** is achieved by [[Hyperproperty Verification as CHC Satisfiability]], which encodes k-safety hyperproperty verification as a CHC satisfiability problem. This connects hyperproperty verification to the mature CHC solving infrastructure (see [[CHC-based Verification]]), immediately inheriting the benefits of solvers like Spacer.

**Handling existential quantifiers** requires prophecy. [[Prophecy Variables for Hyperproperty Verification]] introduces prophecy variables specifically for hyperproperty verification, enabling the handling of hyperliveness properties where a witness trace must be constructed. [[Verifying Hyperliveness]] extends this further, developing techniques for the full hyperliveness fragment. [[The future is ours (prophecy in separation logic)]] develops prophecy variables in the context of separation logic for concurrent programs, showing that the same fundamental idea of predicting future behavior applies across verification paradigms.

## Technical Evolution

```
Relational Hoare logic tradition (1970s-2010s)
[[Thirty-seven years of relational Hoare logic]]
    |
    v
Self-composition reduction (Barthe et al. 2004)
    |
    +---> Deductive refinement
    |     [[Cartesian Hoare Logic for k-safety]]
    |
    +---> Automation via property-directed reasoning
    |     [[Automated Property Directed Self Composition]]
    |
    +---> CHC encoding
    |     [[Hyperproperty Verification as CHC Satisfiability]]
    |
    +---> Beyond k-safety (existential quantifiers)
          [[Prophecy Variables for Hyperproperty Verification]]
          [[Verifying Hyperliveness]]
          [[The future is ours (prophecy in separation logic)]]
```

The evolution shows a clear arc: from manual deductive reasoning (relational Hoare logic) to structured deductive systems (Cartesian Hoare Logic) to automated verification (self-composition + CEGAR, CHC encoding) and finally to handling richer property classes (hyperliveness via prophecy). Each step builds on the previous one, and the CHC encoding represents a convergence point where hyperproperty verification meets the mainstream verification toolchain.

## Your Research Angle

*Q: Position your work here. Key questions to answer:*
- *How does your CHC work handle the hyperproperty fragment specifically?*
- *Are you targeting k-safety, hyperliveness, or both?*
- *What application domains motivate your hyperproperty work (security? robustness? fairness?)?*
- *How does your type-system lens contribute to relational reasoning?*

## Open Problems & Future Directions

1. **Hyperproperties for concurrent programs**: Self-composition of concurrent programs creates a doubly-exponential state space. Modular relational reasoning for concurrency is wide open.
2. **Quantitative and probabilistic hyperproperties**: Differential privacy, quantitative information flow, and probabilistic noninterference require combining hyperproperty reasoning with probabilistic analysis. See [[Robustness and Sensitivity Analysis]] for connections.
3. **Hyperproperty-preserving compilation**: If a source program satisfies a hyperproperty, does the compiled code? Secure compilation is an active area where hyperproperty verification meets compiler verification.
4. **Hyperproperty specification languages**: Current techniques require hand-formalization of hyperproperties. Better specification languages could broaden adoption.
5. **Machine learning and hyperproperties**: Fairness properties of ML models are hyperproperties. Connecting formal hyperproperty verification to ML fairness testing is a timely direction.
6. **Incremental and modular verification**: Re-verifying hyperproperties after code changes, and verifying hyperproperties of library-using code without access to library source.
