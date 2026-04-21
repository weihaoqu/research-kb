---
title: "Beyond Local Sensitivity via Down Sensitivity"
authors: ["Differential Privacy"]
year: 
type: webpage
tags: [paper, differential-privacy]
status: unread
doi: 
url: https://differentialprivacy.org/down-sensitivity/#loss
created: 2026-04-18
---

# Beyond Local Sensitivity via Down Sensitivity

**Authors:** Differential Privacy
**Published:** 
**Type:** webpage

**URL:** https://differentialprivacy.org/down-sensitivity/#loss

## Abstract

In our previous post, we discussed local sensitivity and how we can get accuracy guarantees that scale with local sensitivity, which can be much better than the global sensitivity guarantees attained via standard noise addition mechanisms.
In this post, we will look at what we can do when even the local sensitivity is unbounded. This is obviously a challenging setting, but it turns out that not all hope is lost.

## Key Contributions

- Introduces the concept of "down sensitivity" as a relaxation of local sensitivity for differential privacy, enabling meaningful privacy guarantees even when local sensitivity is unbounded
- Down sensitivity measures how much a function's output can decrease (rather than change in either direction) when a single database record is removed, which is often bounded even when local sensitivity is not
- Provides mechanisms that achieve accuracy scaling with down sensitivity rather than global sensitivity, yielding significantly better utility for functions like median, mode, and loss minimization
- Demonstrates practical applicability to machine learning tasks (empirical risk minimization) where global sensitivity is vacuous but down sensitivity is well-behaved
- Builds on and extends the smooth sensitivity framework of Nissim, Raskhodnikova, and Smith, offering a simpler and more general alternative for certain function classes

## Methodology

- Formalizes down sensitivity: for a function f and database D, down sensitivity measures max over all neighboring databases D' (obtained by removing one record) of f(D) - f(D') (only the downward direction)
- Constructs noise-addition mechanisms calibrated to down sensitivity rather than local or global sensitivity, proving they satisfy differential privacy
- Analyzes the down sensitivity of key statistical functions: median (O(1) down sensitivity vs. unbounded local sensitivity), empirical loss minimizers, and counting queries
- Proves utility bounds showing that the down-sensitivity mechanism achieves accuracy comparable to what local sensitivity would give if it were bounded
- Compares against the propose-test-release framework and smooth sensitivity, showing settings where down sensitivity gives strictly better results

## Notes


## Gap Filled

- Fills a gap in the differential privacy toolkit: many practically important functions (median, mode, ERM) have unbounded local sensitivity, making existing local sensitivity frameworks inapplicable; down sensitivity rescues these cases
- Provides a middle ground between global sensitivity (too pessimistic) and local sensitivity (sometimes unbounded), expanding the class of functions that can be privately computed with good accuracy
- Connects sensitivity analysis to one-sided stability notions, which may inspire analogous concepts in program analysis and type-based sensitivity

## Connections

- Related papers:
  - [[DifferentialPrivacy.org]] -- the blog/resource site where this post originates; likely contains related posts on local sensitivity and smooth sensitivity
  - [[Type-based Sensitivity Analysis]] -- type-theoretic approach to tracking sensitivity in programs; down sensitivity could inspire new type-level sensitivity notions
  - [[Proving programs robust]] -- robustness and sensitivity are dual concepts; program robustness verification relates to bounding sensitivity
  - [[Analytical bounds on the local Lipschitz constants of ReLU networks]] -- Lipschitz constants are the neural network analog of sensitivity; local Lipschitz parallels local sensitivity
- Related to my research: Relevant to Q's work on type-based sensitivity analysis -- down sensitivity introduces a directional sensitivity notion that could be captured by refinement types or effect systems. The connection between differential privacy sensitivity and program analysis sensitivity metrics is a potential research direction.

## Summary

