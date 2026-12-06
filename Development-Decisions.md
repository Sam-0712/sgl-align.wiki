# Development decisions (v6.0.0)

A decision log: context, options considered, choice, consequence. Ordered by
when the decision had to be made. Algorithm details are in `docs/paper/`.

---

## D1 -- One comparison kernel instead of a stack of modules

**Context.** The pre-6.0.0 code had `sglword -> sgldiff -> sglalign` chains, four
differently parameterised `Aligner` instances, and a similarity matrix built
inside `reorderalign` and again row by row inside the DP. Sentence-level
reordering was a method on the aligner.

**Options.**

| option | pro | con |
| --- | --- | --- |
| keep the stack, add helpers | minimal churn | the reordering rewrite still needs to edit the NW class |
| extract a kernel, keep facades | one-way dependencies; metrics become data | one extra call layer |
| full rewrite, drop 5.x API | clean sheet | breaks every caller; no test net |

**Choice.** Kernel + contracts + plugins, with 5.x modules kept as facades.

**Consequence.** A stage can be swapped without touching the DP; `bag` and
`hybrid` coexist as channels. Cost: an indirection on every `sim` call, absorbed
by the existing per-pair LRU.

---

## D2 -- Order-invariant similarity is a channel, not a score modifier

**Context.** Pure transpositions score 0.32--0.55 under `F` while genuine
rewrites score 0.51--0.76: the order-sensitive score *inverts* the desired
separation. The obvious fix is to blend an order-invariant term into `F`.

**Options.**

| option | pro | con |
| --- | --- | --- |
| blend into `F` | one number to report | destroys both discriminators; every published value moves |
| separate channel `bag` | each number keeps a meaning | callers must know which to use |
| replace `F` with `bag` | transposition-tolerant | loses "same order?" entirely |

**Choice.** Separate `bag` channel; `F` untouched.

**Consequence.** Reordering is detected by matching on `bag` and classifying with
`F`; `hybrid_similarity` keeps its published values. The cost is conceptual: two
numbers, no single scalar, documented in `docs/paper/03`.

---

## D3 -- Freeze default behaviour; new capability is opt-in

**Context.** The decomposition fixes two real defects (a single relocation used
to flag every downstream unit; non-adjacent inversions were invisible). Users
still depend on the old output.

**Options.**

| option | pro | con |
| --- | --- | --- |
| make the fix the new default | correct by default | silent output change for every caller |
| keep legacy default, offer `modern=True` | bit-identical default | the better algorithm is hidden |
| version the package 7.0 / breaking | honest | no adopters |

**Choice.** Legacy default, opt-in in three places (`reorderalign(modern=True)`,
`reorder_pipeline()`, `move_mode="bag"`).

**Consequence.** Snapshot went from *27 intentional revisions* to *0 intentional,
44 additive*. Both code paths are tested (`test_legacy_vs_modern`), which is the
cost of the choice: the greedy matcher stays in the tree.

---

## D4 -- `core` shim first, then removal

**Context.** Callers and the local test suite imported `core.sglsim`,
`core.plugins.render`, `core._types`. The implementation moved to `sglalign`.

**Options.**

| option | pro | con |
| --- | --- | --- |
| keep `src/core` as mirror shims | explicit files | 15 three-line files that must be maintained |
| `sys.modules` aliases in one `__init__` | one file, zero implementation | magic; tracebacks show the real module |
| drop `core` immediately | clean | breaks every existing import on day one |

**Choice.** Staged: first one `src/core/__init__.py` registering aliases, then
delete it once the local suite had migrated to `sglalign.*`.

**Consequence.** No dead compatibility layer ships: `import core.*` now fails.
The same pass removed every private alias that existed only for old imports
(`_sim_chunk`, `_char_ov`, `_lis_len`, `_roc`, `_compute`, `_char_sim`,
`_default_segment`, `_split_punct`, `_detect_word_moves`, `_merge_pairs`,
`_char_diff`). Behavioural opt-in switches (`modern=True`, `move_mode="bag"`)
stay, because they gate behaviour rather than names.

---

## D5 -- Rename `sgl*` modules; comments reduced to one line

**Context.** Module names duplicated the package prefix and the docstrings had
grown into essays that duplicated `docs/`.

**Choice.** `sglsim -> similarity`, `sglalign -> aligner`, `sgldiff -> diff`,
`sgltext -> segmentation`, `sglword -> worddiff`, `sglcmi -> magnitude`; module
docstrings are one line, member docstrings at most three; prose lives in
`docs/paper`; source is pure ASCII (sample text in the corpus is the only
non-ASCII content).

**Consequence.** The code reads as an index; the reasoning must be looked up.
Accepted because the specification is versioned and reviewable.

---

## D6 -- Tests and process notes are not published

**Context.** The repository publishes algorithm code and specification. The test
harness carries local corpora and evolves faster than the spec.

**Options.** Track tests / track them with corpora stripped / untrack.

**Choice.** `.gitignore` is deny-by-default: only `src/**`, `docs/**`, `LICENSE`,
`README.md` and `.gitignore` are tracked. `tests/`, `docs/dev/` and all caches
stay local. The test strategy is documented so the harness can be rebuilt.

**Consequence.** CI cannot run from a bare clone; the snapshot contract (C2) is
enforced locally. If CI is needed later, the harness must be re-added under a
separate top-level directory and the corpora replaced with synthetic text.

---

## D7 -- Reject a blended CMI by default

**Context.** A fully transposed paragraph has `cmi_document = 0`. Adding an order
term to the scalar would be convenient.

**Options.** Change the formula / add `cmi_order` alongside / leave it.

**Choice.** Additive channels: `cmi_content = cmi_document`, `cmi_order = rho`,
and an explicit `decomposed(w)` combiner. `w = 0` reproduces history.

**Consequence.** The right weight is a task judgement, so the library refuses to
make it. Cost: callers must choose.

---

## D8 -- Tooling: packaging, CI, dependency updates

**Context.** Tests are untracked, so a bare clone had no executable check, and
dependencies (numpy, jieba) were only mentioned in the README.

**Options.** Track tests and run them in CI / inline contract checks / no CI.

**Choice.** pyproject.toml as the single dependency source; a CI workflow that
re-asserts the contracts with inline snippets (import surface, bag invariance,
matrix cache, backbone properties, legacy-vs-modern reordering, ASCII source,
documentation links); dependabot for pip and github-actions.

**Consequence.** A clone is verifiable without the local harness, and the
untracked harness stays free to carry corpora. Cost: the inline checks duplicate
a few assertions from 	ests/, so a contract change must be made twice.
