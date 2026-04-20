---
tags:
  - research
  - topic-moc
  - robustness
  - sensitivity
  - Lipschitz
  - adversarial-robustness
  - type-systems
---

# Robustness and Sensitivity Analysis

## Overview

Robustness and sensitivity analysis asks a deceptively simple question: how much can a program's output change when its input changes slightly? This question sits at a fascinating crossroads between programming languages and machine learning. In the PL tradition, sensitivity analysis produces formal guarantees via type systems and program logics, enabling applications like differential privacy (where sensitivity bounds directly determine the noise needed for privacy). In the ML tradition, robustness analysis focuses on neural networks' vulnerability to adversarial perturbations, seeking to certify that small input changes cannot flip a classifier's decision.

The deep connection between these two traditions is underappreciated and represents a major research opportunity. Both communities care about Lipschitz continuity: a function is K-Lipschitz if its output changes by at most K times the input change. Type-based sensitivity analysis assigns sensitivity types that track Lipschitz constants compositionally through program structure. Neural network robustness verification computes local Lipschitz bounds through layer-by-layer analysis of network architectures. The mathematical machinery is fundamentally the same; the difference lies in the target language (functional programs vs. neural network computation graphs) and the precision/scalability tradeoff.

Recent work on *down sensitivity* and related refinements shows that the PL community is developing increasingly nuanced notions of sensitivity that go beyond worst-case Lipschitz bounds. Meanwhile, the ML community has developed sophisticated certification techniques (abstract interpretation of neural networks, randomized smoothing, bound propagation) that could inform PL-side sensitivity analysis. A synthesis of these approaches, bringing type-theoretic compositionality to neural network certification and ML-scale techniques to general program analysis, is an exciting frontier.

## Key Research Questions

- **Unifying PL and ML robustness frameworks**: Can type-based sensitivity analysis scale to neural networks? Can neural network certification techniques handle general programs?
- **Beyond worst-case sensitivity**: Down sensitivity and other refinements capture more nuanced input-output relationships. What other sensitivity notions are useful, and how do they compose?
- **Sensitivity for higher-order programs**: Lipschitz continuity for higher-order functions requires metric spaces on function spaces. How do we define and track these?
- **Compositional certification**: Neural network robustness is typically verified monolithically. Can we develop compositional (layer-by-layer, module-by-module) certification that mirrors type-based compositionality?
- **Verified robustness training**: Can we use sensitivity analysis during training to produce models that are certifiably robust by construction?

## Paper Landscape

The papers here span the PL-ML boundary, and the most interesting insights come from reading them together.

**PL-side: Type-based sensitivity** is anchored by [[Type-based Sensitivity Analysis]], which develops a type system where types carry sensitivity annotations that track how function outputs depend on inputs. This is the foundational PL approach: compositionality comes from typing rules, and sensitivity bounds follow from type derivations. [[Beyond Local Sensitivity via Down Sensitivity]] refines this by introducing down sensitivity, a notion that provides tighter bounds than standard (up) sensitivity for certain function classes. The relationship between up and down sensitivity mirrors the gap between over- and under-approximation in abstract interpretation.

**PL-side: Program logic approach** is represented by [[Proving programs robust]], which uses program verification techniques (loop invariants, pre/postconditions) to prove robustness properties of imperative programs. This complements the type-based approach: where types provide compositional but potentially imprecise bounds, program logics can capture precise, context-sensitive robustness guarantees at the cost of automation.

**ML-side: Adversarial robustness** is covered by [[Towards Deep Learning Models Resistant to Adversarial Attacks]], which is the foundational PGD attack paper that established the threat model and defense paradigm for adversarial robustness. [[Adversarial Robustness of Supervised Sparse Coding]] examines robustness through the lens of sparse coding, connecting adversarial vulnerability to representation structure. [[Analytical bounds on local Lipschitz constants of ReLU networks]] provides the mathematical machinery for computing Lipschitz bounds on ReLU networks analytically, bridging the gap between the PL notion of Lipschitz continuity and the ML setting.

The critical bridge paper is [[Analytical bounds on local Lipschitz constants of ReLU networks]], which uses the same Lipschitz framework that [[Type-based Sensitivity Analysis]] works with but applies it to neural network architectures. Reading these two papers side by side reveals the shared mathematical structure and the potential for cross-pollination.

## Technical Evolution

```
Metric semantics for programming languages (Chaudhuri et al.)
    |
    +---> Type-based sensitivity
    |     [[Type-based Sensitivity Analysis]]
    |         |
    |         +---> Refined sensitivity notions
    |               [[Beyond Local Sensitivity via Down Sensitivity]]
    |
    +---> Program logic robustness
    |     [[Proving programs robust]]
    |
Adversarial examples discovery (Szegedy et al. 2014)
    |
    +---> Attack methodology
    |     [[Towards Deep Learning Models Resistant to Adversarial Attacks]]
    |
    +---> Certification techniques
    |     [[Analytical bounds on local Lipschitz constants of ReLU networks]]
    |
    +---> Representation-based analysis
          [[Adversarial Robustness of Supervised Sparse Coding]]

              === Bridge ===
    Type-based Lipschitz analysis <---> Neural network Lipschitz bounds
    (compositional, general programs)    (scalable, specific architectures)
```

The two traditions evolved independently but are converging. The PL side moved from simple sensitivity types to refined notions (down sensitivity). The ML side moved from empirical attacks to certified defenses. The Lipschitz constant is the meeting point: both communities compute it, just for different computational models.

## Your Research Angle

*Q: Position your work here. Key questions to answer:*
- *How does your type-system expertise apply to neural network robustness?*
- *Are you working on the PL side (extending sensitivity types), the ML side (certified defenses), or the bridge?*
- *What is the connection to your differential privacy work, if any?*
- *How does sensitivity analysis relate to your hyperproperty verification work? (Robustness is a hyperproperty!)*

## Open Problems & Future Directions

1. **Sensitivity types for neural network DSLs**: Designing a typed neural network language where the type system guarantees Lipschitz bounds compositionally, eliminating the need for post-hoc certification.
2. **Sensitivity-guided training**: Using type-based sensitivity analysis to guide gradient descent toward certifiably robust models during training, not just verifying robustness after the fact.
3. **Robustness as a hyperproperty**: Robustness is literally a 2-safety hyperproperty ("close inputs produce close outputs"). Connecting this MOC to [[Hyperproperty Verification]] could yield new verification techniques for both areas.
4. **Quantitative information flow via sensitivity**: Sensitivity bounds directly imply information flow bounds. This connects to differential privacy and quantitative hyperproperties.
5. **Robustness of program transformations**: When a compiler transforms a program, does it preserve sensitivity? This connects to translation validation and certified compilation.
6. **Higher-order sensitivity for reinforcement learning**: RL policies are higher-order (they map observations to action distributions). Sensitivity analysis for RL policies is largely unexplored.
