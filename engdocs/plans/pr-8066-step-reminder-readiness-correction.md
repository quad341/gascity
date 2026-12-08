# PR #8066: correct dependency readiness in step reminders

Root: `ga-2nmslocg` · Work: `ga-66fvp6ny` · Publication condition: `ga-ctmbw3zg`

The advisory reminder can omit work that the ready reader would serve. At PR
#8066's head `0bfdfcd0a52a9f1a2d4927eb68ae2208a064e480`, a batched dependency
read exposes capability references and absent foreign-prefix targets that the
scalar reader can omit. `blockersSatisfied` treats their unsuccessful `Get` as
an unsatisfied blocker. Adding an unrelated candidate can therefore change
whether the original candidate receives a reminder.

The mayor accepted this as part of the existing PR in mail `gcg-27419649`.
The [external review](https://github.com/gastownhall/gascity/pull/8066#pullrequestreview-6213275087)
and [mayor's acknowledgement](https://github.com/gastownhall/gascity/pull/8066#issuecomment-7518301052)
provide the reproduction and contributor context. PM independently read the
review, the disposition, the live PR head, and the relevant source at that head.
The review's historical test runs are evidence from the reviewer; PM has not
run the implementation or authored tests.

## One test-first scope

Route `ga-66fvp6ny` to the validator with `needs-tests`. The validator writes
behavioral regressions against the pinned PR head and hands this same bead,
test branch and commits to the builder. The builder corrects the reminder's
dependency handling and obtains a fresh exact-head review. There is no second
implementation bead for this scope.

The correction follows the existing readiness contract. Capability references
name no bead and never block in either topology. In an unsplit store, missing
foreign-prefix targets must not acquire blocking force merely because they
appeared in a batched read. In a split store, a bead reference unresolved by
every owner remains blocking; an owner-held target follows its status and work
outcome. This includes explicit external bead references. Actual same-prefix
read failures still suppress the advisory reminder.

In the reviewer's unsplit fixture, A depends on
`external:gascity:review-cap`, D depends on an absent other-prefix ID, and B
depends on open same-store bead C:

| Candidates | Expected ready selection |
|---|---|
| A | A |
| A, C | A, C |
| D | D |
| D, C | D, C |
| B | none |

The regression set covers scalar and batched readers, shared and split layouts,
routed source selection, and a claimed molecule's capability-dependent entry
step. The split cases assert the owner rule rather than reusing D's unsplit
expectation: an open, closed-blocked or unresolved owner target blocks, while
a satisfied owner target releases the candidate. Keep claimed-work priority,
ready-only routing, entry-step order, dependency error handling, and existing
blocker status/outcome behavior intact. Retain
`TestStepReminderTreatsABlockerItCannotReadAsUnsatisfied`.

## Verification and limits

The work bead holds the full acceptance criteria. Require genuine RED at the
pinned source, GREEN by named Bazel evidence, and a reverted mutation that
demonstrates the new regressions detect the faulty handling. Run the affected
targets in `cmd/gc/BUILD.bazel`, `make check`, active hooks, and any matching
acceptance/integration tier affected by the correction. Narrow filters need
verbose literal PASS lines and disabled sharding. Run `make bazel-sync` after
file/import changes. Preserve resource allowances and topology coverage.

Complexity must show zero growth against the pinned target/merge base. A green
base requires a green merge check. For a red base, retain base/merge rows with
none worse and measured `COMPLEXITY_BASE_REF=<base> make complexity-diff` output
without new/regressed rows or deletion of a still-live function. Leave
`engdocs/complexity-baseline.json` unchanged.

This scope adds no readiness policy, primitive, provider interface, public API,
or unrelated refactor. An unexpressible boundary requirement returns to PM
with evidence. The old PR head receives no deploy gate or clearance.

## Publication and dependencies

| Record | Owner | Completion condition |
|---|---|---|
| `ga-66fvp6ny` | Validator → builder → reviewer | Tested correction and fresh review bound to an exact new SHA |
| `ga-ctmbw3zg` | PM | Reviewed correction fast-forwarded onto PR #8066 by the mayor, with explicit new-head re-gate return |
| `ga-2nmslocg` | PM, then deployer | Fresh push-nothing gate of the verified new PR head |

`ga-2nmslocg` depends on the same-store publication condition, which remains
open beyond build completion. The previous contributor-disposition condition
`ga-8mtkskyy` is already closed by the mayor and stays closed.

Preserve every existing commit and merge. The validator records its scoped
test branch and commit; the builder continues that lineage with the pinned
head as ancestor. Keep `fork_from` and the `gc.deploy_ref` existing-PR marker.
Publish only the work branch. The normal fork-land handoff goes to the mayor,
who alone fast-forward publishes the reviewed SHA to
`quad341/gascity:deploy/ga-lu6csh7-gate` and replies to the contributor.

On that callback, PM verifies the fresh review and actual PR head, records the
evidence, closes the publication condition, updates the existing deploy record
to that exact SHA, and routes it for a fresh gate. A moved head needs a fresh
disposition. Keep the original PR, history, author credit and existing deploy
record; create no replacement PR or duplicate re-gate. Rebase, squash,
force-push, old-head clearance and arbitrary live-head substitution are outside
this work's authorization.
