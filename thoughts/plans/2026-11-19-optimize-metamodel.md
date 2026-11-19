# Optimize `lib/js/metamodel` — Running Plan & Catalogue

- **Branch:** `optimize/metamodel` (base: `ab3daa27`)
- **Started:** 2026-11-19
- **Goal:** Optimize `lib/js/metamodel` performance — primarily `metamorphose` / `metamorphoseGen` and `compare.ts` / `StateComparison` — using a fast standalone Node checking & benchmarking loop, one isolated concept per commit, with drive-by behavioral unit tests and clear per-commit reports so the operator can inspect and selectively port concepts.
- **Red-herring policy:** Rejected / neutral / net-negative approaches are placed on dedicated branch(es) (`optimize/metamodel-red-herring/<slug>`) for review and logged in the **Red Herrings / Rejected Experiments** section below; `optimize/metamodel` stays a clean stack of proven wins. Any useful drive-by behavioral tests discovered during a red-herring experiment are kept on `optimize/metamodel`.
- **Archive policy (per `COLLABORATION.md`):** Once the whole effort concludes, archive this document under `docs/planning/agentic-artefacts/thoughts/plans/`.

---

## Current Status / Resume Pointer

- **Active step:** Step 5 — Optimize `OrderedMap` `KEYS_ALPHA` sorting (complete, awaiting commit confirmation).
- **Next step:** Step 6 — Replace `delete` (`OLD_STATE`, `_LOCAL_PROXIES`, `_OLD_TO_NEW_SLOT`, `_PRIMARY_SERIALIZED_VALUE`, `dependencies`) with `null` / `undefined` + evaluate `Object.defineProperty` descriptor churn.
- **Queue of hypotheses (re-ranked by Step 2 V8 CPU profile):**
  1. ~~**[HUGE — #1 in profile] Fix exponential `O(4^D)` proxy recursion in `_PotentialWriteProxy.hasDraft()` / `_handlerGet`**~~ — **DONE in Step 3 (`9ebd1a27`)** (`deep_leaf_metamorphose` **23.7×** faster, `noop_proxy_draft` **77.9×** faster).
  2. ~~**[HUGE — #2 in profile] `Path` construction & `compare.ts` / `StateComparison`**~~ — **DONE in Step 4 (`838bd46f`)** (`deep_leaf_compare` **4.7×**, `initial_comparison_full` **3.6×**, `wide_list` **2.7×**, `dependency_cascade` **2.4×**, `wide_map_unordered` **2.3×**, `initial_comparison_filtered` **1.9×**; full bench suite down from 6.5 s → 2.1 s).
  3. ~~**[BIG — #3 in profile] `OrderedMap` `KEYS_ALPHA` sorting (`sort_alpha`)**~~ — **DONE in Step 5** (`wide_map_alpha_edit_and_compare` **4.56×** faster: 4.38 ms → **959.8 µs**, now matching unordered map speed; full bench suite down to **1.7 s**).
  4. **[MEDIUM-HIGH] Replace `delete` (`OLD_STATE`, `_LOCAL_PROXIES`, `_OLD_TO_NEW_SLOT`, `_PRIMARY_SERIALIZED_VALUE`, `dependencies`) with `null` / `undefined` + eliminate `Object.defineProperty` descriptor churn**: V8 `--trace-deopt` showed repeated `wrong map` deopts across `_BaseModel`, `_AbstractStructModel`, `_AbstractGenericModel`, `_AbstractNumberModel`, `_getOwn`, `hasOwn`, `_lockItem`, `#_metamorphoseGen`. Setting fields to `null` keeps V8 fast properties (no dictionary-mode transition).
  5. **[MEDIUM] `util.ts` (`collectDependencies`, `objectEntriesAreEqual`) & `accessors.ts` (`_getEntry`, `getAllPathsAndValues`)**: eliminate intermediate arrays/sets/closures.
  6. **[MEDIUM] `_AbstractStructModel.#_metamorphoseGen`, `_AbstractListModel`, `_AbstractOrderedMapModel` hot loops**: `deserialize_root` (~19.5 ms) and `dependency_cascade` (~3.4 ms) spend most remaining time inside struct/simple `metamorphoseGen` + `_lockItem` + `_getOwn` + GC.
  7. **[EVALUATE] Sync fast-path vs. generator (`function*` / `yield*`) allocation overhead** on `metamorphose()` (especially simple models like `GenericModel` / `NumberModel` which can never yield a `ResourceRequirement`).

---

## Baseline Measurements & V8 CPU Profile

Captured on **Node v24.22.1** at commit `43250c36` via `scripts/bench-metamodel.mjs` (full run: ~6.5 s without `--gc`; ~22 s with `--expose-gc --gc`).

| Scenario | Median | IQR | Heap delta/op (`--gc`) | Digest |
|---|---:|---:|---:|---|
| `deserialize_root` | 20.58 ms | 3.53 ms | 19,880 KB | `1ba1164ab5c59158` |
| `deep_leaf_metamorphose` | 4.75 ms | 271 µs | 1,651 KB | `29581d44cff2dfba:2e741b3c3c662f56` |
| `deep_leaf_compare` | 217.9 µs | 5.0 µs | 642 KB | `2e741b3c3c662f56` |
| `noop_proxy_draft` | 2.26 ms | 46.2 µs | 2,447 KB | `same-ref` |
| `dependency_cascade` | 8.58 ms | 242 µs | 2,462 KB | `df00924c21245627:5fba6a35d4fb4b30` |
| `wide_list_edit_and_compare` | 1.93 ms | 152 µs | 3,270 KB | `307c6da5d989834f:74ca187a4924772a` |
| `wide_map_unordered_edit_and_compare` | 2.28 ms | 33.3 µs | 3,256 KB | `2a460137c86eb153:72545fd682476cc5` |
| `wide_map_alpha_edit_and_compare` | 5.68 ms | 517 µs | 3,559 KB | `703d1ae0f72809e8:72545fd682476cc5` |
| `initial_comparison_full` | 31.09 ms | 1.13 ms | 52,256 KB | `c4b0a1dfdf15b62a` |
| `initial_comparison_filtered` | 511.3 µs | 9.6 µs | 374 KB | `4bbf1f10efccc316` |
| `get_entry_paths` | 380.0 µs | 4.0 µs | 168 KB | `400` |

### Top V8 CPU Profile Hotspots (by scenario)

1. **`deep_leaf_metamorphose` (4.75 ms) & `noop_proxy_draft` (2.26 ms)**:
   - `_PotentialWriteProxy._handlerGet`: **42–45%**
   - `_PotentialWriteProxy.hasDraft`: **12–15%**
   - `_AbstractStructModel[_HAS_DRAFT_FOR_PROXY]` / `_HAS_DRAFT_FOR_OLD_STATE_KEY`: **11–15%**
   - `createMethodProxy` + `apply` + `get isDraft`: **16%**
   - **Root cause found:** Calling `this.parent[_HAS_DRAFT_FOR_OLD_STATE_KEY](this.key)` on a *parent that is itself a Proxy* goes through the parent's `_handlerGet` (which calls `parent.hasDraft()`), wraps the method in a fresh `createMethodProxy`, calls `apply()` (which calls `parent.hasDraft()` *again*), and inside `_HAS_DRAFT_FOR_OLD_STATE_KEY` reads `this.isDraft` on the Proxy (which triggers `_handlerGet` -> `parent.hasDraft()` -> `Reflect.get` -> `this[_IS_DRAFT_MARKER]` -> `_handlerGet` -> `parent.hasDraft()`). Each level amplifies calls by **~4×**, yielding **O(4^D)**: at depth 7, a *single* read triggers **475,016 `_handlerGet` calls**!
2. **`deep_leaf_compare` (218 µs), `initial_comparison_full` (31.1 ms), `dependency_cascade` (8.58 ms)**:
   - `Path` constructor + `sanitize` + `toString`: **25–50%**
   - `rawCompare` + `compare` + `_getRootChangedMap`: **20–30%**
   - `getAllPathsAndValues` (recursive generator spread): **15%** of `initial_comparison_full`
   - `_getOwn` / `get`: **10–11%** (caused by `_getRootChangedMap` calling `getEntry(newState, path)` to re-walk from root for every changed path!)
3. **`wide_map_alpha_edit_and_compare` (5.68 ms)**:
   - `sort_alpha` (`a.localeCompare(b, undefined, { sensitivity: "base" })`): **49.0%** (re-sorts all 800 keys on value-only edits + constructs collation options on every comparison).
4. **`deserialize_root` (20.6 ms)**:
   - `#_metamorphoseGen` (struct): **11.5%**, `_lockItem`: **7.0%**, GC: **6.9%**, `GenericModel.metamorphoseGen`: **5.9%**, `_getOwn`: **5.6%**, `_AbstractStructModel` ctor: **4.2%**, `sort_alpha`: **3.9%**, `NumberModel.metamorphoseGen`: **3.3%**.
   - `--trace-deopt` shows numerous `wrong map` deopts on model constructors, `hasOwn`, `_getOwn`, `_lockItem`, `#_metamorphoseGen`, `metamorphoseGen` (consistent with `delete` + `Object.defineProperty` shape churn).

---

## Accepted Optimization Catalogue

### Opt 1 — Fix exponential `O(4^D)` proxy-trap recursion in `_PotentialWriteProxy`
- **Commit:** `9ebd1a27` — `[metamodel/proxy] eliminate O(4^D) proxy-trap recursion in _PotentialWriteProxy`
- **Hypothesis:** When traversing nested models through a draft (`draft.get(a).get(b).get(c)...`), every proxy check `parent[_HAS_DRAFT_FOR_OLD_STATE_KEY](key)` invoked the parent Proxy's `_handlerGet` trap, wrapped the method in a fresh `createMethodProxy`, ran `apply`, and read `this.isDraft` on the Proxy — multiplying `hasDraft()` / `_handlerGet` calls by ~4× per nesting level (`O(4^D)`). At depth 7, a single leaf read triggered 475,016 `_handlerGet` calls and 52,806 `createMethodProxy` allocations.
- **Touchpoints:** `lib/js/metamodel/potential-write-proxy.ts`:
  - `hasDraft()` & `create()`: query `parent[GET_DRAFT]` directly; if `undefined`, parent has no draft (so child cannot have one either — return `false` immediately); if a draft exists, call `parentDraft[_HAS_DRAFT_FOR_OLD_STATE_KEY](key)` on the raw draft instead of through the Proxy.
  - `create()`: check `IS_WRAPPER_TYPE` / `hasOwn` on `parentImmutable` directly when `parent` is a proxy (avoids extra proxy traps + method-proxy allocation).
  - `_handlerGet()`: when `receiver === this.proxy`, pass `this.hasDraft() ? this.getDraft() : target` as the `Reflect.get` receiver so prototype getters (`value`, `isDraft`, `length`) read `this._value` on the real object instead of re-entering `_handlerGet`.
  - `createMethodProxy()`: hoist `GETTER_APIS = new Set(["get"])` to module level and drop redundant `.bind(this)` / intermediate handler object.
- **Drive-by tests added:** `lib/js/metamodel/metamodel.test.mjs` (+3 tests):
  - Deeply nested proxy chains stay synchronized when drafts escalate via sibling chains.
  - Deep proxy disconnection when an ancestor slot is replaced via `set()`.
  - Iterating a proxied container (`for (const [, child] of draft.get("tags"))`) yields proxied children that escalate writes.
- **Subtle invariant verified during implementation:** In `createMethodProxy`'s `apply` trap, `draftOrThis` MUST stay `thisArgument` (the proxy) when no draft exists yet — NOT `self.immutable` — because container methods like `[Symbol.iterator]` call `this.get(key)` internally and depend on `this` being the proxy so yielded items are proxified! Caught immediately by full `npm test` (`type-stage-viewer-behavior` G7) and now pinned by a dedicated metamodel unit test.
- **Call-count reduction (depth 7 single read):**
  - `_handlerGet`: **475,016 → 429** (**1,107× fewer**)
  - `hasDraft`: **211,107 → 428** (**493× fewer**)
  - `createMethodProxy`: **52,806 → 49** (**1,078× fewer**)
- **Benchmark delta (median of 3 runs vs. baseline `864dfa79`, all digests `OK`):**

| Scenario | Baseline | After Opt 1 | Delta | Speedup |
|---|---:|---:|---:|---:|
| `deep_leaf_metamorphose` | 4.75 ms | **200.2 µs** | **−95.8%** | **23.7×** |
| `noop_proxy_draft` | 2.26 ms | **29.0 µs** | **−98.7%** | **77.9×** |
| `deserialize_root` | 20.58 ms | 19.33 ms | −6.1% | 1.06× |
| `dependency_cascade` | 8.58 ms | 8.18 ms | −4.6% | 1.05× |
| `wide_map_unordered_edit_and_compare` | 2.28 ms | 2.17 ms | −5.0% | 1.05× |
| `wide_map_alpha_edit_and_compare` | 5.68 ms | 5.29 ms | −6.9% | 1.07× |
| `initial_comparison_full` | 31.09 ms | 29.97 ms | −3.6% | 1.04× |
| `deep_leaf_compare` | 217.9 µs | 213.9 µs | −1.8% | 1.02× |
| `wide_list_edit_and_compare` | 1.93 ms | 1.88 ms | −2.7% | 1.03× |
| `initial_comparison_filtered` | 511.3 µs | 500.8 µs | −2.1% | 1.02× |
| `get_entry_paths` | 380.0 µs | 374.6 µs | −1.4% | 1.01× |

- **Heap delta/op (`--gc`):** `deep_leaf_metamorphose`: **1,651 KB → 164.5 KB (−90%)**; `noop_proxy_draft`: **2,447 KB → 20.4 KB (−99.2%)**.
- **Porting notes:** Very small, self-contained change in `potential-write-proxy.ts` (~35 lines net). Zero API or semantic change; huge win in TypeRoof's deeply nested document and TypeSpec trees (depth 6–12).

### Opt 2 — Optimize `Path` construction and `compare.ts` / `StateComparison`
- **Commit:** `838bd46f` — `[metamodel/compare+path] stack-based compare walk, value capture, and Path fast-path`
- **Hypothesis:** V8 CPU profiles showed `Path` construction (`sanitize` `.map().flat()` + 4× `Object.defineProperty` + `toString` `[prefix, ...parts].join`), `rawCompare`'s recursive generator `O(depth²)` path-spread copying, `getAllPathsAndValues` recursive generator copying, and `_getRootChangedMap` re-walking the state tree from root via `getEntry()` for every changed path accounted for 40–75% of all comparison scenarios.
- **Touchpoints:**
  - `lib/js/metamodel/path.ts`:
    - Direct property assignment + `Object.freeze(this)` instead of 4× `Object.defineProperty` per `Path`.
    - Allocation-light `Path.sanitize` (single pass, skips `.split()` when no separator, no `.map().flat()`).
    - `Path.fromCleanParts(explicitAnchoring, parts)` fast path for already-clean model keys (validates cleanly and falls back to full `fromParts` if any segment contains `/`, `.`, `..`, or `""`). Used by `compare`, `StateComparison`, `InitialStateComparison`, and `Path.slice`.
    - `Path.toString`: avoid `[prefix, ...this.parts].join(...)` spread array allocation.
  - `lib/js/metamodel/compare.ts`:
    - Replace recursive generator `rawCompare` with stack-based `_walkCompare(oldState, newState, pathStack, emit)` (eliminates `O(depth²)` array copies and nested generator frames while keeping identical traversal order; `rawCompare` and `compare` remain public generators wrapping `_walkCompare`).
    - Direct indexed reads on `_AbstractListModel.value` and `_AbstractOrderedMapModel.value` instead of integer↔string `keyToIndex` / `String(i)` / `has()` / `get()` round-trips.
    - Capture `newEntry` alongside `(status, data, path)` in `StateComparison` and `InitialStateComparison` (`_walkAllPathsAndValues` stack walk + `getEntry` capture in filtered initial comparisons), so `_getRootChangedMap()` reuses the already-resolved entries instead of re-walking from root.
    - Hoist constant status `Set`s out of `_getRootChangedMap()` and avoid double `Map.has()` + `Map.get()` in `getDetaislMap()` / `getChangedMap()`.
- **Drive-by tests added:** `lib/js/metamodel/metamodel.test.mjs` (+1 comprehensive `Path` behavioral test covering anchoring, `toString`, sanitization of `//`/`.`/`..`/numbers, `append`, `slice`, `parent`, `startsWith`, `equals`, `toRelative`).
- **Benchmark delta (median of 3 runs vs. post-Opt-1 `9ebd1a27`, all digests `OK`):**

| Scenario | Before (Opt 1) | After Opt 2 | Delta | Speedup |
|---|---:|---:|---:|---:|
| `deep_leaf_compare` | 218.0 µs | **46.0 µs** | **−78.9%** | **4.74×** |
| `initial_comparison_full` | 30.80 ms | **8.48 ms** | **−72.5%** | **3.63×** |
| `wide_list_edit_and_compare` | 1.99 ms | **739.5 µs** | **−62.8%** | **2.69×** |
| `dependency_cascade` | 8.37 ms | **3.45 ms** | **−58.7%** | **2.42×** |
| `wide_map_unordered_edit_and_compare` | 2.28 ms | **1.02 ms** | **−55.6%** | **2.25×** |
| `initial_comparison_filtered` | 514.9 µs | **269.1 µs** | **−47.7%** | **1.91×** |
| `wide_map_alpha_edit_and_compare` | 5.39 ms | **4.09 ms** | **−24.2%** | **1.32×** |
| `get_entry_paths` | 369.5 µs | 350.1 µs | −5.2% | 1.06× |

- **Heap delta/op (`--gc`, vs baseline):** `deep_leaf_compare` **642 KB → 126 KB (−80%)**, `wide_list_edit_and_compare` **3,270 KB → 1,075 KB (−67%)**, `initial_comparison_full` **52,256 KB → 9,157 KB (−82.5%)**, `initial_comparison_filtered` **374 KB → 167 KB (−55%)**.
- **Porting notes:** Clean, localized changes in `path.ts` and `compare.ts`. `Path` instances are now `Object.freeze(this)` (same external immutability as previous non-writable `defineProperty` fields, plus prevents ad-hoc property additions). `rawCompare` and `compare` public generator signatures and exact output ordering are preserved.

### Opt 3 — Optimize `OrderedMap` `KEYS_ALPHA` sorting & skip redundant key-only re-sort
- **Commit:** *(pending Step 5 commit)* — `[metamodel/ordered-map] cache Intl.Collator in sort_alpha and skip redundant key-only re-sort`
- **Hypothesis:** Post-Opt-2 V8 CPU profile of `wide_map_alpha_edit_and_compare` showed **65.2%** of total samples in `sort_alpha` (62.6%) + `[MAP_ORDER.KEYS_ALPHA]` (2.6%): `String.prototype.localeCompare(b, undefined, { sensitivity: "base" })` re-parses locale options on every comparison (~50× slower than a cached `Intl.Collator`), `[MAP_ORDER.KEYS_ALPHA]` built an intermediate `Map`, `keys[]`, and fresh `[key, data]` tuples instead of sorting entries directly, and `#_metamorphoseGen` re-sorted the entire map even on value-only edits where the key sequence was identical to `oldState`.
- **Touchpoints:**
  - `lib/js/metamodel/util.ts`: replace per-call `a.localeCompare(b, undefined, { sensitivity: "base" })` with a module-level cached `new Intl.Collator(undefined, { sensitivity: "base" }).compare(a, b)` (~50× faster on actual sorts, identical ordering semantics).
  - `lib/js/metamodel/ordered-map-model.ts`:
    - `[MAP_ORDER.KEYS_ALPHA]` & `[MAP_ORDER.KEYS_ALPHA_REVERSE]`: sort a shallow copy of `values` directly by `sort_alpha(a[0], b[0])` without intermediate `Map` / `keys[]` / tuple allocations.
    - `#_metamorphoseGen`: for key-only orderings (`KEYS_ALPHA`, `KEYS_ALPHA_REVERSE`), when `oldState !== null` and the key sequence matches `oldState.value` element-for-element, skip the redundant re-sort (note: `CUSTOM` / `CUSTOM_REVERSE` still always run because custom comparators may inspect values). When ordering does run, copy back via indexed assignment instead of `splice(0, Infinity)` + `push`.
- **Drive-by tests added:** `lib/js/metamodel/metamodel.test.mjs` (+1 test + expanded `KEYS_ALPHA` test):
  - `KEYS_ALPHA` case-insensitive (`sensitivity: "base"`) insertions, deletions, `unshift` out-of-order re-sorting.
  - `KEYS_ALPHA_REVERSE` initial sort, value-only edit, and key insertion re-sort.
  - `CUSTOM` ordering depending on entry values still re-orders on value-only edits (pins the guard against skipping `CUSTOM` ordering).
- **Benchmark delta (median of 3 runs vs. post-Opt-2 `838bd46f`, all digests `OK`):**

| Scenario | Before (Opt 2) | After Opt 3 | Delta | Speedup |
|---|---:|---:|---:|---:|
| `wide_map_alpha_edit_and_compare` | 4.38 ms | **959.8 µs** | **−78.1%** | **4.56×** |

- **Actual sort micro-check (800-key `KEYS_ALPHA` insert forcing re-sort):** drops from ~3.4 ms (`localeCompare`) to **856 µs** (4× faster end-to-end; pure sort step 24.4 ms → **0.46 ms** on shuffled 800 keys, **53×** faster).
- **Heap delta/op (`--gc`):** `wide_map_alpha_edit_and_compare` **1,246 KB → 835.7 KB (−33% vs. baseline)**.
- **Porting notes:** Tiny, surgical change (~30 lines across `util.ts` and `ordered-map-model.ts`). Zero API changes; full `Intl.Collator` semantics match `localeCompare(..., { sensitivity: "base" })`.

*(Remaining accepted commits follow below.)*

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
