---
tags:
  - cell-morphing
  - mechanism
  - terminology
date: 2026-04-07
related: "[[Relational Cell Morphing]], [[PCSat]], [[pfwCSP]], [[HIT-MISS dichotomy]]"
aliases: ["PickK", "cell reselection", "dynamic cell selection"]
---

# Cell Re-selection

> **Naming note**: Cell re-selection was previously called **PickK** (and the predicate is still called `PickK` in formal encodings). Hiroshi Unno's advisor feedback (2026-04-06) suggested the more descriptive name "cell re-selection" for prose. The 2-page extended abstract and POPL full paper now use this name.

## What it does

Cell re-selection is the [[Relational Cell Morphing]] mechanism that **dynamically re-selects the tracked distinguished cell during execution**, instead of fixing a single $k$ at the start of the loop.

**Why it's needed**: For relational cost bounds, knowing how many positions the two arrays agree on (call this $d_0$) is what determines the bound. A fixed $k$ discovers at most one such position. Cell re-selection lets the solver discover up to $d_0$ equal positions during the search phase, then "settle" on a fixed $k$ for the rest of the loop.

## Two phases

| Phase | Condition | Behavior |
|---|---|---|
| **Searching** | $d < d_0$ | Set $k' = i$ (inspect each position to find equal cells) |
| **Settled** | $d \ge d_0$ | Keep $k' = k$ (the distinguished cell is now fixed) |

The discovered count $d$ increments at each searching-phase HIT where $A_1[i] = A_2[i]$.

## Encoding (PCSat / pfwCSP)

The mechanism is implemented as an **ordinary predicate** in [[pfwCSP]]:

```
PickK(state, k') ← Inv(state) ∧ i < n ∧ d < d0 ∧ k' = i      -- searching
PickK(state, k') ← Inv(state) ∧ d ≥ d0       ∧ k' = k        -- settled
```

It must be an **ordinary predicate** (not functional), because PCSat needs the solver to choose between the two clauses based on the counter $d$.

## When to use cell re-selection

| Property | Need re-selection? |
|---|---|
| Monotonicity, robustness, sensitivity, NI | No — fixed $k$ suffices ([[Relational Cell Morphing]] Level 1) |
| Relational cost in lockstep programs | Yes — Level 2 |
| Relational cost with different loop strides | Yes — Level 3 (renamed from Level 4 in 2-page abstract) |

## Combined with prophecy variable $d_0$

Cell re-selection alone is not enough — we also need a **universally quantified prophecy variable** $d_0$ that "guesses" the number of equal positions in advance. The bound $c \le n - d_0$ is then established **for all $d_0$ simultaneously**.

The prophecy comes from [[Counterexample-guided prophecy (Mann22)]] (TODO: create page).

## Historical PickK notes (working journal)

These are the original research notes when the mechanism was called PickK:

- [[PickK_summary_for_collaborators]] — original explanation written for the team
- [[PickK_prophecy_exploration_summary]] — prophecy variable + PickK design
- [[pickk_scope_summary]] — when does PickK help?
- [[a note on relational cell morphing]] — Q's working notes
- [[02_countpositive_pickk]] — first PickK encoding
- [[03_countinrange]], [[05_inplacemap]], [[07_arraysum]] — Level 2 examples
- [[09_stride12_async]] — async variant motivation

## Open question

See [[HIT-MISS dichotomy]] — Hiroshi raised whether cell re-selection's two-phase encoding (and the HIT/MISS dichotomy more broadly) is fundamental or a clause-level encoding artifact.
