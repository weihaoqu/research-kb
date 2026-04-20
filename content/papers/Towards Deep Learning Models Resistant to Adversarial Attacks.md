---
title: "Towards Deep Learning Models Resistant to Adversarial Attacks"
authors: ["Aleksander Madry", "Aleksandar Makelov", "Ludwig Schmidt", "Dimitris Tsipras", "Adrian Vladu"]
year: 2019
type: article
tags: [paper, adversarial-robustness]
status: unread
doi: 10.48550/arXiv.1706.06083
url: http://arxiv.org/abs/1706.06083
created: 2026-04-18
---

# Towards Deep Learning Models Resistant to Adversarial Attacks

**Authors:** Aleksander Madry, Aleksandar Makelov, Ludwig Schmidt, Dimitris Tsipras, Adrian Vladu
**Published:** 2019
**Type:** article
**DOI:** 10.48550/arXiv.1706.06083
**URL:** http://arxiv.org/abs/1706.06083

## Abstract

Recent work has demonstrated that deep neural networks are vulnerable to adversarial examples---inputs that are almost indistinguishable from natural data and yet classified incorrectly by the network. In fact, some of the latest findings suggest that the existence of adversarial attacks may be an inherent weakness of deep learning models. To address this problem, we study the adversarial robustness of neural networks through the lens of robust optimization. This approach provides us with a broad and unifying view on much of the prior work on this topic. Its principled nature also enables us to identify methods for both training and attacking neural networks that are reliable and, in a certain sense, universal. In particular, they specify a concrete security guarantee that would protect against any adversary. These methods let us train networks with significantly improved resistance to a wide range of adversarial attacks. They also suggest the notion of security against a first-order adversary as a natural and broad security guarantee. We believe that robustness against such well-defined classes of adversaries is an important stepping stone towards fully resistant deep learning models. Code and pre-trained models are available at https://github.com/MadryLab/mnist_challenge and https://github.com/MadryLab/cifar10_challenge.

## Key Contributions

- Frames adversarial robustness as a robust optimization problem (min-max: minimize loss over worst-case adversarial perturbations), providing a principled and unifying theoretical framework
- Introduces Projected Gradient Descent (PGD) adversarial training, which remains one of the most widely used and effective defenses against adversarial examples
- Proposes the concept of "security against a first-order adversary" as a practical and meaningful threat model, arguing that resistance to PGD attacks is a strong empirical certificate of robustness
- Demonstrates that PGD-trained models achieve significantly improved robustness on MNIST and CIFAR-10 against a wide range of attacks, establishing key benchmarks for the field
- Shows empirically that the adversarial loss landscape has no loss-function-specific local maxima that PGD cannot find, suggesting PGD is a near-optimal first-order attack

## Methodology

- Formulates adversarial training as saddle-point optimization: the inner maximization finds the strongest adversarial perturbation within an ε-ball (L∞ norm), the outer minimization trains the network to be robust against it
- Uses multi-step PGD (iterative FGSM with random restarts) as the inner maximizer, replacing weaker single-step FGSM used in prior adversarial training
- Evaluates robustness on MNIST and CIFAR-10 using both white-box attacks (PGD with many restarts and steps) and transfer attacks from independently trained models
- Studies the loss landscape geometry empirically, showing that different random restarts of PGD converge to similar loss values, supporting the "no strong local maxima" hypothesis
- Increases network capacity (wider networks) to compensate for the harder learning problem that robust optimization introduces

## Notes


## Connections

- Directly relevant to [[Adversarial Robustness of Supervised Sparse Coding]], which studies robustness through the lens of sparse coding rather than robust optimization
- The robustness certification aspect connects to [[Analytical bounds on the local Lipschitz constants of ReLU networks]], which provides formal bounds on network sensitivity — a complementary approach to the empirical robustness studied here
- The sensitivity framing (how much outputs change with input perturbations) conceptually parallels [[Type-based Sensitivity Analysis]] and [[Proving programs robust]], though those operate in the program analysis domain rather than ML
- Relevant to Q's research on verification and security: adversarial robustness is fundamentally a verification problem (proving that no input perturbation changes the classification), connecting to formal methods

## Gap Filled

- Prior adversarial training methods (e.g., FGSM-based) were shown to give a false sense of security due to gradient masking; PGD training avoids this by using a strong multi-step attack during training
- Bridges the gap between ad hoc defense heuristics and principled robust optimization theory, giving the field a solid theoretical foundation
- Establishes that increased model capacity is necessary for robustness — standard-sized networks cannot simultaneously achieve high clean accuracy and adversarial robustness, resolving confusion in earlier work
- Provides the first practical defense methodology that withstands strong adaptive attacks, setting a credible baseline that subsequent work (certified defenses, randomized smoothing) aims to improve upon

## Summary

