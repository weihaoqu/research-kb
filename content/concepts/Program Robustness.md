---
tags: [research, concept, verification, robustness, quantitative]
---

# Program Robustness

## Definition

Program robustness is the property that small perturbations to a program's inputs produce correspondingly small changes in its outputs — a quantitative continuity guarantee. Formally, a program $P$ is $(\epsilon, \delta)$-robust if for all inputs $x_1, x_2$ with $d(x_1, x_2) \leq \epsilon$, we have $d(P(x_1), P(x_2)) \leq \delta$. This generalizes functional correctness (Boolean) to quantitative reasoning about how programs behave under uncertainty, measurement error, or adversarial perturbation.

## Intuition

Most real-world programs operate on imprecise data — sensor readings, floating-point approximations, user inputs with noise. Robustness asks: "if my input is slightly wrong, is my output slightly wrong or catastrophically wrong?" A robust program degrades gracefully; a non-robust one might produce wildly different outputs for nearly identical inputs. This is the program analysis analog of [[Lipschitz Continuity]] from analysis — bounding the "slope" of the input-output function.

## Key Properties

- **Quantitative 2-safety**: Robustness is a [[k-safety Properties|2-safety]] hyperproperty — it relates pairs of executions with nearby inputs
- **Verifiable via self-composition**: Can be reduced to safety via [[Self-Composition]] with a quantitative postcondition
- **Metric-dependent**: The notion depends on the choice of distance metrics on inputs and outputs
- **Compositional**: Sequential composition of $L_1$-Lipschitz and $L_2$-Lipschitz programs yields $L_1 \cdot L_2$-Lipschitz
- **Limitations**: Undecidable in general for Turing-complete languages; practical analysis requires abstractions or restrictions on the program class

## Variants & Extensions

- **$\epsilon$-robustness**: Simplified Boolean version — output is *identical* for inputs within $\epsilon$ (used in [[Adversarial Robustness]])
- **Probabilistic robustness**: Output *distributions* are close (connects to [[Differential Privacy]])
- **Algorithmic stability**: Robustness of learning algorithms — small changes to training data yield similar models
- **Continuity analysis**: Static analysis to prove programs are continuous (weaker than Lipschitz)

## Used In

- [[Self-Composition]] — robustness verified by composing with a nearby-input copy
- [[Relational Hoare Logic]] — quantitative RHL for robustness proofs
- [[Differential Privacy]] — DP mechanisms are designed to be robust to individual data changes

## Related Concepts

- [[Lipschitz Continuity]] — the mathematical formalization of bounded sensitivity
- [[k-safety Properties]] — robustness is a quantitative 2-safety property
- [[Hyperproperties]] — robustness is a quantitative hyperproperty
- [[Adversarial Robustness]] — robustness specialized to ML classifiers under adversarial perturbation
