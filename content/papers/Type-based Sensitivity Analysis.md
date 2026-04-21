---
title: "Type-based Sensitivity Analysis"
authors: ["Loris D’Antoni", "Marco Gaboardi", "Emilio Jesús Gallego Arias", "Andreas Haeberlen", "Benjamin C Pierce"]
year: 
type: article-journal
tags: [paper, type-systems, differential-privacy]
status: unread
doi: 
url: 
created: 2026-04-18
---

# Type-based Sensitivity Analysis

**Authors:** Loris D’Antoni, Marco Gaboardi, Emilio Jesús Gallego Arias, Andreas Haeberlen, Benjamin C Pierce
**Published:** 
**Type:** article-journal



## Abstract

Function sensitivity—how much the result of a function can change with respect to linear changes in the input—is a key concept in many research areas. For instance, in diﬀerential privacy, one of the most common mechanisms for turning a (possibly privacy-leaking) query into a diﬀerentially private one involves establishing a bound on its sensitivity.

## Key Contributions

- Develops a type system (Fuzz-like) that statically tracks function sensitivity — how much a function's output can change given a bounded change in its input — enabling automatic sensitivity bounds for programs
- Connects type-based sensitivity analysis to differential privacy: a function with bounded sensitivity can be made differentially private by adding calibrated noise (Laplace/Gaussian mechanism), and the type system automates the sensitivity calculation
- Extends linear type theory with sensitivity annotations on function arrows (e.g., a function of type A →_k B has sensitivity k), providing a clean compositional framework
- Demonstrates that subtyping and metric reasoning can be integrated into a practical type-checking algorithm, making sensitivity verification decidable for a useful fragment
- Shows applicability beyond differential privacy: sensitivity bounds are useful for robustness analysis, stability of learning algorithms, and numerical analysis

## Methodology

- Builds on the Fuzz type system (Reed & Pierce), using linear types where each variable is annotated with a sensitivity (scaling factor) that tracks how much the output depends on that input
- Defines a metric semantics where types are interpreted as metric spaces and well-typed programs are Lipschitz-continuous functions with the sensitivity given by the type
- Uses subtyping rules that correspond to metric inequalities (e.g., a function with lower sensitivity is a subtype of one with higher sensitivity)
- Implements the type system as a type checker that infers sensitivity bounds, reducing the problem to linear programming over sensitivity variables
- Evaluates on differential privacy examples: database queries where the type system automatically derives the sensitivity needed to calibrate noise addition

## Notes


## Connections

- Closely related to [[Beyond Local Sensitivity via Down Sensitivity]] and [[DifferentialPrivacy.org]], which explore sensitivity from different angles (relaxed notions and practical deployment)
- The program robustness perspective connects to [[Proving programs robust]], which also reasons about how program outputs change with input perturbations, but using different verification techniques
- Conceptually parallel to [[Towards Deep Learning Models Resistant to Adversarial Attacks]] — both concern sensitivity/Lipschitz properties, but this paper works at the programming language level while Madry et al. work at the ML model level
- Connects to [[Analytical bounds on the local Lipschitz constants of ReLU networks]] through the shared concept of Lipschitz bounds as a certification mechanism
- Central to Q's type systems research: this is a prime example of types encoding semantic properties (metric/quantitative) beyond standard safety, directly applicable to security (differential privacy) and program analysis

## Gap Filled

- Prior approaches to sensitivity analysis for differential privacy were manual or limited to specific query languages; this work shows that a general-purpose type system can automate the analysis for a rich functional language
- Bridges the gap between linear logic (which tracks resource usage qualitatively) and quantitative program analysis (which needs numerical bounds), by interpreting linearity as metric sensitivity
- Provides a static, compositional alternative to dynamic sensitivity tracking, which is more efficient and provides guarantees before execution
- Connects the PL theory of linear types to the applied cryptography/privacy community's need for automated sensitivity certification

## Summary

