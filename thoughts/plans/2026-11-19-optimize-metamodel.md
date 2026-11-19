# Optimize `lib/js/metamodel` — Running Plan & Catalogue

- **Branch:** `optimize/metamodel` (base: `ab3daa27`)
- **Started:** 2026-11-19
- **Goal:** Optimize `lib/js/metamodel` performance — primarily `metamorphose` / `metamorphoseGen` and `compare.ts` / `StateComparison` — using a fast standalone Node checking & benchmarking loop, one isolated concept per commit, with drive-by behavioral unit tests and clear per-commit reports so the operator can inspect and selectively port concepts.
- **Red-herring policy:** Rejected / neutral / net-negative approaches are placed on dedicated branch(es) (`optimize/metamodel-red-herring/<slug>`) for review and logged in the **Red Herrings / Rejected Experiments** section below; `optimize/metamodel` stays a clean stack of proven wins. Any useful drive-by behavioral tests discovered during a red-herring experiment are kept on `optimize/metamodel`.
- **Archive policy (per `COLLABORATION.md`):** Once the whole effort concludes, archive this document under `docs/planning/agentic-artefacts/thoughts/plans/`.

---

## Current Status / Resume Pointer

- **Active step:** Step 1 — Core behavioral test suite (`lib/js/metamodel/`) + this plan file.
- **Next step:** Step 2 — Fast pure-Node benchmark & equivalence harness (`scripts/bench-metamodel.mjs`), baseline numbers, and V8 CPU profile / deopt analysis.
- **Queue of hypotheses (to be re-ranked by Step 2 CPU profile):**
  1. Replace `delete` (`OLD_STATE`, `_LOCAL_PROXIES`, `_OLD_TO_NEW_SLOT`, `_PRIMARY_SERIALIZED_VALUE`, `dependencies`) with `null` / `undefined` assignments so V8 keeps fast hidden-class properties instead of transitioning every locked model instance into dictionary mode.
  2. Optimize `collectDependencies` and `objectEntriesAreEqual` in `util.ts` (avoid intermediate arrays, `Object.fromEntries`, `Set`, and O(n²) `keysB.includes`).
  3. Reduce per-instance `Object.defineProperty` descriptor churn (constructor + `#_lockAndFreeze`, `dependencies` accessor→data→locked redefinitions).
  4. `compare.ts` / `StateComparison`: eliminate O(depth²) recursive spread copying in `rawCompare`, avoid building/sanitizing `Path` for skipped entries, avoid root-to-leaf `getEntry` re-walk in `_getRootChangedMap` (capture `newEntry` during comparison), hoist constant `Set`s, optimize list index comparison.
  5. `accessors.ts`: remove `[...pathInstance.parts].reduce(...)` array copy + closure allocation in `_getEntry`.
  6. `_AbstractStructModel.#_metamorphoseGen`: skip `new Map()` allocation when no serialized input, trim `collectChildDependencies` / `Object.entries` / repeated `ownKeys()` passes, fast-path unchanged fields.
  7. `_AbstractOrderedMapModel` & `_AbstractListModel` metamorphose: avoid `Object.values(this._value).length === 0` sparse-array allocation, avoid re-freezing unchanged `[key, immutable]` tuples, skip re-sorting when keys didn't change.
  8. Evaluate sync fast-path vs. generator (`function*` / `yield*`) allocation overhead on the hot sync `metamorphose()` path.

---

## Baseline Measurements & V8 CPU Profile

*(To be populated in Step 2 after `scripts/bench-metamodel.mjs` is in place.)*

---

## Accepted Optimization Catalogue

*(One entry per accepted commit on `optimize/metamodel`.)*

### Template
- **Commit:** `<sha>` — `<title>`
- **Hypothesis:** ...
- **Touchpoints:** ...
- **Drive-by tests added:** ...
- **Benchmark delta (3 runs, median):** table across all scenarios + heap delta
- **Porting notes / invariants / trade-offs:** ...

---

## Red Herrings / Rejected Experiments

*(One entry per rejected experiment, with its dedicated review branch `optimize/metamodel-red-herring/<slug>`.)*

### Template
- **ID / Branch:** `optimize/metamodel-red-herring/<slug>`
- **Hypothesis:** ...
- **What was tested:** ...
- **Measured result:** table across all scenarios
- **Why rejected:** ...
- **Revisit condition:** ...
