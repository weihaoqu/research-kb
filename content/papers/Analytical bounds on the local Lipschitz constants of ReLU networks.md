---
title: "Analytical bounds on the local Lipschitz constants of ReLU networks"
authors: ["Trevor Avant", "Kristi A. Morgansen"]
year: 2021
type: article
tags: [paper]
status: unread
doi: 10.48550/arXiv.2104.14672
url: http://arxiv.org/abs/2104.14672
created: 2026-04-18
---

# Analytical bounds on the local Lipschitz constants of ReLU networks

**Authors:** Trevor Avant, Kristi A. Morgansen
**Published:** 2021
**Type:** article
**DOI:** 10.48550/arXiv.2104.14672
**URL:** http://arxiv.org/abs/2104.14672

## Abstract

In this paper, we determine analytical upper bounds on the local Lipschitz constants of feedforward neural networks with ReLU activation functions. We do so by deriving Lipschitz constants and bounds for ReLU, affine-ReLU, and max pooling functions, and combining the results to determine a network-wide bound. Our method uses several insights to obtain tight bounds, such as keeping track of the zero elements of each layer, and analyzing the composition of affine and ReLU functions. Furthermore, we employ a careful computational approach which allows us to apply our method to large networks such as AlexNet and VGG-16. We present several examples using different networks, which show how our local Lipschitz bounds are tighter than the global Lipschitz bounds. We also show how our method can be applied to provide adversarial bounds for classification networks. These results show that our method produces the largest known bounds on minimum adversarial perturbations for large networks such as AlexNet and VGG-16.

## Key Contributions

- Derives analytical (closed-form) upper bounds on the local Lipschitz constants of feedforward ReLU networks, as opposed to expensive optimization-based or SDP-based approaches
- Achieves tighter bounds than global Lipschitz estimates by exploiting the piecewise-linear structure of ReLU: tracking which neurons are active (nonzero) at a given input allows pruning irrelevant weight matrix entries
- Scales to large production networks (AlexNet, VGG-16), which is a significant practical advance over prior local Lipschitz methods that were limited to small networks
- Produces the largest known certified lower bounds on minimum adversarial perturbation for large networks, directly applicable to adversarial robustness certification
- The compositional analysis (affine-ReLU blocks, max pooling) is modular and extends naturally to different architectures

## Methodology

- Derives Lipschitz constants for individual building blocks: ReLU layers, affine transformations, affine-ReLU compositions, and max pooling layers
- For a given input, determines the activation pattern (which ReLU units are active vs. zero) and uses this to compute a local Lipschitz bound that is tighter than the global bound
- Composes per-layer bounds using the chain rule for Lipschitz constants (product of layer-wise bounds), but with the key insight of eliminating zero rows/columns based on activation patterns
- Applies the local Lipschitz bound to compute certified adversarial radii: the minimum perturbation guaranteed to change the classification
- Benchmarks against global Lipschitz bounds and other certification methods on MNIST, CIFAR-10, ImageNet-scale networks

## Notes


## Gap Filled

- Fills the gap between cheap-but-loose global Lipschitz bounds and tight-but-expensive optimization-based local bounds, offering a middle ground with analytical tractability
- Enables Lipschitz-based robustness certification at scale, which was previously infeasible for networks beyond a few layers
- Provides a foundation for connecting neural network verification with formal methods -- the activation-pattern analysis is conceptually similar to case splitting in SMT solvers

## Connections

- Related papers:
  - [[Adversarial Robustness of Supervised Sparse Coding]] -- complementary perspective on robustness via sparsity rather than Lipschitz analysis
  - [[Towards Deep Learning Models Resistant to Adversarial Attacks]] -- defines the PGD attack benchmark that this paper's certified bounds defend against
  - [[Type-based Sensitivity Analysis]] -- type-theoretic approach to sensitivity/Lipschitz analysis, different domain but same mathematical concept
  - [[Proving programs robust]] -- formal verification of robustness properties, connecting to the broader verification theme
- Related to my research: The Lipschitz constant analysis parallels sensitivity analysis in type systems -- both bound how much outputs change relative to input perturbations. Potential bridge between neural network verification and type-based formal methods.

## Summary

