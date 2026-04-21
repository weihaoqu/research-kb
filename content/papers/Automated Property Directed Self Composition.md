---
title: "Automated Property Directed Self Composition"
authors: ["Akshatha Shenoy", "Sumanth Prabhu", "Kumar Madhukar", "Ron Shemer", "Mandayam Srivas"]
year: 2023
type: chapter
tags: [paper]
status: unread
doi: 10.1007/978-3-031-45332-8_7
url: https://link.springer.com/10.1007/978-3-031-45332-8_7
created: 2026-04-18
---

# Automated Property Directed Self Composition

**Authors:** Akshatha Shenoy, Sumanth Prabhu, Kumar Madhukar, Ron Shemer, Mandayam Srivas
**Published:** 2023 | Automated Technology for Verification and Analysis
**Type:** chapter
**DOI:** 10.1007/978-3-031-45332-8_7
**URL:** https://link.springer.com/10.1007/978-3-031-45332-8_7

## Abstract

We consider the problem of hypersafety verification, i.e. of verifying 𝑘-safety properties of a program. While this can, in principle, be addressed by self composition, which reduces the 𝑘-safety verification task into a standard (1−)safety verification exercise, verifying selfcomposed programs is not easy. The proofs often require that the functionality of every component program be captured fully, making invariant inference a challenge. Recently, a technique for property directed self composition (or, Pdsc) was proposed to tackle this problem. Pdsc tries to come up with a semantic self-composition function, together with the inductive invariant that is needed to verify the safety of the self-composed program. One of its crucial limitations, however, is that it relies on users to supply a set of predicates in which the composition and the invariant may be expressed. It is quite challenging even for a user to supply such a set of predicates – the set needs to be sufficiently expressive, so that the invariant can be expressed using those predicates (and their boolean combinations), but not overly expressive to increase the searchspace unnecessarily. This paper proposes a technique to automate Pdsc fully, by discovering new predicates whenever the given set is found to be insufficient. We present three different approaches for obtaining predicates – relying on syntax-guided synthesis, quantifier elimination, and interpolation – and discuss the strengths and limitations of these.

## Key Contributions

- Fully automates Property Directed Self Composition (PDSC), removing the prior requirement for users to manually supply a predicate set -- a significant usability barrier in the original PDSC work
- Proposes three distinct predicate discovery strategies: syntax-guided synthesis (SyGuS), quantifier elimination (QE), and Craig interpolation, each with different tradeoffs in expressiveness and efficiency
- Reduces k-safety hyperproperty verification to standard safety verification through semantic self-composition, where the composition function itself is synthesized alongside the invariant
- Demonstrates that the automated approach can verify non-trivial k-safety properties (non-interference, program equivalence, sensitivity) without manual intervention
- Provides a systematic comparison of the three predicate discovery approaches, identifying when each is most effective

## Methodology

- Self-composition creates a single program that simulates k copies of the original in lockstep, reducing k-safety to 1-safety
- The key insight of PDSC is that the composition need not be syntactic (simple variable renaming) but can be semantic -- guided by the property being verified
- When the current predicate set is insufficient to express the needed invariant, the tool detects this via a failed proof attempt and triggers predicate discovery
- SyGuS-based discovery: uses a grammar of candidate predicates and a counterexample-guided synthesis loop
- QE-based discovery: eliminates quantifiers from intermediate verification conditions to extract new atomic predicates
- Interpolation-based discovery: extracts predicates from Craig interpolants computed during failed proof attempts
- Evaluated on k-safety benchmarks including non-interference, program equivalence, and sensitivity properties

## Notes


## Gap Filled

- Closes the automation gap in hyperproperty verification: prior PDSC required expert knowledge to supply predicates, limiting practical adoption
- Bridges the gap between hyperproperty specification (which is well-understood theoretically) and automated verification (which previously required manual guidance)
- Provides a practical alternative to product program construction approaches for k-safety verification

## Connections

- Related papers:
  - [[Hyperproperty Verification as CHC Satisfiability]] -- encodes hyperproperties directly as CHC problems, complementary CHC-based approach to the same class of properties
  - [[Cartesian hoare logic for verifying k-safety properties]] -- foundational logic for k-safety reasoning that this work builds upon
  - [[Verifying Hyperliveness]] -- extends beyond safety to liveness hyperproperties
  - [[Prophecy Variables for Hyperproperty Verification]] -- alternative technique using prophecy variables for hyperproperty verification
  - [[Thirty-seven years of relational Hoare logic- remarks on its principles and hist]] -- historical and theoretical context for relational reasoning underlying self-composition
  - [[Proving programs robust]] -- program robustness as a specific 2-safety hyperproperty
- Related to my research: Directly relevant -- k-safety verification is a key application of CHC solving, and the predicate discovery techniques (especially interpolation) connect to CHC solving strategies. The automation of hyperproperty verification aligns with Q's formal verification research.

## Summary

