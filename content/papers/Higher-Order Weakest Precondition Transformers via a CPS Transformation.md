---
title: "Higher-Order Weakest Precondition Transformers via a CPS Transformation"
authors: ["Satoshi Kura"]
year: 2025
type: article
tags: [paper]
status: unread
doi: 10.48550/arXiv.2301.09997
url: http://arxiv.org/abs/2301.09997
created: 2026-04-18
---

# Higher-Order Weakest Precondition Transformers via a CPS Transformation

**Authors:** Satoshi Kura
**Published:** 2025
**Type:** article
**DOI:** 10.48550/arXiv.2301.09997
**URL:** http://arxiv.org/abs/2301.09997

## Abstract

Weakest preconditions are a useful notion for program verification as they reduce a problem of program verification to a problem of constraint solving. Category-theoretic generalisations of weakest preconditions have been studied to capture various computational effects and various properties in a unified framework. In this paper, we propose a novel and general relationship between weakest precondition transformers and CPS transformations for higher-order functional languages with general computational effects and recursion. Technically, this gives a syntactic counterpart of the categorically-defined generic weakest precondition transformer in [Aguirre & Katsumata, 2020]. The usefulness of our results is threefold. (1) Since CPS transformations purify effectful programs, various verification problems for effectful programs can be reduced to verification problems for pure programs. This syntactic reduction makes it easier to solve the verification problems and potentially facilitates combinations with other sophisticated verification methods tailored for pure programs. (2) We capture two existing verification methods, namely, verification of event sequences [Kobayashi et al., 2018] and expected cost [Avanzini et al., 2021] as instances of our framework. (3) Our results streamline the process of extending weakest precondition transformers for imperative programs to those for higher-order programs. We show two such extensions: analysis of higher moments of cost and the conditional weakest pre-expectation for higher-order probabilistic programs. These extensions demonstrate that our theoretical framework can produce novel verification methods.

## Key Contributions

- Establishes a general, formal correspondence between weakest precondition (wp) transformers and CPS transformations for higher-order languages with computational effects and recursion, giving a syntactic counterpart to the categorical framework of Aguirre & Katsumata (2020)
- Demonstrates that CPS translation "purifies" effectful programs, reducing verification of effectful higher-order programs to verification of pure programs — enabling reuse of existing pure-program verification infrastructure
- Unifies two previously separate verification methods (event-sequence verification and expected cost analysis) as instances of a single framework
- Produces two novel verification methods as framework extensions: higher-moment cost analysis and conditional weakest pre-expectation for higher-order probabilistic programs

## Methodology

- Defines a generic CPS transformation parametric in the computational effect (monad) and the observation (predicate transformer) being computed
- Works in a typed higher-order functional language with general recursion and monadic effects; the CPS target language is a pure refinement type system
- Instantiates the framework on concrete effect/property pairs: nondeterminism + trace properties, probabilistic choice + expected cost, to recover known and derive new verification conditions
- Proves soundness by showing the CPS-transformed program faithfully encodes the categorical wp semantics; completeness follows from the generality of the categorical construction

## Notes

- The paper's abstract meta-contribution is a "recipe" for lifting imperative wp calculi to the higher-order setting — a significant practical accelerant for researchers designing new program logics
- The conditional weakest pre-expectation extension is relevant to the growing interest in verified probabilistic programming

## Gap Filled

- Bridges the gap between categorical/denotational treatments of wp transformers and syntactic/type-theoretic verification methods for higher-order effectful programs
- Prior work either handled first-order imperative programs or required ad-hoc constructions for each effect; this paper provides a uniform, effect-generic lift to higher-order
- Fills the missing connection between CPS-based program transformations (a compiler technique) and predicate-transformer semantics (a verification technique)

## Connections

- Related papers: [[Automated Verification of Higher-Order Probabilistic Programs via a Dependent Re]] (higher-order probabilistic verification via dependent refinement types — a complementary approach to the same problem domain)
- Related to my research: Directly relevant to CHC-based verification — the CPS translation produces pure programs whose verification conditions can be encoded as constrained Horn clauses; connects type-theoretic and constraint-solving views of program verification

## Summary

