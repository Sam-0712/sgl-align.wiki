# Reordering roadmap

Where the decomposition is weak today and what would improve it. Each item has a
concrete acceptance test, so a change can be judged rather than argued.

Baseline (v6.0.0): monotone backbone -> Hungarian residual -> inversion-graph
groups, matching on `bag`, classifying with `hybrid`. Formal statement:
`docs/paper/03-reordering.md`.

---

## P0 -- repeated units: ambiguous anchors

**Problem.** With duplicate sentences the backbone takes the earliest consistent
pairing; alternatives that differ only by which copy is the anchor score
identically. `rho` and the flagged set can depend on scan order.

**Direction.** Break ties on total displacement (minimise
$\sum |j-i|$ over the backbone) instead of diagonal-first. Equivalent to adding a
tiny negative weight $\epsilon|i-j|$ to the DP and re-deriving the tie-break; the
optimum stays within $O(nm)$.

**Acceptance.** For a fixture with two identical units, reversing the input
sentence order must not change `n_moves` or the flagged set; a permutation fuzz
over 100 random duplicate-heavy inputs must keep Proposition 6.1.

---

## P0 -- compound events: move + substitution

**Problem.** `把 -> 被` inside a reordered clause appears as one move plus one
delete/insert, because no `B >= tau_m` candidate exists for the substituted word.
The renderer then shows two unrelated edits.

**Direction.** Two-pass classification: after events are extracted, merge a
residual pair and an adjacent gap run when they share an index neighbourhood and
the concatenations satisfy `B >= tau_m`. New event field `substitutions`.

**Acceptance.** The `ba/bei` fixture yields one event with `substitutions=1`, no
stray delete block; existing 133 tests unchanged.

---

## P1 -- moved-and-rewritten below `tau_m`

**Problem.** A unit that moved and was heavily rewritten falls back to
delete+insert. Lowering `tau_m` globally buys recall at the cost of false moves
elsewhere.

**Direction.** Two-threshold scheme: a strict `tau_m` for events, plus a second
"candidate" threshold used only when the target is otherwise unmatched and the
source is otherwise deleted, i.e. a mutual-unmatched condition. Both sides must
be unmatched, so false pairs need a double coincidence.

**Acceptance.** On a fixture where one unit is moved and 40% rewritten, recall
goes from 0 to 1 with no new moves on the rewrite-only corpus.

---

## P1 -- cost of groups on long documents

**Problem.** `_components` is $O(k^2)$ in matched units. Fine at 26 sentences,
quadratic at thousands.

**Direction.** Sweep-line over the target index: sort matches by source index,
maintain an ordered structure of target indices, and connect only to inversions
found by range query. $O(k \log k + \text{edges})$.

**Acceptance.** 5,000-unit synthetic input under one second, identical grouping
to the quadratic version on all fixtures.

---

## P1 -- backbone memory

**Problem.** The DP keeps the full $O(nm)$ table.

**Direction.** Hirschberg split of Algorithm 2.1: forward pass on the first half,
backward pass on the reversed second half, split at the best column, recurse.
$O(\min(n,m))$ space, same optimum.

**Acceptance.** A 2,000 x 2,000 fixture runs under the current memory ceiling;
backbone identical to the full-table result.

---

## P2 -- segmentation instability at word level

**Problem.** jieba re-segments moved spans (`先` vs `先去`), producing spurious
`modify` blocks around a genuine move.

**Direction.** Detect moves on the *character* alignment, then project the
boundaries onto token spans; keep token granularity only for reporting.

**Acceptance.** The `先/先去` fixture yields one move and zero spurious modifies.

---

## P2 -- reversibility / round-trip property

**Problem.** No test asserts that a diff can be inverted: applying `A -> B` then
`B -> A` should reproduce `A`.

**Direction.** Property test over random permutations and edits: reconstruct the
target from source plus blocks, and source from target plus blocks.

**Acceptance.** 200 random cases round-trip exactly; failures reported with the
minimal counterexample.

---

## P2 -- statistical calibration

`F`'s weights ($w_k$, $r_s$, $\ell_r$, $\ell_p$) were hand-tuned. A calibration
study (pairwise judgements from a corpus of graded revisions, optimising ranking
loss) would replace them with fitted values.

**Constraint.** This cannot be done silently: it breaks compat contract C2. It
must ship as a new metric name (`hybrid.v2`) alongside `hybrid`, with the
snapshot extended, never as a redefinition.

**Acceptance.** AUC on held-out revision pairs improves; `hybrid` unchanged;
`hybrid.v2` documented as a separate channel.

---

## Deliberately not planned

| idea | why not |
| --- | --- |
| language-model similarity channel | changes the failure mode from "wrong ordering" to "confident nonsense"; needs its own evaluation |
| dynamic plugin discovery | five stages, explicit composition is clearer |
| reordering inside the DP (edit distance with moves) | $O(n^3)$ and the output is an edit script, not the artifact set the renderer needs |
| treating `bag` as a replacement for `F` | loses the order signal entirely; `docs/paper/01` §3 |

---

## How to judge a proposal

1. Does it preserve Proposition 6.1 (backbone immunity)?
2. Does it keep default output frozen, or does it need a new opt-in switch?
3. Is there a fixture that fails today and passes after?
4. What is the new complexity, and does it survive 1,000 units?
