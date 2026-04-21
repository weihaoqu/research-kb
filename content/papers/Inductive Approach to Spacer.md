---
title: "Inductive Approach to Spacer"
authors: ["Takeshi Tsukada", "Hiroshi Unno"]
year: 2024
type: article-journal
tags: [paper]
status: unread
doi: 10.1145/3656457
url: https://dl.acm.org/doi/10.1145/3656457
created: 2026-04-18
---

# Inductive Approach to Spacer

**Authors:** Takeshi Tsukada, Hiroshi Unno
**Published:** 2024 | Proc. ACM Program. Lang.
**Type:** article-journal
**DOI:** 10.1145/3656457
**URL:** https://dl.acm.org/doi/10.1145/3656457

## Abstract

The constrained Horn clause satisfiability problem is at the core of many automated verification methods, and Spacer is one of the most efficient solvers of this problem. The standard description of Spacer is based on an abstract transition system, dividing the whole procedure into small rules. This division makes individual rules easier to understand but, conversely, makes it difficult to discuss the procedure as a whole. As evidence of the difficulty in understanding the whole procedure, we point out that the claimed refutational completeness actually fails for several reasons, some of which were not present in the original version and subsequently added. It is also difficult to grasp the differences between Spacer and another procedure, such as GPDR.This paper aims to provide a better understanding of Spacer by developing a Spacer-like procedure defined by structural induction. We first formulate the problem to be solved inductively, then give its naive solver and transform it to obtain a Spacer-like procedure. Interestingly, our inductive approach almost unifies Spacer and GPDR, which differ in only one respect in our understanding. To demonstrate the usefulness of our inductive approach in understanding Spacer, we examine Spacer variants in the literature in terms of inductive procedures and discuss why they are not refutationally complete and how to fix them. We also implemented the proposed procedure and evaluated it experimentally.

## Key Contributions

- Provides a novel reformulation of the Spacer CHC solver as a structurally inductive procedure, replacing the standard abstract-transition-system description with a more compositional and analyzable formulation
- Identifies and documents several bugs in the claimed refutational completeness of Spacer, some introduced after the original version — serving as a cautionary tale about the difficulty of understanding transition-system-based solver descriptions
- Nearly unifies Spacer and GPDR under a single inductive framework, showing they differ in only one design choice — clarifying a longstanding confusion in the CHC solving community
- Implements the proposed inductive procedure and provides experimental evaluation demonstrating competitive performance

## Methodology

- Formulates the CHC satisfiability problem as a structurally inductive problem over the clause structure, then derives a naive recursive solver
- Systematically transforms the naive solver via memoization, lemma learning, and under-approximation lifting to obtain a Spacer-like procedure
- Analyzes existing Spacer variants from the literature through the lens of the inductive framework, precisely pinpointing where and why refutational completeness breaks
- Experimental comparison against Z3's Spacer implementation on standard CHC benchmarks

## Notes

- This paper is essential reading for anyone implementing or extending CHC solvers — the inductive view makes it much easier to reason about correctness and completeness
- The unification of Spacer and GPDR is a clean intellectual contribution that simplifies the landscape of PDR-style CHC solving

## Gap Filled

- Fills the understanding gap between the operational description of Spacer (as an abstract transition system with many small rules) and a high-level algorithmic understanding of what the solver actually computes
- Prior descriptions made it hard to verify correctness or compare with GPDR; this paper provides a framework where both are derivable and their differences are isolated
- Addresses the open question of Spacer's refutational completeness by identifying precise failure points and proposing fixes

## Connections

- Related papers: [[On Solving Universally Quantified Horn Clauses]] (foundational CHC solving work by Bjorner/McMillan/Rybalchenko — Spacer builds on these ideas), [[Catamorphic Abstractions for Constrained Horn Clause Satisfiability]] (alternative CHC solving strategy via abstraction)
- Related to my research: Directly relevant to CHC solving infrastructure; understanding Spacer's internals is critical for anyone building verification tools on top of CHC solvers

## Summary

