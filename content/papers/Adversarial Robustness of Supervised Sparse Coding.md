---
title: "Adversarial Robustness of Supervised Sparse Coding"
authors: ["Jeremias Sulam", "Ramchandran Muthukumar", "Raman Arora"]
year: 2020
type: paper-conference
tags: [paper, adversarial-robustness]
status: unread
doi: 
url: https://papers.neurips.cc/paper_files/paper/2020/hash/170f6aa36530c364b77ddf83a84e7351-Abstract.html
created: 2026-04-18
---

# Adversarial Robustness of Supervised Sparse Coding

**Authors:** Jeremias Sulam, Ramchandran Muthukumar, Raman Arora
**Published:** 2020 | Advances in Neural Information Processing Systems
**Type:** paper-conference

**URL:** https://papers.neurips.cc/paper_files/paper/2020/hash/170f6aa36530c364b77ddf83a84e7351-Abstract.html

## Abstract

*No abstract available*

## Key Contributions

- Provides the first theoretical analysis of adversarial robustness specifically for supervised sparse coding models, bridging the gap between sparse representation theory and adversarial ML
- Derives conditions under which sparse coding classifiers are provably robust to adversarial perturbations, relating robustness to dictionary properties (coherence, sparsity level)
- Shows that sparsity itself acts as a regularizer against adversarial attacks -- sparser representations yield more robust classifiers
- Establishes connections between the stability of sparse recovery (e.g., RIP, coherence conditions) and adversarial robustness guarantees
- Provides both theoretical bounds and empirical validation on standard benchmarks (MNIST, CIFAR-10)

## Methodology

- Formulates adversarial robustness of sparse coding as a stability analysis problem: how much can the sparse code (and hence the classification) change under bounded input perturbations
- Leverages classical results from compressed sensing (RIP, mutual coherence) to bound the sensitivity of the LASSO/basis pursuit solutions to input perturbations
- Derives Lipschitz-type bounds on the mapping from input to sparse code, then propagates these through the linear classifier layer
- Compares theoretical predictions against empirical adversarial attack success rates using PGD and other standard attacks
- Contrasts robustness properties of sparse coding models against standard deep networks to highlight the structural advantages of sparsity

## Notes


## Gap Filled

- Fills a theoretical gap by connecting the well-studied stability of sparse recovery to the emerging field of adversarial robustness, showing sparsity provides inherent defenses
- Provides a principled alternative to empirical adversarial training by offering models with built-in robustness guarantees from their structure
- Complements Lipschitz-based robustness certification methods by offering a different lens (sparsity) for understanding network robustness

## Connections

- Related papers:
  - [[Analytical bounds on the local Lipschitz constants of ReLU networks]] -- complementary approach to robustness certification via Lipschitz analysis of standard deep networks
  - [[Towards Deep Learning Models Resistant to Adversarial Attacks]] -- foundational work on adversarial attacks (PGD) that this paper's empirical evaluation builds upon
  - [[Proving programs robust]] -- robustness verification from a program analysis perspective, different domain but related formal reasoning
- Related to my research: Tangential -- the verification of robustness properties connects to formal verification themes, and the mathematical framework (bounding sensitivity) parallels type-based sensitivity analysis

## Summary

