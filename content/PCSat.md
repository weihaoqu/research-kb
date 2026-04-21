---
tags:
  - tool
  - solver
  - formal-verification
date: 2026-04-07
related: "[[Relational Cell Morphing]], [[pfwCSP]]"
---

# PCSat

**PCSat** (Predicate Constraint Satisfiability solver) is a CEGIS-based constraint solver developed by **Hiroshi Unno** and collaborators. It is the solver we use for all relational cell morphing encodings.

## What it solves

PCSat solves **pfwnCSP** (predicate-typed first-order well-founded nondeterministic CSP), a constraint language that extends standard CHC with three predicate kinds:

| Kind | Symbol | Use |
|---|---|---|
| **Ordinary** predicates | $P$ | Standard inductive invariants (like CHC) |
| **Functional** predicates | $\mathit{Fn}$ | Force a unique witness for each input — used for prophecy variables, deterministic choices |
| **Well-founded** predicates | $\mathit{Wf}$ | Termination measures for liveness/cost |

It also supports **head-disjunction** (clause heads can be disjunctions of predicate atoms), which is essential for fairness constraints in async schedulers.

## Why we use PCSat (not Z3/Spacer/Eldarica)

- **Non-Horn disjunctive clauses** for fairness in the async scheduler are not supported by standard CHC solvers
- **Functional and well-founded predicates** are first-class, enabling clean encoding of prophecy variables and termination
- **CEGIS-based** synthesis lets us discover invariants without manual templates
- **Configurable templating** via `pcsat_tb_hyperprop2.json` (Levels 1–2) and `pcsat_tbq_ar.json` (Level 4 / strides) — the latter is 3–23× faster

## Limitations vs other solvers

| Aspect | PCSat | Spacer (used by [[HyHorn]]) |
|---|---|---|
| Theory of arrays | Not directly supported (we use cell morphing to encode without arrays) | Automated array theory queries |
| Quantified array invariant synthesis | Not directly supported, but cell morphing simulates it | Not supported |
| Disjunctive heads | Yes | No |
| Functional predicates | Yes | No |
| Well-founded predicates | Yes | No |

## Reference

- **CAV 2021**: Unno, Terauchi, Koskinen. *Constraint-based relational verification*. The pfwnCSP framework and PCSat solver.

## Local invocation

See `CLAUDE.md` in `relcm-claude` repo for solver commands. Two configs:

```bash
# Level 1/2 (sync, hyperprop2 config):
docker run --rm -v "$(pwd)":/root/coar/example coar:latest bash -c \
  "cd /root/coar && ./main.exe -v \
   -c config/solver/pcsat_tb_hyperprop2.json \
   -p pcsp example/<path>.clp"

# Level 4 (async / strides, tbq_ar config — 3-23× faster):
docker run --rm -v "$(pwd)":/root/coar/example coar:latest bash -c \
  "cd /root/coar && ./main.exe -v \
   -c config/solver/pcsat_tbq_ar.json \
   -p pcsp example/<path>.clp"
```

**Critical flags:** `-p pcsp` (lowercase, NOT pCSP), `-v` for verbose, binary is `./main.exe`.

## Result interpretation

- **sat** = invariant found (for direct goals: property verified)
- **unsat** = no invariant (for violation goals: bound HOLDS = verified)
- Violation goals (`c > bound`): **unsat** = bound verified
- Config change from sat → unsat is **not** a speedup — it's template incompleteness
- PCSat results are **nondeterministic** (CEGIS) — timings vary between runs
