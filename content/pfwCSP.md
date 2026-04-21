---
tags:
  - logic
  - constraint-language
  - formal-verification
date: 2026-04-07
related: "[[PCSat]], [[Relational Cell Morphing]]"
---

# pfwCSP / pfwnCSP

**pfwCSP** = **p**redicate-typed **f**irst-order **w**ell-founded **C**onstraint **S**atisfiability **P**roblem.
**pfwnCSP** = the version with **n**ondeterminism (used by [[PCSat]]).

It is an **extension of CHC** with the following features:

## Extensions over standard CHC

1. **Predicate kinds beyond ordinary**: ordinary, functional, well-founded
2. **Head-disjunction**: clause heads can be disjunctions of predicate atoms (essential for fairness in async schedulers)
3. **First-order constraints** in clause bodies (linear arithmetic, etc.)

## Why these extensions matter for relational verification

| Feature | Use in [[Relational Cell Morphing]] |
|---|---|
| **Functional predicates** | Encode prophecy variables; force unique witness for $d_0$ guess |
| **Well-founded predicates** | Termination measures (used to fix the async vacuity bug) |
| **Head-disjunction** | Fairness clause: at least one of TT/TF/FT/FF must fire |
| **Ordinary predicates** | Standard inductive invariants |

## Relation to CHC

- **Standard CHC** (Constrained Horn Clauses): single ordinary predicate kind, no disjunctive heads, body has FO constraints + predicate atoms.
- **pfwCSP** strictly extends CHC: every CHC instance is a pfwCSP instance.
- Solvers like Z3/Spacer/Eldarica handle CHC but not pfwCSP's extensions.
- [[PCSat]] is the only solver we know of that handles pfwCSP natively.

## Reference

- **Unno, Terauchi, Koskinen (CAV 2021)**: *Constraint-based relational verification*. Defines pfwnCSP and the PCSat solver.

## Note on naming

- The name appears variously as "pfwnCSP" (with `n` for nondeterminism), "pfwCSP" (without), or "PfwnCSP" in different papers.
- In our extended abstract we use **pfwCSP** for brevity.
- In the full paper we use **pfwnCSP** to emphasize nondeterminism.
