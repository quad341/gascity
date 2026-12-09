# PR #9929: refresh the reviewed source and dashboard bundle

Root deploy: `ga-2ra8yu8m` · Builder scope: `ga-auimuww6` · Return condition:
`ga-860atr0k`

[PR #9929](https://github.com/gastownhall/gascity/pull/9929) has a completed
own-base gate but conflicts with current main in the generated dashboard bundle.
The mayor declined this head for MPR routing in mail `gcg-28615681` and requested
a bundle rebuilt from merged sources, followed by a fresh gate and merge request.
The existing PASS remains valid historical evidence; it does not clear a new head.

## Source and history

| Reference | Verified SHA at intake | Purpose |
|---|---|---|
| Original MPR-reviewed source | `9db5fbff83b4d89131b08336cf2eed85e56ecf61` | Existing status-detail behavior and review basis |
| Published PR #9929 head | `c871af19be93f33cd3ee8c12a1f75b564e872261` | Required ancestor for same-PR fast-forward publication |
| Current main | `5964b09f18ec0b9237048099ade0fc967b4d5940` | Intake snapshot; builder records the current target at work start |

PM verified that the published head is a direct child of the reviewed source
and adds only `release-gates/exact-backend-bead-status-gate.md`. The scoped local
branch `fix/ga-auimuww6-pr9929-reviewed-refresh` starts at that published head;
the builder resumes it in its own sanctioned worktree. PM created only the
branch reference, without checking out or modifying implementation files.

Merge current main into that history. Preserve existing commits, merge
resolutions and contributor attribution. The new source must descend from the
live published head; rebase, squash, reset and force-push are outside this scope.
A moved head requires a new disposition, rather than silent substitution.

## One coverage-only builder scope

`ga-auimuww6` is `ready-to-build`. It merges current source trees and regenerates
the entire dashboard bundle through `make dashboard-build` and the repository's
Bazel targets. Do not resolve individual hashed assets by hand. Record the
exact target, merge parents, conflicts, generator commands and resulting SHA.

Preserve the existing `status_detail` contract, compatibility status, explicit
transition cleanup, migration stripping, typed API/client projections and
original tests. Detail-only cache notifications in `ga-d2jqlvdd` are separate
work. The #4904 contributor credit and #9868 supersede plan stay intact.

This refresh does not introduce behavior and needs no fabricated RED. Necessary
handwritten merge fallout requires tests and an exact-head review. Keep test
coverage, resource allowances and complexity baselines unchanged.

## Review and verification

The builder records either a fresh review PASS or supported mechanical review
carryover from the true reviewed source. Carryover uses whole merge-base diffs
and `review-carryover.sh check`, with its exact verdict, patch-id, moved-file
list and frozen target retained for the deployer to recompute. An old gate-note
addition does not invent a review PASS for the published gate head.

PM's read-only merge-state probe reports conflicts and `mechanical: some`,
including removed hashed paths. That is diagnostic output, not a carryover
verdict. A helper refusal or undecided result, any handwritten change outside
the approved refresh, or an unsupported prior-review linkage requires fresh
review. Do not edit the allowlist or replace the whole-diff proof with a
per-file comparison.

Run the source's owning checks: named original regressions, `make check`,
relevant Bazel tiers, `make bazel-sync`, generated drift checks,
`make dashboard-check`/`make dashboard-ci`, and a local preview with owned
process cleanup. Read `TESTING.md`, owning `AGENTS.md` files and the docs skill
before edits. Generated schema/client changes use repository generators.

Complexity is zero growth against the pinned target/merge base. A green base
requires a green canonical merge; otherwise retain base/merge rows with none
worse and a measured `COMPLEXITY_BASE_REF=<base> make complexity-diff` without
new/regressed rows or deletion of still-live functions. Leave
`engdocs/complexity-baseline.json` unchanged.

## Return the existing deploy record

| Stage | Owner | Required output |
|---|---|---|
| Source refresh | Builder | Resolvable SHA, preserved ancestry, frozen target, generator/check evidence |
| Review coverage | Builder/reviewer | Valid recomputable carryover or fresh exact-head PASS |
| Same-PR grant | Mayor | Binding on `ga-2ra8yu8m`: `gc.publish_onto_pr=9929`, `gc.publish_onto_bead=ga-2ra8yu8m` |
| Release condition | PM | Verify the source and binding, close `ga-860atr0k`, update and return the existing record |
| Full fresh gate/publication | Deployer | New gate and clearance, same-PR fast-forward, fresh merge request |

The mayor granted the binding in mail `gcg-28626945`; PM independently read
both fields back from the existing deploy record on December 9. The reviewed
refresh source is still required before releasing the condition.

Builder/reviewer returns the source and evidence to PM/mayor. A normal review
record is allowed; a replacement deploy root, fork-land item or PR is not.
Publish only the scoped work branch. PM, builder and reviewer do not stamp the
mayor-only grant or push either existing PR branch.

`ga-2ra8yu8m` remains an open, unassigned parent record behind the same-store
condition until both reviewed source and mayor binding are verified. Build
completion alone does not release it. This condition does not wait for the new
source to be on the PR: the same-PR path gates first, then verifies the live
PR/remote head and fast-forward ancestry before publishing.

The deployer retains all ordinary guards and reruns a complete gate on the new
source. A failed same-PR check is a hold, never permission to open another PR,
force a push or reuse old clearance. Do not add `gc.regate_of` or treat this as
a failed feature round. The resolved pack tracker `ga-20nnu26l` stays closed;
the mayor owns merge routing and closure of superseded PRs after actual landing.
