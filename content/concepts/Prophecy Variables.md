---
tags: [research, concept, verification, temporal-reasoning]
---

# Prophecy Variables

## Definition

Prophecy variables are auxiliary variables that capture *future* values of a computation, enabling forward-reasoning proof systems to handle properties that depend on how a program will behave later. They are the dual of history variables (which record past values). A prophecy variable nondeterministically guesses a future value at introduction and is later constrained to match the actual outcome, turning backward-looking reasoning into a forward proof obligation.

## Intuition

Imagine proving a program correct, but the invariant you need at line 5 depends on what happens at line 50. Normally you'd need backward reasoning. A prophecy variable lets you "predict" the line-50 outcome at line 5 by introducing a nondeterministic guess, then adding a runtime check at line 50 that the guess was correct. If you can prove safety for *all* possible guesses, you've covered all executions. It's like writing the answer to a test question before reading it, then verifying your answer matches.

## Key Properties

- **Soundness**: Adding prophecy variables preserves the set of reachable states (modulo the auxiliary state) — no spurious behaviors are introduced
- **Completeness (relative)**: Prophecy variables + history variables make Hoare-style reasoning relatively complete for many temporal properties
- **Existential nondeterminism**: The guess is existentially quantified — you must *find* a correct prediction, not prove all predictions work
- **Refinement proofs**: Essential for simulation-based refinement proofs where the abstract specification makes choices that the concrete implementation resolves later
- **Limitations**: Finding the right prophecy variable is undecidable in general; requires insight into the program's future behavior

## Variants & Extensions

- **Angelic prophecy variables**: Used in angelic verification where the verifier *chooses* favorable future values
- **Prophecy for hyperproperties**: Extended to predict values across multiple executions for relational reasoning
- **Stuttering prophecy**: Handle stuttering steps in refinement proofs between systems with different granularity

## Used In

- [[Self-Composition]] — prophecy can enable self-composition by predicting outputs of the second execution
- [[k-safety Properties]] — prophecy variables align multiple executions for k-safety verification

## Related Concepts

- [[Weakest Precondition]] — WP naturally handles "future" by computing backward; prophecy enables forward alternatives
- [[Relational Hoare Logic]] — prophecy variables can be encoded in relational assertions
- [[Hyperproperties]] — prophecy is key for reducing hyperproperties to trace properties
- [[Cell re-selection]] — uses prophecy for d0 guessing (nondeterministic prediction of the next distinguished cell)
- [[PCSat]] — supports functional predicates that encode prophecy-style reasoning
