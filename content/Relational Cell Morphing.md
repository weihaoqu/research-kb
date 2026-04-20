---
tags:
  - research
  - formal-verification
  - cell-morphing
date: 2026-03-21
updated: 2026-04-07
status: active
venue: ARRAY 2026 (extended abstract submitted), POPL 2027 (full paper in prep)
repo: https://github.com/weihaoqu/RHL-with-arrays
---

# Relational Cell Morphing

Verify relational properties of array programs by encoding them as **pfwCSP** (an extension of CHC with head-disjunction and well-foundedness) and solving with **[[PCSat]]**. The core abstraction: track a small number of distinguished array cells symbolically through two parallel program executions.

> **Terminology update (2026-04-07):** The mechanism formerly called **PickK** is now called **cell re-selection** in prose, with `PickK` retained as the predicate name in formal encodings. See [[HIT-MISS dichotomy]] for the encoding-level discussion.

## Framework Hierarchy (4 Levels)

```
Level 1: Fixed k (no PickK) — Sync or Async
  → Robustness, monotonicity, TI-NI, quantitative TI-NI
  → 15+ verified encodings. Best: 0.6s – 13s

Level 2: Sync + PickK + Prophecy d0
  → Cost bounds: c ≤ f(n − d0)
  → 10+ verified encodings. Best: 1.4s – 1min

Level 3: Async + PickK separate (OLD) → consistently >3hr timeout

Level 4: Async + Merged Scheduler (NEW)
  → PickK baked into SchTT_search/SchTT_settled
  → 10+ verified encodings. Speedup over Level 3: 240× – 2400×
```

## Key Results

### CAV 2021 Conversions (Level 1)
4 scalar benchmarks converted to real array programs. Up to **59× faster** than originals.
- ArrayInsert: 2s (was 118.7s)
- ArrayRangeSum: 13s (was 337.6s)
- HalfSquareNI: 0.6s (was 11.9s)
- 3 **new properties** the scalar versions cannot express

### Phase 2 Cost Analysis (Level 2)
7 verified sync PickK encodings: CountPositive → InplaceMap → ArraySum mixed → Robust TI-NI + PickK.

### Merged Scheduler (Level 4)
10+ verified async encodings with **240×–2400× speedup** over Level 3.
- 7 stride patterns (1v2 through 3v4)
- Mutable arrays + strides
- Heterogeneous programs
- REPAC general logic formalized

### Information Flow (Levels 1–4)
5 candidates covering monotone leakage, bounded leakage, quantitative branch indistinguishability, access control observation gap.

### New Examples (14 additional)
- CompressPositive, ClampPositive, CountGreater (anticommutativity)
- Multi-array cell morphing (up to 4 arrays, 19 vars)
- Real-world: sensor anomaly, edge detection, database join, packet classification
- KestRel equivalence, complementary counting

### Array GNI (Candidate E)
- First verified array GNI: 6 predicate kinds, 13 vars
- Scalability boundary at 7 predicates (FN_R OOM)

## 10 Property Classes Verified

1. **Robustness**: |out1 − out2| ≤ K·ε
2. **Monotonicity**: A1[i] ≤ A2[i] ⟹ out1 ≤ out2
3. **Sensitivity**: ||A1−A2||₀ = 1 ⟹ ||out1−out2||₁ ≤ S
4. **Commutativity**: swap(A, j, k) ⟹ f(A) = f(A')
5. **TI-NI**: y1 = y2 regardless of secret h
6. **Quantitative TI-NI**: |y1−y2| ≤ 2n·ε
7. **Relational cost**: c ≤ n − d0 (with PickK + prophecy)
8. **Information flow**: monotone leakage, bounded leakage
9. **Program equivalence**: y1 = y2 via async scheduler
10. **Array GNI**: ∀∃ with cell morphing

## Key Techniques

| Technique | Impact |
|---|---|
| **Shared ak** (A1==A2) | −2 variables |
| **Delta formulation** (d = c1−c2) | Implicit correlation, kills scheduler |
| **Correlated MISS** (!b1' or b2') | Enables ordering properties |
| **Counter-bound hints** | 17× speedup |
| **Merged scheduler** | 240×–2400× over Level 3 |
| **Deterministic MISS** | Removes nondeterminism for lower bounds |
| **Termination LBs** | Fixes async vacuity bug |

## Soundness Fix

Async encodings with guard-based transitions can be **vacuously true** — the solver avoids terminal states when one run finishes first. Fix: add termination progress lower bounds.

See: [[SOUNDNESS_FIX_NOTE]]

## Related Papers Analyzed

- **KestRel** (OOPSLA 2025): E-graph alignment for relational verification
- **HyHorn** (ESOP 2024): Hyperproperty verification as CHC satisfiability — closest approach
- **ForEx** (2024): Automated verification of hyperliveness (∀ᵏ∃ˡ)

## Repos

- Working repo: `weihaoqu/relcm-claude` (private)
- Shared repo: [[https://github.com/weihaoqu/RHL-with-arrays|weihaoqu/RHL-with-arrays]] → `cell-morphing/` folder
- Key doc: `cell-morphing/report/research_scope.md`

## Decision Tree

```
Does the property depend on array values?
├─ NO → CAV21 scheduler only
└─ YES
   ├─ Bound from ONE position? → Level 1 (fixed k)
   └─ Bound from d0 positions?
      ├─ Single counter works? → Level 2 (sync + PickK)
      └─ Different loops? → Level 4 (merged scheduler)
```

## Open Directions

- Combined output + cost in one encoding
- Cross-epoch correlation (sum equality across different iteration patterns)
- Multiple distinguished cells (cell re-selection with multiple $k$'s)
- ADT extensions beyond arrays (kvstore, list, bst)
- Idempotence, anticommutativity, refinement (from KestRel)
- ∀∃ properties with FN_R (scaling past 7 predicates)
- **[[HIT-MISS dichotomy]]** — empirically test whether the MISS case is necessary or can be eliminated via multi-instance encoding (Hiroshi's question, 2026-04-06)

## Knowledge Base

- [[PCSat]] — the solver
- [[pfwCSP]] — the constraint language ([[PCSat]] solves this)
- [[HIT-MISS dichotomy]] — encoding-level discussion + open empirical question

## Paper Status (2026-04-07)

- **ARRAY 2026 extended abstract** (2 pages): finalized, submitted version in `~/Desktop/relcm-array-paper/paper/extendabstract/`
- **POPL 2027 full paper** (12 pages): in progress, updated with Hiroshi feedback
- Recent updates from Hiroshi:
    - **PickK** renamed to **cell re-selection** in prose (predicate name kept as PickK)
    - **HyHorn** clarified: uses Spacer backend; Spacer doesn't synthesize quantified array invariants
    - **cav21** distinguished as [[pfwCSP]]-based, not pure CHC
    - **Beutner 2024** reclassified as proof-derivation (not CHC-based)
    - **Unit cost assumption** for $f$ in InplaceMap example
    - **HIT/MISS clause-level remark** added to the introduction
    - **$n, d_0$ intuition** explained ($n$ = array length, $d_0$ = agreement count, $n - d_0$ = disagreement count)
    - For POPL: HyHorn description needs precision (Spacer details) — done