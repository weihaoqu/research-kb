---
title: "The future is ours: prophecy variables in separation logic"
authors: ["Ralf Jung", "Rodolphe Lepigre", "Gaurav Parthasarathy", "Marianna Rapoport", "Amin Timany", "Derek Dreyer", "Bart Jacobs"]
year: 2020
type: article-journal
tags: [paper, program-logic]
status: unread
doi: 10.1145/3371113
url: https://dl.acm.org/doi/10.1145/3371113
created: 2026-04-18
---

# The future is ours: prophecy variables in separation logic

**Authors:** Ralf Jung, Rodolphe Lepigre, Gaurav Parthasarathy, Marianna Rapoport, Amin Timany, Derek Dreyer, Bart Jacobs
**Published:** 2020 | Proceedings of the ACM on Programming Languages
**Type:** article-journal
**DOI:** 10.1145/3371113
**URL:** https://dl.acm.org/doi/10.1145/3371113

## Abstract

RALF JUNG, MPI-SWS, Germany RODOLPHE LEPIGRE, MPI-SWS, Germany GAURAV PARTHASARATHY, ETH Zurich, Switzerland and MPI-SWS, Germany MARIANNA RAPOPORT, University of Waterloo, Canada and MPI-SWS, Germany AMIN TIMANY, imec-DistriNet, KU Leuven, Belgium DEREK DREYER, MPI-SWS, Germany BART JACOBS, imec-DistriNet, KU Leuven, Belgium Early in the development of Hoare logic, Owicki and Gries introduced auxiliary variables as a way of encoding information about the history of a program’s execution that is useful for verifying its correctness. Over a decade later, Abadi and Lamport observed that it is sometimes also necessary to know in advance what a program will do in the future. To address this need, they proposed prophecy variables, originally as a proof technique for refinement mappings between state machines. However, despite the fact that prophecy variables are a clearly useful reasoning mechanism, there is (surprisingly) almost no work that attempts to integrate them into Hoare logic. In this paper, we present the first account of prophecy variables in a Hoare-style program logic that is flexible enough to verify logical atomicity (a relative of linearizability) for classic examples from the concurrency literature like RDCSS and the Herlihy-Wing queue. Our account is formalized in the Iris framework for separation logic in Coq. It makes essential use of ownership to encode the exclusive right to resolve a prophecy, which in turn lets us enforce soundness of prophecies with a very simple set of proof rules. CCS Concepts: • Theory of computation → Separation logic; Programming logic; Operational semantics.

## Key Contributions

- First integration of prophecy variables into a Hoare-style separation logic, enabling reasoning about future program behavior in a modular, compositional manner
- Shows how ownership disciplines from separation logic can enforce soundness of prophecy resolution — the exclusive right to resolve a prophecy prevents inconsistencies
- Provides proof rules simple enough to be practical yet powerful enough to verify logical atomicity (a compositional analogue of linearizability) for challenging concurrent data structures
- Demonstrates the approach on classic concurrency benchmarks: RDCSS (restricted double-compare single-swap) and the Herlihy-Wing queue, which were previously out of reach for Hoare-style logics without ad hoc extensions
- Formalized entirely in the Iris framework in Coq, providing machine-checked soundness guarantees

## Methodology

- Extends the Iris separation logic framework with a new primitive for prophecy variables that can predict future nondeterministic choices
- Uses ghost state and resource algebras within Iris to model prophecy ownership, ensuring that each prophecy is resolved exactly once
- Encodes logical atomicity specifications using the combination of prophecy variables and Iris's existing invariant and ghost state mechanisms
- Verifies RDCSS and the Herlihy-Wing queue by using prophecies to predict which linearization point will be taken in operations with future-dependent linearization points
- All proofs are mechanized in Coq, building on the Iris Proof Mode for interactive tactic-based reasoning in separation logic

## Notes


## Connections

- Directly extends the Iris separation logic framework, which also underlies [[Higher-Order Weakest Precondition Transformers via a CPS Transformation]]
- The prophecy variable concept connects to [[Prophecy Variables for Hyperproperty Verification]] and [[Counterexample-Guided Prophecy for Model Checking Modulo the Theory of Arrays]], though those works use prophecy in different verification contexts (hyperproperties and array model checking)
- Logical atomicity is a relational property connecting to [[Cartesian hoare logic for verifying k-safety properties]] and [[Thirty-seven years of relational Hoare logic- remarks on its principles and hist]] in the broader landscape of relational reasoning
- Relevant to Q's research on program logic and formal verification: prophecy variables offer a principled way to handle future-dependent specifications in type-theoretic and logical frameworks

## Gap Filled

- Closes the longstanding gap between Abadi-Lamport prophecy variables (designed for state machine refinement) and Hoare-style program logics used for modular verification
- Prior Hoare logics could only use history variables (auxiliary variables recording past execution); this work shows that future-predicting variables can be made equally rigorous
- Eliminates the need for ad hoc helping mechanisms or complex speculation protocols when verifying concurrent algorithms with future-dependent linearization points
- Provides a clean separation logic interface for prophecy that avoids the soundness pitfalls of earlier informal treatments

## Summary

