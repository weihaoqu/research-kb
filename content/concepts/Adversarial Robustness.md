---
tags: [research, concept, ML, robustness, verification, security]
---

# Adversarial Robustness

## Definition

Adversarial robustness is the property that a machine learning model's predictions are invariant (or approximately invariant) under small, adversarially chosen input perturbations. Formally, a classifier $f$ is locally robust at input $x$ with radius $\epsilon$ under norm $\|\cdot\|_p$ if $f(x') = f(x)$ for all $x'$ with $\|x - x'\|_p \leq \epsilon$. The study of adversarial robustness connects deep learning reliability to formal verification, as certifying robustness reduces to solving constrained optimization or reachability problems over neural network computation graphs.

## Intuition

An adversarial example is an input that looks identical to a human but fools the model — think of an image of a stop sign with an imperceptible noise pattern that makes the classifier say "speed limit." Adversarial robustness asks: can we *guarantee* that no such perturbation exists within a ball of radius $\epsilon$? This is fundamentally a verification problem: enumerate (or bound) all possible outputs of a neural network over a continuous input region. The connection to [[Program Robustness]] is direct — a neural network is a program, and robustness is quantitative continuity.

## Key Properties

- **2-safety**: Local robustness is a [[k-safety Properties|2-safety]] property — it relates pairs of nearby inputs
- **NP-hard for ReLU networks**: Exact verification of robustness is NP-hard (via reduction from satisfiability)
- **Sound but incomplete certification**: Practical verifiers (interval bound propagation, abstract interpretation, SDP relaxations) provide sound certificates but may fail to certify truly robust inputs
- **Attack-defense gap**: Empirical attacks (PGD, AutoAttack) provide lower bounds on robustness; certified defenses provide upper bounds; the gap remains significant
- **Limitations**: Certified radii are typically small; robustness-accuracy tradeoff appears fundamental; $\ell_p$ threat models may not capture real-world adversaries

## Variants & Extensions

- **Certified defenses**: Randomized smoothing (provides $\ell_2$ certificates for any base classifier), interval bound propagation, Lipschitz-bounded networks
- **Semantic robustness**: Invariance under meaningful transformations (rotation, brightness) rather than $\ell_p$ perturbations
- **Distributional robustness**: Robustness to shifts in the data distribution, not just individual perturbations
- **Verified training**: Train networks to be certifiably robust by incorporating verification bounds into the loss

## Used In

- [[Lipschitz Continuity]] — Lipschitz bounds on network layers certify robustness radii
- [[Program Robustness]] — adversarial robustness is program robustness specialized to neural networks

## Related Concepts

- [[k-safety Properties]] — local robustness is a 2-safety property
- [[Hyperproperties]] — robustness as a hyperproperty
- [[Differential Privacy]] — DP-SGD training can improve adversarial robustness (certified via DP guarantees)
- [[Lipschitz Continuity]] — Lipschitz constant bounds worst-case adversarial sensitivity
- [[CEGAR]] — some neural network verifiers use CEGAR-style refinement
