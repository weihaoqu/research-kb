---
title: "Catamorphic Abstractions for Constrained Horn Clause Satisfiability"
authors: ["Emanuele De Angelis", "Fabio Fioravanti", "Alberto Pettorossi", "Maurizio Proietti"]
year: 2025
type: article-journal
tags: [paper, CHC, program-analysis]
status: unread
doi: 10.1017/S147106842400019X
url: http://arxiv.org/abs/2408.06988
created: 2026-04-18
---

# Catamorphic Abstractions for Constrained Horn Clause Satisfiability

**Authors:** Emanuele De Angelis, Fabio Fioravanti, Alberto Pettorossi, Maurizio Proietti
**Published:** 2025 | Theory and Practice of Logic Programming
**Type:** article-journal
**DOI:** 10.1017/S147106842400019X
**URL:** http://arxiv.org/abs/2408.06988

## Abstract

Catamorphisms are functions that are recursively defined on list and trees and, in general, on Algebraic Data Types (ADTs), and are often used to compute suitable abstractions of programs that manipulate ADTs. Examples of catamorphisms include functions that compute size of lists, orderedness of lists, and height of trees. It is well known that program properties specified through catamorphisms can be proved by showing the satisfiability of suitable sets of Constrained Horn Clauses (CHCs). We address the problem of checking the satisfiability of those sets of CHCs, and we propose a method for transforming sets of CHCs into equisatisfiable sets where catamorphisms are no longer present. As a consequence, clauses with catamorphisms can be handled without extending the satisfiability algorithms used by existing CHC solvers. Through an experimental evaluation on a non-trivial benchmark consisting of many list and tree processing algorithms expressed as sets of CHCs, we show that our technique is indeed effective and significantly enhances the performance of state-of-the-art CHC solvers.

## Key Contributions

- Proposes a method to eliminate catamorphisms (recursive fold-like functions over ADTs) from CHC systems by transforming them into equisatisfiable catamorphism-free CHCs, enabling existing solvers to handle ADT properties without solver modifications
- Demonstrates that properties specified via catamorphisms (e.g., list length, sortedness, tree height) can be verified by reducing to standard integer/Boolean CHC satisfiability
- Provides a general transformation framework that works for arbitrary catamorphisms over lists, trees, and other algebraic data types — not limited to specific abstraction functions
- Shows significant experimental improvements: state-of-the-art CHC solvers (Eldarica, Spacer, Golem) solve substantially more benchmarks after the catamorphism-elimination transformation
- Establishes equisatisfiability of the transformation, meaning the approach is both sound and complete relative to the original CHC encoding

## Methodology

- Defines catamorphisms formally as CHC predicates with recursive structure over ADTs and identifies syntactic patterns amenable to elimination
- Performs clause-level transformations that replace catamorphism predicates with equivalent integer/Boolean constraints, propagating the abstraction through the CHC system
- Evaluates on a benchmark suite of list and tree processing algorithms (sorting, searching, insertion, balancing) encoded as CHCs with catamorphic specifications
- Compares solver performance (Eldarica, Spacer, Golem) on original vs. transformed CHC systems, measuring both solvability and runtime
- Implements the transformation as a preprocessing step, making it composable with any downstream CHC solver

## Notes


## Gap Filled

- CHC solvers previously struggled with ADT-level reasoning because their underlying SMT solvers lack native catamorphism support; this work eliminates that barrier via preprocessing
- Fills the gap between high-level program specifications using recursive properties (sortedness, size bounds) and the integer-arithmetic fragments that CHC solvers handle well
- Provides a principled alternative to ad-hoc ADT encodings that prior work used on a case-by-case basis

## Connections

- Related papers: [[An encoding of array verification problems into array-free Horn clauses]], [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]], [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]], [[Inductive Approach to Spacer]]
- Related to my research: Core CHC research — the catamorphism elimination technique directly extends the expressiveness of CHC-based program verification, relevant to your work on type systems and program analysis over structured data

## Summary

