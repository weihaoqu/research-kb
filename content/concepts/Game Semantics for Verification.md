---
tags: [research, concept, verification, semantics, game-theory]
---

# Game Semantics for Verification

## Definition

Game semantics models program behavior as a two-player game between Proponent (the program/system) and Opponent (the environment/context). A program's denotation is a strategy in this game — a function from Opponent's moves (inputs, callbacks, scheduling choices) to Proponent's moves (outputs, calls, responses). Verification problems become questions about strategies: safety = "does Proponent have a winning strategy?", while synthesis = "find a winning strategy for Proponent." This framework provides a compositional, fully abstract semantics for higher-order programs and naturally handles open programs and adversarial environments.

## Intuition

Think of running a program as a conversation between the program (Proponent) and its environment (Opponent). The program makes calls, the environment returns values; the environment invokes callbacks, the program responds. A game semantics model records all possible conversations (play sequences). Verifying the program means checking that *no matter what the Opponent says*, the Proponent's responses never violate the specification. This adversarial framing is why it's called a "game" — the program must be safe against all possible environments, like winning against all possible opponents.

## Key Properties

- **Full abstraction**: Game semantics achieves full abstraction for several languages (PCF, Idealized Algol) — two programs are equivalent iff they have the same game-semantic denotation
- **Compositionality**: Strategies compose via parallel composition + hiding — complex programs built from simple components
- **Handles higher-order**: Unlike first-order model checking, game semantics naturally models higher-order functions, callbacks, and open code
- **Decidability results**: For finitary fragments (e.g., Idealized Algol with finite data types), model checking becomes decidable (via visibly pushdown automata or Petri nets)
- **Limitations**: Full generality leads to undecidability; practical tools exist only for restricted fragments; scalability remains a challenge

## Variants & Extensions

- **Nominal game semantics**: Use name-generation to model references, local state, and generativity
- **Algorithmic game semantics**: Restrict to decidable fragments; model strategies as automata for automated verification
- **Game semantics for concurrency**: Extend to concurrent and distributed systems
- **Quantitative game semantics**: Add quantitative measures (cost, probability) to game interactions
- **Game-based synthesis**: Use the game framework to synthesize correct-by-construction programs

## Used In

- [[CEGAR]] — abstraction refinement can be viewed as a game between abstraction and counterexamples
- [[IC3-PDR]] — IC3's counterexample analysis has a game-theoretic flavor (blocking vs. reaching)

## Related Concepts

- [[Weakest Precondition]] — WP can be given game-semantic interpretations (angelic/demonic nondeterminism)
- [[Refinement Types]] — game semantics provides models for type systems with effects
- [[Hyperproperties]] — games over sets of plays connect to hyperproperty verification
- [[Constrained Horn Clauses]] — CHC solving can be viewed as a strategy synthesis problem in a two-player game
