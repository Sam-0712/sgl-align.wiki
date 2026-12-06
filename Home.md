# sgl-align wiki

Working notes for **Structure-Gated Lexical Similarity** (v6.0.0): the decisions
taken while reorganising the library, and the open problems in the reordering
detector.

The published specification lives in the repository under `docs/`:

| Document | Purpose |
| --- | --- |
| `docs/architecture.md` | layers, invariants, artifact flow |
| `docs/contracts.md` | protocol obligations, extension recipes |
| `docs/paper/00-06` | formal chapters (similarity, alignment, reordering, word alignment, CMI, char diff) |

## Wiki pages

* **[Development decisions](Development-Decisions)** -- why the library became a
  kernel plus plugins, why the default behaviour was frozen, which trade-offs
  were rejected.
* **[Reordering roadmap](Reordering-Roadmap)** -- known limitations of the
  decomposition and the next algorithmic steps, with acceptance criteria.

## Current status

| item | state |
| --- | --- |
| package layout | `src/sglalign` (kernel + metrics + pipeline + plugins) |
| compatibility | 5.x entry points and `core.*` import paths preserved |
| default output | frozen (snapshot: 0 regressions, 0 intentional, 44 additive) |
| reordering | opt-in (`modern=True`, `reorder_pipeline()`), 26-sentence corpus verified |
| tests | 133 passing locally; harness untracked by design |
