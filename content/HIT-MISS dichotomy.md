---
tags:
  - cell-morphing
  - encoding
  - open-question
date: 2026-04-07
status: open question
related: "[[Relational Cell Morphing]], [[PCSat]]"
---

# HIT/MISS Dichotomy in Cell Morphing

## What it is

In [[Relational Cell Morphing]] (and the original cell morphing of Monniaux & Gonnord 2016), the loop step at iteration $i$ with distinguished cell $k$ splits into **two cases**:

- **HIT** ($i = k$): the concrete value at the distinguished cell is available in the predicate. The loop body uses $a_k$ (or $a_{k_1}, a_{k_2}$ in the relational case) directly.
- **MISS** ($i \ne k$): the value $A[i]$ is **not** part of the predicate's view. It is modeled as a fresh nondeterministic value, optionally constrained by the precondition (e.g., $A_1[i] \le A_2[i]$ for monotonicity).

## Why we need MISS in the encoding

Each pfwCSP/CHC clause uses **one instance** of the predicate $\mathit{Inv}(i, k, a_{k_1}, a_{k_2}, \ldots)$ in its body. So when the body talks about iteration $i$:

- If $i = k$, the predicate already contains the values at position $i$ (since $a_{k_1} = A_1[k] = A_1[i]$).
- If $i \ne k$, the predicate has values at position $k$, not $i$. The value $A[i]$ is not part of *this* predicate instance, so it must be re-introduced as a fresh nondeterministic variable.

## Hiroshi's question (2026-04-06)

> "In cell morphing, we use predicates such as $P(k, i, a_{k_1}, a_{k_2})$, where for all array indices $k$, the values $A_1[k]$ and $A_2[k]$ are related via $a_{k_1}$ and $a_{k_2}$. By taking $a_{k_1}$ and $a_{k_2}$ corresponding to $k = i$, we can retrieve the information about $A_1[i]$ and $A_2[i]$. From this perspective, the MISS case may simply not be used in the verification."

Hiroshi's view: at the **semantic level**, the predicate is universally quantified over $k$, so choosing $k = i$ recovers the values at the current iteration. The HIT/MISS split is a **clause-level encoding artifact**, not a fundamental feature of cell morphing.

## Open empirical question

If we encode the loop step using **two predicate instances** in a single clause body — one with the original $k$ and one with $k' = i$ — could we eliminate the MISS case?

```
Inv(k, i, ...) ∧ Inv(i, i, A_1[i], A_2[i], ...) ∧ i < n
  ⟹ Inv(k, i+1, ..., update_using_A_i_from_second_instance)
```

**Pros:**
- Simpler clause structure (one loop-step clause instead of two)
- Could enable tighter bounds where the precondition is too weak to recover MISS info
- Avoids the relational over-approximation needed at MISS positions

**Cons:**
- Multi-instance clauses may break PCSat's solving heuristics (CEGIS becomes harder)
- The two predicate instances are independent — there's no direct way to enforce "the second instance is at the same loop state but with a different distinguished cell"

## Empirical test plan

Worktree set up at `~/Desktop/relcm-hitmiss/` (branch `hiroshi-hitmiss`). Plan:

1. Take the simplest Level 1 example (ArrayMax monotonicity) and encode it without HIT/MISS, using two predicate instances per loop-step clause.
2. Run PCSat on the new encoding. Does it solve? How does the timing compare?
3. Repeat for relational cost example (CountPositive at Level 2).
4. If the alternative works, document the trade-offs.

## Status

- **2-page extended abstract**: HIT/MISS framing presented as clause-level artifact (Hiroshi's wording incorporated).
- **Full paper for POPL**: Extended discussion added with proof of relational constraint at MISS, plus the alternative-encoding hypothesis.
- **Empirical test**: pending. Q wants to actually test this.

## Reference

- Memory file: `~/.claude/projects/-Users-oreo-Desktop-relcm-array-paper-paper/memory/project_hiroshi_hitmiss_question.md`
