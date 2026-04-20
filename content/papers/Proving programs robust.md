---
title: "Proving programs robust"
authors: ["Swarat Chaudhuri", "Sumit Gulwani", "Roberto Lublinerman", "Sara Navidpour"]
year: 2011
type: paper-conference
tags: [paper, adversarial-robustness]
status: unread
doi: 10.1145/2025113.2025131
url: https://dl.acm.org/doi/10.1145/2025113.2025131
created: 2026-04-18
---

# Proving programs robust

**Authors:** Swarat Chaudhuri, Sumit Gulwani, Roberto Lublinerman, Sara Navidpour
**Published:** 2011 | Proceedings of the 19th ACM SIGSOFT symposium and the 13th European conference on Foundations of software engineering
**Type:** paper-conference
**DOI:** 10.1145/2025113.2025131
**URL:** https://dl.acm.org/doi/10.1145/2025113.2025131

## Abstract

We present a program analysis for verifying quantitative robustness properties of programs, stated generally as: "If the inputs of a program are perturbed by an arbitrary amount epsilon, then its outputs change at most by (K . epsilon), where K can depend on the size of the input but not its value." Robustness properties generalize the analytic notion of continuity---e.g., while the function ex is continuous, it is not robust. Our problem is to verify the robustness of a function P that is coded as an imperative program, and can use diverse data types and features such as branches and loops.Our approach to the problem soundly decomposes it into two subproblems: (a) verifying that the smallest possible perturbations to the inputs of P do not change the corresponding outputs significantly, even if control now flows along a different control path; and (b) verifying the robustness of the computation along each control-flow path of P. To solve the former subproblem, we build on an existing method for verifying that a program encodes a continuous function [5]. The latter is solved using a static analysis that bounds the magnitude of the slope of any function computed by a control flow path of P. The outcome is a sound program analysis for robustness that uses proof obligations which do not refer to epsilon-changes and can often be fully automated using off-the-shelf SMT-solvers.We identify three application domains for our analysis. First, our analysis can be used to guarantee the predictable execution of embedded control software, whose inputs come from physical sources and can suffer from error and uncertainty. A guarantee of robustness ensures that the system does not react disproportionately to such uncertainty. Second, our analysis is directly applicable to approximate computation, and can be used to provide foundations for a recently-proposed program approximation scheme called {loop perforation}. A third application is in database privacy: proofs of robustness of queries are essential to differential privacy, the most popular notion of privacy for statistical databases.

## Key Contributions

- Introduces a program analysis for verifying quantitative robustness: "if inputs are perturbed by epsilon, outputs change by at most K·epsilon" where K depends on input size but not input value — a stronger, more practical property than mere continuity
- Decomposes the robustness verification problem into two independent subproblems: (a) continuity across control-flow path boundaries (small perturbations do not cause disproportionate output changes even when control flow diverges), and (b) bounded sensitivity along each individual control-flow path
- Identifies three concrete application domains: embedded control software (predictable execution under sensor noise), approximate computation (foundations for loop perforation), and differential privacy (robustness of database queries)
- Produces proof obligations that are epsilon-free and often fully automatable via off-the-shelf SMT solvers

## Methodology

- Formalizes robustness as a Lipschitz-style condition on program semantics, distinguishing it from continuity (e.g., e^x is continuous but not robust)
- Handles the continuity subproblem by building on prior work (Chaudhuri & Gulwani, POPL 2010) for verifying program continuity
- Solves the per-path sensitivity subproblem via static analysis that bounds the magnitude of the slope (Lipschitz constant) of functions computed along each control-flow path
- Supports programs with branches, loops, diverse data types; evaluated on numerical kernels and embedded control code

## Notes

- This is an early and influential paper connecting program verification with quantitative robustness — a concept that later became central in adversarial ML and differential privacy
- The decomposition into continuity + per-path sensitivity is elegant and has been reused in subsequent work on sensitivity analysis and differential privacy verification

## Gap Filled

- Prior work on program continuity (Chaudhuri & Gulwani) could verify qualitative continuity but not quantitative bounds on how much outputs change — this paper adds the quantitative dimension
- Bridges the gap between numerical analysis concepts (Lipschitz continuity) and program verification, making robustness a first-class verification target
- Provides the first automated verification framework for program robustness that handles realistic imperative programs with branches and loops

## Connections

- Related papers: [[Type-based Sensitivity Analysis]] (sensitivity analysis via type systems — a related but type-theoretic approach to bounding program sensitivity), [[Beyond Local Sensitivity via Down Sensitivity]] (extends sensitivity analysis beyond local Lipschitz bounds), [[Analytical bounds on the local Lipschitz constants of ReLU networks]] (Lipschitz analysis for neural networks — descendant of this line of work), [[Towards Deep Learning Models Resistant to Adversarial Attacks]] (adversarial robustness in ML — different domain but same core concept)
- Related to my research: Connects to program analysis and verification; the robustness property is a hyperproperty (relates two executions), linking to the broader CHC-based hyperproperty verification theme

## Summary

