---
title: "Transformations for Verifying Programs with Heap-Allocated Data Structures"
authors: ["Zafer Esen"]
year: 2025
type: thesis
tags: [paper, CHC, verification, program-analysis]
status: unread
doi:
url: http://urn.kb.se/resolve?urn=urn:nbn:se:uu:diva-442412
created: 2026-04-19
---

# Transformations for Verifying Programs with Heap-Allocated Data Structures

**Authors:** Zafer Esen
**Published:** 2025 | Uppsala University (Dissertation)
**Type:** thesis
**URL:** http://urn.kb.se/resolve?urn=urn:nbn:se:uu:diva-442412

## Abstract

Digital Comprehensive Summaries of Uppsala Dissertations from the Faculty of Science and Technology 2541. Develops program transformations that reduce verification of heap-manipulating programs to simpler, heap-free verification problems, enabling the use of standard CHC solvers.

## Key Contributions

- Develops source-to-source program transformations that abstract away heap operations, producing equivalent array-based or scalar programs amenable to existing CHC solvers
- Addresses the fundamental challenge of automatically verifying programs that use pointers, linked lists, and other heap-allocated data structures without requiring specialized heap-aware solvers
- Extends the transformation-based verification approach (in the tradition of cell morphing) to richer heap structures beyond simple arrays
- Contributes to the Uppsala verification group's line of work on making CHC-based verification practical for real-world programs

## Methodology

- Source-to-source program transformations to abstract heap operations into array or scalar equivalents
- Builds on cell morphing and related heap-to-array encoding techniques
- Transformed programs are verified using existing CHC solvers (e.g., Eldarica, Spacer) without native heap support
- Proves correctness of transformations (the abstracted program preserves relevant safety properties)

## Notes

- This entry was originally imported with incorrect metadata (title: "Multiscale Modeling in Systems Biology" by Coulier). The actual content is Esen's 2025 Uppsala dissertation on heap verification.

## Gap Filled

- Bridges the gap between verification tools that only handle scalar/array programs and the reality that most software uses heap-allocated data structures
- Program transformation approaches avoid building specialized heap-aware solvers, instead reusing mature CHC/SMT infrastructure
- Addresses the practical bottleneck that heap reasoning is one of the hardest aspects of automated program verification

## Connections

- Related papers: [[Cell Morphing- From Array Programs to Array-Free Horn Clauses]] (closely related: transforms array programs to array-free CHCs), [[A simple abstraction of arrays and maps by program translation]] (array abstraction via translation), [[Finding Universally Quantified Heap Invariants by Horn Clause Transformations]] (heap invariant generation via CHC transformations — same research group), [[Data Abstraction- A General Framework to Handle Program Verification of Data Str]] (unifying framework for data structure verification)
- Related to my research: Directly relevant to CHC-based verification of heap programs; the transformation-based approach aligns with reducing complex verification problems to CHC satisfiability

## Summary

