---
tags: [research, concept, privacy, verification, security]
---

# Differential Privacy

## Definition

A randomized mechanism $M : \mathcal{D} \to \mathcal{R}$ satisfies $(\epsilon, \delta)$-differential privacy if for all adjacent databases $d_1 \sim d_2$ (differing in one individual's data) and all measurable sets $S \subseteq \mathcal{R}$: $\Pr[M(d_1) \in S] \leq e^\epsilon \cdot \Pr[M(d_2) \in S] + \delta$. This bounds the influence of any single individual's data on the output distribution, providing a formal, composable privacy guarantee independent of auxiliary information.

## Intuition

DP says: whether or not *your* data is in the database, the output looks almost the same. An adversary observing the output can't tell if you participated. The $\epsilon$ parameter controls "how same" — small $\epsilon$ means strong privacy (outputs nearly identical), large $\epsilon$ means weak privacy. The mechanism achieves this by adding calibrated noise: the more sensitive the computation (how much one person's data could change the answer), the more noise you add. This is where [[Lipschitz Continuity]] enters — sensitivity *is* the Lipschitz constant of the query function.

## Key Properties

- **Composability**: Running $k$ DP mechanisms on the same data gives $(k\epsilon, k\delta)$-DP (basic composition); tighter bounds via advanced/optimal composition
- **Post-processing immunity**: Any function applied to the output of an $\epsilon$-DP mechanism is still $\epsilon$-DP (no information is created from nothing)
- **Quantitative 2-safety**: DP is a probabilistic, quantitative [[k-safety Properties|2-safety]] hyperproperty relating two adjacent-database executions
- **Noise calibration**: Laplace mechanism adds $\text{Lap}(\Delta f / \epsilon)$ noise where $\Delta f$ is the $L_1$-sensitivity
- **Limitations**: Utility degrades with stronger privacy; composition over many queries eventually erodes guarantees; floating-point implementations can violate theoretical guarantees

## Variants & Extensions

- **Pure DP**: $\delta = 0$; strictly stronger but limits mechanism design
- **Concentrated DP (zCDP)**: Tighter composition via Renyi divergence bounds
- **Local DP**: Each individual randomizes their own data before submission (no trusted curator)
- **Formal verification of DP**: Using [[Relational Hoare Logic]] (apRHL) in EasyCrypt/CertiPriv to machine-check DP proofs
- **DP-SGD**: Differentially private stochastic gradient descent for ML training

## Used In

- [[Relational Hoare Logic]] — approximate RHL (apRHL) is the proof system for DP
- [[Self-Composition]] — DP verification via composing two adjacent-input executions
- [[Lipschitz Continuity]] — sensitivity analysis is Lipschitz constant computation

## Related Concepts

- [[Hyperproperties]] — DP is a probabilistic hyperproperty
- [[k-safety Properties]] — DP is quantitative 2-safety
- [[Program Robustness]] — DP is robustness of output *distributions* to input changes
- [[Adversarial Robustness]] — DP training (DP-SGD) can improve adversarial robustness
