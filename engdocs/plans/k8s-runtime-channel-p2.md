# Kubernetes runtime channel P2

Goal and standing acceptance record: `ga-38jje5k2`. Parent design:
`ga-4t78imm4`. P2 carries steady-state operations over an authenticated outbound
box connection while preserving the existing carrier and legacy pod behavior.
Start, staging and Relaunch retain SPDY. Production enablement waits for P3.

The implementation authority is DESIGN-1 on the parent, the P2 BUILD SPEC,
its resolutions, and the architect's December 9 targets and reachability ruling.
This plan packages that scope; it changes no protocol or security decision.
The existing public tracking issue is #9522; eventual PR wording is `Refs`,
not `Closes`.

## Start decision and evidence

The start requirements are satisfied. Architect mail `gcg-28673025` locates the
P1 evidence and supplies the previously missing targets. PM checked the copied
evidence hashes and recomputed all four latency rows from the 80 retained samples.
No lane or test was rerun to make this decision.

| Input | Record and limitation |
|---|---|
| P0 measurements | `ga-5oxa062j`; source `7045de6a94154f415479342c3e1f7c11346e8b08`; image `sha256:2165090779c4fd8429b8275b8dc12386d2d00544a30206f85f4bac837ad0c235` |
| P1 source landing | PR #9852, merge `8002a82923773a9257b4b839cd99655b48780bfb`, present in main |
| P1 measured source | `ace0c9e3e0d170ccffe1fad23b7bc07e8a80281f`; the merged source later tightened one liveness-negative predicate |
| P1 packet | Architect's December 9 note on `ga-32wgpy6x`, merged `release-gates/pod-informer-gate.md`, and city artifacts under `ga-32wgpy6x/builder-lane/` and `gate-evidence-copy/` |
| Reconstructed handoff | Architect reconstruction from merged code; the builder's section 9 handoff and AC3/AC4 mail were never written |
| P1 image | Pull manifest and image config digests are separately recorded; image and cluster are gone. P2 records its own actual image digest |

The copied `lane-recount.json` and `native-image-binding.json` match their
recorded SHA256SUMS. Retained P1 results, milliseconds, N=20 per operation:

| Operation | p50 | p95 | HTTP |
|---|---:|---:|---|
| Peek | 1066.2 | 1177.9 | 200 |
| Nudge acknowledgement | 895.1 | 1019.9 | 202 |
| GET /sessions | 2349.7 | 2537.6 | 200 |
| GET /session control | 486.3 | 542.7 | 200 |

The source table has 12 CLEAN blocks and one deliberately DIRTY CLI control.
Five-session idle controller VmRSS reaches 158,004 kB. The measured healthy
path is unchanged by the merged liveness fix; start/stop counts and latency
were not remeasured at the merge. Compare P2's audit buckets with that explicit
limitation. Delivered-terminal nudge was not measured.

P0's required inputs are now located: tini works under the restricted context;
M-cli counted 28 call sites plus two aliases and four unrouteable provider verbs;
the box implementation must retain those CLI limits. The reachability ruling
permits only an authenticated, temporary specific-address lane listener. Its
pod-dial address must be confirmed for the current run.

## Footprint ruling after the first probe

Architect decision `ga-1cwqovng` dispositions the early stub STOP. Total VmRSS
was 66,724–67,492 kB across five samples, above the original 51,200 kB tripwire.
That result remains fired. The builder closed `ga-atpnevim` as a report `no-op`
under the explicit ruling, without remeasuring or calling the old result PASS.

The architect now defines box memory as **NF-RSS = RssAnon + RssShmem**, equal
to VmRSS minus RssFile, using the box process's own `/proc/<pid>/status` units
(1 kB = 1,024 bytes). The same five stub samples yield 13,304–13,432 kB NF-RSS.
They describe the stub, not the still-unmeasured product box. P2 retains the
one gc binary: no lean binary, sidecar or `Dockerfile.agent` change.

The only implementation acceptance delta is final scope `ga-98y5hcwj`'s AC6
and U-17 reporting protocol below. Core and provider criteria are unchanged;
a harness RSS sampler, if added, follows that same protocol. No extra probe
or work package is required. The attributed decision is recorded on the root
with `needs-adr-sync` for maintainers; no ADR generator is run by PM.

## Work packages

Six executable scopes retain separate acceptance criteria in their bead notes.
Every test-first scope is one bead, passed from validator to builder. No second
implementation bead duplicates that scope. No UI design work is required.

| Scope | Bead | Intake and owner | Effort | Required output |
|---|---|---|---|---|
| Early box footprint | `ga-atpnevim` | `ready-to-build`, builder | Small | Completed report preserves the fired tripwire and architect disposition; no new probe |
| Protocol, isolated handshake and core | `ga-ad6vticb` | `needs-tests`, validator then builder | Large | Green core, early handshake packet, writer, hub, box loop and hidden command |
| Kubernetes integration | `ga-83quzk59` | `needs-tests`, validator then builder | Large | Ten-site adapter, config, Secret lifecycle, controller seam and limited RBAC |
| Lane harness and measurement drivers | `ga-b2duv677` | `needs-tests`, validator then builder | Medium | Default-off lane switch and reproducible drivers with tested accounting |
| Operator guidance | `ga-1dfczoyp` | `ready-to-build`, builder | Small | Current configuration and limitations, generated documentation verified |
| Assembly and final acceptance | `ga-98y5hcwj` | `ready-to-build`, builder | Medium | One exact assembled source, full checks, measured AC5–AC14 and review packet |

The core scope follows the architect's order internally: frames and codec,
isolated option-B handshake and packet first, early delivery to architect,
then writer/registry/dispatch/box/command. That lets crypto review begin while
the remaining implementation proceeds. The early stub precedes any hub work.

Four deliberately unrouted records carry named release conditions. They are
coordination records, with `parent-record` and no execution intake label.

| Condition | Bead | PM's required verification before closing |
|---|---|---|
| Plan published | `ga-80oklx1p` | Exact tracked plan committed, clean and remote-verified; complete package readback |
| Core source ready | `ga-39gu42rt` | Completed stub report/disposition, resolvable green core and delivered packet; pin provider source |
| Integrated source ready | `ga-9vundh3i` | Resolvable integrated green source and generated/test evidence; pin harness and guidance sources |
| Acceptance inputs ready | `ga-9rw5js4s` | Exact harness and guidance SHAs descend from integrated source, checks retained; pin assembly inputs |

```mermaid
flowchart TD
  P[Plan published record] --> A[Early footprint]
  A --> B[Core: handshake first]
  B -. verified source callback .-> C[Core source ready record]
  C --> D[Kubernetes integration]
  D -. verified source callback .-> E[Integrated source ready record]
  E --> F[Harness and drivers]
  E --> G[Operator guidance]
  F -. verified source callback .-> J[Acceptance inputs ready record]
  G -. verified source callback .-> J
  J --> H[Assemble and measure]
  H --> R[Exact-head review and named crypto sign-off]
  R --> M[One complete deploy gate and merge]
  M --> N[P3 handoff and root closure]
```

Solid execution edges are same-store `blocks` dependencies. Dotted callbacks
are evidence checks performed by PM, not automatic closure on a build status.
Every scope and record also has `discovered-from:ga-38jje5k2`; this store cannot
carry both parent-child and discovered-from between the same pair, so the
origin edge carries the tree. `plan:ga-38jje5k2` finds the complete package.

Product build records can close unlanded. Depending directly on such a record
would make landing a prebuild requirement and stall the intended continuation.
The source records instead verify usable artifacts, close as report `no-op`,
and require PM to write exact `fork_from`/input-SHA metadata before release.
They never claim shipment or rewrite a build outcome. A changed source needs
an explicit new disposition; a moving branch tip is insufficient.

## Acceptance coverage

The full clauses, tests and acceptance criteria on the root remain binding.
The following ownership map prevents gaps between the scopes.

| Root obligation | Owner |
|---|---|
| Early RSS stub, before product implementation | Footprint scope |
| T1–T14, T21 master-key/identity portion, T22 command/census | Core scope |
| T15–T20, T21 config portion, T23 source guard, ten-site/error table | Integration scope |
| AC13 metric instruments and tests that move each | Core and integration, checked at assembly |
| Harness switch, local M-hol driver and clean/dirty audit accounting | Harness scope |
| Config/operator documentation at its owning sources | Guidance scope |
| AC3 existing tests, AC5–AC11 real lane/security evidence, AC12–AC14 completeness | Final assembly/acceptance scope |
| AC1 RED/GREEN and named PASS mapping | Each test-first scope; complete mapping at assembly |
| AC2 named exact-head crypto sign-off | Named reviewer, recorded on the root; verified by merger |

Use Bazel, active hooks, owning AGENTS instructions, source generators and
`make bazel-sync`. Filtered evidence must include literal named PASS lines.
The final source passes the required root section 6 targets and `make check`.
New API/dashboard work, new modules, carrier changes and broadened architecture
return to the architect. Docs are edited at source, with public terminology
and navigation checks. No artificial RED is required for measurement,
documentation or source assembly.

Complexity is zero growth against the pinned target merge base. If that base
is green, the canonical merge check is green. Otherwise retain base and merge
rows with none worse, and measured `COMPLEXITY_BASE_REF=<base> make complexity-diff`
with no new/regressed row or deletion of a still-live function. Judge the
printed lines, not exit zero; unmeasurable is not evidence. The feature leaves
`engdocs/complexity-baseline.json` unchanged.

## Measurements and stops

| Item | Requirement fixed by architect |
|---|---|
| Early box stub | Original VmRSS tripwire fired; report closed under `ga-1cwqovng`, retaining that history and the NF-RSS readings |
| M-hol | Real TLS/websocket, local host, N=200 for unloaded/saturated/throttled reader; all nine p50/p95/p99 values, ratio and host load. Saturated p95 ≤50 ms; deterministic writer priority is CI's test |
| M-hol miss | Above 50 ms with load1 greater than nproc permits one further run, both retained; mail architect. No credits, second connection or smux before reply |
| Controller memory | Five sessions, highest before/after at least 60 seconds idle: PASS ≤173,804 kB; AMBER through 180,224 kB continues with readings mailed; above that stops |
| Box memory | NF-RSS: PASS ≤25,600 kB, AMBER through 51,200 kB (continue and mail readings), STOP above 51,200 kB at idle or after 100 execs. AC6 reports actual product-box figures; 25 MiB remains unrebased |
| P2 apiserver result | Zero steady-state controller-identity pods/exec, immediate typed outage with no SPDY fallback; start-path execs remain |
| Reconnect | Restart controller with five live sessions, report registration/recovery without pod recreation; no P3 50-box or 100 ms gate |

For product-box AC6, collect at least five idle samples beginning at least
60 seconds after startup, about 15 seconds apart, then at least five samples
after the 100th exec finishes. Retain VmRSS, VmHWM, RssAnon, RssFile and
RssShmem in every sample, plus container `memory.current` and `memory.stat`
anon/file/file_mapped/kernel. Record PID, timestamps, load1, nproc, source SHA,
image config and registry manifest identifiers, N and method. A reading above
the NF-RSS STOP line stops final assembly and returns to the architect; this
adds no prebuild gate. The controller retains its existing VmRSS growth rule,
with RssAnon/RssFile beside it for context. Total/file RSS and cgroup readings
stay visible; they are not substitute box acceptance metrics. Evidence of
file-page charging causing pressure or eviction also reopens the ruling.

Only CLEAN counted blocks support the audit verdict. Reuse `[orders] skip`,
the 100 ms process census and P1's B1/B2/B3 accounting. Helpers can share the
controller identity; DIRTY blocks stay visible and are excluded. The direct
30-second ListRunning remains outside the per-op claim. Every number retains
its command, actual source SHA, image digest, N, method and city artifact path.

The lane verifies tini/reaping, wrapped versus unwrapped pgrep, Secret mount
mode under actual UID/GID/fsGroup, no pod listener, no canary credential in
specs/frames/logs, the constrained RBAC diff and owned-resource teardown.
U-11's RPP-shim spike may legitimately report a negative finding.

## Risk, publication and completion

D5 is merge-only. No named-reviewer absence blocks building, testing or review.
Before any P2 PR merges, and every handshake-containing or channel-enabling
slice, the reviewer must write this on `ga-38jje5k2` for the actual merge head:

`CRYPTO-REVIEW-SIGNOFF: PASS reviewer=<name> date=<date> commit=<sha>`

The merger verifies the SHA or the reviewer's explicit restatement. PM,
validator and builder never author that line. The mayor supplies the name to
the operator before merge. Rejection of option B returns to the architect;
implementers do not switch to the mTLS fallback themselves.

The architect accepts a temporary, authenticated LAN-reachable listener for
lane measurements under the amended reachability ruling. P0 recorded that
this host's LAN firewall zone opens high TCP ports. PM flags that existing
exposure to mayor; it is not a new firewall authorization. Runtime config
uses one specific default-route address and per-run port, auth always on,
with `ss` evidence before/during/after. Wildcard-only reachability, a persistent
firewall/global Podman change, auth bypass or unverifiable teardown stops for
the architect. An operator may choose the separate host-loopback alternative;
this package changes no host-wide configuration.

All scopes publish only their work branches and return exact artifacts to PM
and mayor on the existing root. Ordinary review records are allowed; their
normal deploy-mint step is replaced by this explicit cohort return. PM/mayor
coordinate fresh ordinary review and the complete gate on the assembled
source, with every acceptance obligation reported honestly. D5 adds no
prebuild, test or review dependency. Before merge, its sign-off must cover
the actual publishing head: a source-head sign-off does not automatically
cover a later gate-record commit, so the named reviewer restates it when
the head changes. Intermediate review evidence is not final-head clearance.

The root remains open, unassigned and unrouted as a parent record after PM
planning. Closing it on plan delivery would release P3 before P2 lands.
Only actual landing plus the architect's section 9 handoff permits normal
completion: package/schema/API names, ten-site table, config/annotation/Secret
layout, AC5–AC8 measurements, mount/tini results, deviations and verified
architect mail with the sign-off reference. Do not close the root with a
blocked work outcome.

P3 retains the helper/poller/CLI-direct identity and pods/exec risks, RBAC/CR-1
work, typed operations and latency target. DESIGN-2 is separately approved
and remains outside P2. Tracker import is a no-op: no installed external
tracker skill was found; all work descends from the existing bead design.
