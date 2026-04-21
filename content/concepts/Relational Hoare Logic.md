---
tags: [research, concept, verification, logic, hyperproperties]
---

# Relational Hoare Logic

## Definition

Relational Hoare Logic (RHL) extends Hoare logic to reason about *pairs* of program executions simultaneously. Judgments take the form $\{P\}\ c_1 \sim c_2\ \{Q\}$, where $P$ and $Q$ are relational pre/postconditions over the states of both programs. RHL enables direct proofs of 2-safety properties (noninterference, equivalence, refinement) without reducing to single-execution reasoning. Introduced by Benton (2004) for simple imperative programs.

## Intuition

Standard Hoare logic says "if precondition holds before *one* run, postcondition holds after." RHL says "if a relational precondition holds about the *initial states of two runs*, then a relational postcondition holds about their *final states*." The key insight is that RHL rules are *relational-aware*: when both programs execute the same loop, you can reason about both loop bodies in lockstep, discovering relational invariants naturally. This is much more elegant than [[Self-Composition]], where you'd have to reconstruct the relational structure from a flat composed program.

## Key Properties

- **Structural alignment**: Rules exploit syntactic similarity — identical loops get a synchronized rule that naturally produces relational invariants
- **Soundness**: Derivable judgments are valid with respect to denotational/operational semantics
- **Relative completeness**: Complete relative to an oracle for the assertion language (analogous to standard Hoare logic)
- **Asymmetric rules**: Can reason about structurally *different* programs by falling back to one-sided rules
- **Limitations**: Requires manual alignment of program structure; automated inference of relational invariants remains challenging

## Variants & Extensions

- **Probabilistic RHL (pRHL)**: Lifts to probabilistic programs via coupling-based reasoning; foundation of CertiCrypt and EasyCrypt for cryptographic proofs
- **Approximate RHL (apRHL)**: Weakens postcondition to approximate coupling; used for [[Differential Privacy]] verification
- **Cartesian Hoare Logic (CHL)**: Generalizes to k programs for [[k-safety Properties]]
- **Relational Separation Logic**: Extends with frame rule for heap-manipulating programs
- **Quantitative RHL**: Postconditions express bounds on output distance, not just equality

## Used In

- [[k-safety Properties]] — RHL (and CHL) are the native proof systems for k-safety
- [[Differential Privacy]] — apRHL is the standard logic for DP verification (EasyCrypt)
- [[Self-Composition]] — RHL is the principled alternative to self-composition

## Related Concepts

- [[Hyperproperties]] — RHL targets the 2-safety (and k-safety) fragment
- [[Weakest Precondition]] — RHL can be given weakest-precondition semantics
- [[Refinement Types]] — relational refinement types combine RHL with type systems
- [[Program Robustness]] — quantitative RHL for continuity/robustness properties
