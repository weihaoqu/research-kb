---
tags: [research, concept, analysis, robustness, ML]
---

# Lipschitz Continuity

## Definition

A function $f : X \to Y$ between metric spaces is Lipschitz continuous with constant $L$ if $d_Y(f(x_1), f(x_2)) \leq L \cdot d_X(x_1, x_2)$ for all $x_1, x_2 \in X$. The smallest such $L$ is the Lipschitz constant. In verification and ML, Lipschitz continuity provides a quantitative bound on how much a function's output can change per unit change in input — a formal notion of *sensitivity*.

## Intuition

Lipschitz continuity says a function can't amplify differences faster than a fixed rate $L$. If $L = 2$, then moving the input by 1 moves the output by at most 2. A function with $L = 0$ is constant; $L = 1$ is non-expansive (like rounding); $L > 1$ amplifies. For neural networks, the Lipschitz constant of the entire network is the product of per-layer constants (for sequential architectures), which tells you the worst-case sensitivity to input perturbations — directly relevant to both robustness and generalization.

## Key Properties

- **Implies uniform continuity**: Every Lipschitz function is uniformly continuous (stronger than plain continuity)
- **Compositional**: $\text{Lip}(f \circ g) \leq \text{Lip}(f) \cdot \text{Lip}(g)$ — Lipschitz constants multiply under composition
- **Computable for piecewise-linear**: For ReLU networks, exact Lipschitz constant computation is NP-hard but can be bounded via spectral norms
- **Rademacher complexity bound**: Lipschitz constant of a model class controls its generalization gap
- **Limitations**: Lipschitz bounds are often loose (worst-case over all inputs); local Lipschitz constants can be much smaller than global

## Variants & Extensions

- **Local Lipschitz continuity**: Bound holds only in a neighborhood — relevant for local [[Adversarial Robustness]]
- **One-sided Lipschitz**: Different constants for expansion vs. contraction
- **Lipschitz regularization**: Training neural networks with Lipschitz constraints (spectral normalization, gradient penalty)
- **Lipschitz program analysis**: Static analysis to compute Lipschitz constants of imperative programs

## Used In

- [[Program Robustness]] — Lipschitz continuity is the formal backbone of program robustness
- [[Differential Privacy]] — sensitivity (= Lipschitz constant of the query function) determines the noise scale
- [[Adversarial Robustness]] — Lipschitz bounds certify robustness radii

## Related Concepts

- [[Program Robustness]] — Lipschitz programs are robust with quantitative guarantees
- [[Differential Privacy]] — DP calibrates noise to the Lipschitz constant (sensitivity) of the query
- [[k-safety Properties]] — Lipschitz continuity is a quantitative 2-safety property
