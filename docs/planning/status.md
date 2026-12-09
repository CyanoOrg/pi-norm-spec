# Development Status

## Resume here

- `v0.1.0-beta.3` shipped on 2026-10-24 from `8c2b626`. It carries
  D019 multi-target context and the layout index through
  `norm-adapter-engine =0.1.0`, verified on pi `1.4.0`. The npm `beta` tag
  points to `0.1.0-beta.3` and `latest` to `0.1.0-beta.1`.
  [Beta.3 release review](beta3-release-review.md)
- The published beta.3 passed the request-level lifecycle follow-up
  on Pi `1.4.0`. The next release scope can be evaluated from this
  baseline, host compatibility, and any upstream pin changes. WS-E
  adoption follows the upstream `collect/v2` release and SDK support.
  [WS-E](beta1-readiness-plan.md#ws-e--collectv2-adoption-after-norm-spec-020)

### Post-beta.3 request verification (2026-11-27)

The probe installed the exact npm beta.3 release into a fresh Pi agent
directory, used its packaged native bridge and norm-spec `0.1.0-rc.1`
payload, and captured outgoing requests at a loopback SSE provider.
Separate fixtures exercised built-in tools and a shell call to the
packaged CLI. Pi RPC delivered the status and notification events for
the empty and failure sequence.

- A direct first `write` into an unvisited sibling scope showed the
  target rule on the request after the tool result. A separate `read`
  followed by `edit` delivered the rule in the request issuing the edit.
  Invoking the packaged `norm collect` on the existing parent before
  writing delivered the target rule in the previous tool result, which
  was visible in the request issuing the new-file write.
- Reading five sibling directories in order (`a` through `e`) left
  scopes `e, d, c, b` in the final request. The evicted `a` rule was
  absent, and the shared root rule appeared once in every request.
- Removing, restoring, invalidating, and restoring the root declaration
  produced context counts `1, 0, 1, 0, 1` in order. The empty request
  emitted `norm: empty @ .`. The invalid request emitted
  `norm: context failed` and a notice containing `norm/parse/not-a1`.
  Both requests dropped the prior convention message. Recovery restored
  one copy of the rule and the normal status.
- The Pi Skill now documents the four-target working set, the layout
  index, next-request timing, and explicit collection before a write.
  [Pi Skill](../../skills/pi-norm-spec/SKILL.md) ·
  [DSH lifecycle scenarios](https://github.com/CyanoOrg/dsh-norm-spec/blob/main/docs/planning/reminder-lifecycle-plan.md)

### Scope handoff and lifecycle follow-up (2026-12-09)

Isolated Pi `1.4.0` sessions installed the published `0.1.0-beta.3`
package and used a loopback provider. Request markers distinguished the
ephemeral convention message from ordinary tool history. The failure
and layout fixtures also captured Pi RPC status and notification events.

- In one turn, the fixture read and wrote A before issuing its first
  write in B. A and the root were still in the automatic message.
  A direct B write received B's rule on the next request. Explicit
  `norm collect` for B delivered it in the request issuing the write,
  which then carried the root both in the reminder and in the result.
  After B was written, the automatic message still contained A.
- Renaming the old A directory away and then reading B successfully
  cleared the entire automatic block and reported collection failure.
  The earlier explicit B collect result stayed in the request.
- Reading a nonexistent directory after a successful read in B drove
  B's automatic body count through `0, 1, 0, 0` across the four
  requests, even after a successful re-read in B. The RPC notice
  reported `norm/path/not-found`.
- A single built-in write to `.norm` refreshed both the rule and the
  layout before the next request. In one parallel batch containing
  both a `.norm` write and a regular Markdown write, the next request
  had the new rule and the old layout. Both mutations ran through
  post-edit validation.

The next target and layout acceptance cases are tracked in the
[context design](gate-d-design.md#working-scope-handoff-follow-up) and
[post-edit design](gate-d-post-edit-validation-design.md#per-call-layout-refresh-follow-up).
Use these baselines for WS-E and for any subsequent lifecycle patch.

## Earlier execution milestones

- The first public beta, `v0.1.0-beta.1`, shipped on 2026-09-05 with a signed
  tag. The GitHub Pre-release included five tarballs, five checksums, and the
  aggregate candidate inventory. Five npm packages went out under the `beta`
  dist-tag. Gate A, Gate B, and Gate C are complete.
  Gate D's functional Alpha checkpoint is complete at exact package-inclusive
  candidate `f080395` with all four native hosted targets green.
- D010 closes the enforcement-scope checkpoint: the pinned A1
  hard-enforcement subset is empty. No blocking `tool_call` handler is
  authorized for the current contracts. The approved future escape is
  exact-call only and requires final-input integrity from pi.
- D011 accepts serialized post-edit `.norm` validation as bounded soft
  feedback for successful built-in `write` and `edit` results. Exact candidate
  `e74c4e1` passed the TypeScript suite and full release-derived
  real-host/package paths on all four native hosted targets. The decision does
  not authorize blocking, rollback, shell parsing, or project-compliance
  claims.
- D012 fixes the Gate E production topology as one root package and four exact,
  same-version native optional packages, plus release manifests, a bundled-CLI
  launcher, retained candidate artifacts, real `pi install` gates, and a first
  public `0.1.0-beta.1` rehearsal. E1 is complete and its closure commit
  `dd9ce84` is on `main`. E2 is complete at exact candidate `1b820ff`; public
  hosted run `31787516114` passed the root candidate, four fixed native
  candidates, and aggregate five-package inventory and retained all eleven
  review artifacts. D013 opens the protected canonical GitHub repository;
  E3-E4, tags, Releases, npm ownership, and publication remain pending.
- D014 accepts three organization teams and layered `main` integrity, quality,
  and review rules. Only the human release-manager team may bypass the review
  layer for an already approved, exact hosted-green fast-forward; integrity,
  strict CI, and immutable tags have no bypass. The three replacement rulesets
  are active and read-back verified; the monolithic `main-protection` ruleset
  is disabled with its configuration retained.
- The reviewed exact E2 candidate `1b820ff` is integrated on `main` through
  the protected path, and D016 tracking normalization (WS-A of
  `docs/planning/beta1-readiness-plan.md`) merged at `beac8fb` with hosted
  run `33831645074` green across all eight required checks: `read`/`edit`
  tracking now normalizes to the parent directory with `file_path` as a
  harmless alias, covered by a unit matrix and a real-pi-host subdirectory
  re-scoping E2E wired into `scripts/check-upstream-release.sh`.
- Beta.1 post-publication soak and watch. The exact candidate
  `063737c` (PR #8, hosted run `33941813746` green) was tagged
  `v0.1.0-beta.1`, released as a GitHub Pre-release with eleven assets, and
  published to npm — four native packages first, then root, all under the
  `beta` dist-tag. The post-publication
  smoke passed the real `pi install
  npm:@cyanoorg/pi-norm-spec@0.1.0-beta.1` path end to end: managed
  install, sealed-payload boot, injection with D016 re-scoping, post-edit
  warnings surfaced as status feedback, and the remove/reinstall recovery
  path. `docs/planning/beta1-release-review.md` records the E4 review.
- 2026-10-23: the maintainer host line is pi `1.2.0` (major upgrade with
  the 2026-10-14 configuration migration). A post-migration settings source
  path surfaced the by-design `root-release-invalid` sealed-payload failure;
  the environment was fixed with the published beta (`pi install
  npm:@cyanoorg/pi-norm-spec@0.1.0-beta.1`, verified structurally), and a
  pre-migration stale path means the extension had been silently absent
  under the old settings. D017 adopts pi 1.x as an explicit verification
  gate: the next sequenced work is the host-compatibility plan
  `docs/planning/pi-1x-host-compat-plan.md` (H1 development identity → H2
  full gates under `1.2.0` → H3 peer-range declaration), then WS-D (SDK
  convergence, multi-target, layout index) per the readiness plan. WS-D SDK
  convergence remains approved to start during norm-spec's soak window
  (2026-09-05 onward) — pure downstream integration work with dsh-norm-spec
  that does not touch norm-spec — but not before H2 is green. Record
  correction: the registry shows `latest = 0.1.0-beta.1` on all five
  packages; npm assigns `latest` at first publication and it cannot be unset,
  so the E4-era "`latest` intentionally unset" wording was not representable.
  Installs pin the exact version or `@beta`; re-check the tag map at every
  release review so only a deliberate stable promotion moves `latest`.
- 2026-10-23 (H1/H2 evidence): the host-compatibility plan's first two
  workstreams are complete on branch `build/pi-1x-sdk-identity`. H1 pins the
  SDK identity at `1.2.0` (release-manifest host binding and its identity
  test updated; TypeScript suite 55/55). H2 is green under `1.2.0`: `cargo
  fmt`/`clippy`/`test`/`doc`, and `scripts/check-upstream-release.sh` end to
  end — sealed payload, 82-case conformance, collect/validate, persistent
  bridge, real-pi Alpha host, production-shaped install, and the real
  package-manager path including visible missing-platform and stale-version
  failures. A real-binary smoke (`pi -p` in a one-convention fixture built
  with the sealed `norm init --profile convention`) returned the injected
  marker token verbatim, proving per-turn context injection on the genuine
  `1.2.0` host; `/norm-status` rendering is TUI-only and not observable in
  print mode. H3 is complete on the same branch: both the workspace and
  `packages/root/package.json` declare the verified advisory peer range
  `>=0.84.1 <2` (pi installs run `--legacy-peer-deps`, so the range is
  identity, not enforcement). D017's local scope is closed; the next
  publication carries the new host binding and peer range.
- 2026-10-23 (WS-D start): the SDK convergence workstream opened per the
  readiness plan. The 2026-10-23 audit found the shared engine modules
  (`norm_protocol.rs`, `prompt_context.rs`) identical modulo identity
  strings, with dsh-norm-spec `0.2.1` additionally carrying the operating
  `multi_prompt_context.rs`, `layout_index.rs`, and scan wire-format mirror
  (1,436 versus 699 lines here). D018 fixes the structure — a standalone
  family SDK repository parameterizing only the three dsh-norm-spec D001
  identity points, adapters pinning exactly, extraction from dsh-norm-spec
  `0.2.1` cross-checked against this repository — with the phase plan and
  gates in `docs/planning/wsd-sdk-convergence-plan.md`. D018 awaits
  maintainer approval in its pull request; Phase 1 (repository skeleton and
  extraction) starts only after it.
- 2026-10-24 (WS-D Phase 2 swap): `pi-norm-engine` internals now come from the
  family SDK `norm-adapter-engine` pinned `=0.1.0` — `norm_protocol.rs` and
  `prompt_context.rs` became facades over the SDK, the crate keeps only the
  pi `AdapterIdentity`, the upstream pin, and the adapter-local surface, and
  the bridge passes the identity explicitly at its single projection call
  site. `UpstreamError` owns its code as `String` because SDK error codes are
  runtime-built; the wire format is unchanged. Verification: fmt/clippy/test/
  doc and the TypeScript suite (55/55) green, `scripts/check-upstream-release.sh`
  end to end green under the swap (checksum, sealing, identity, 82-case
  conformance, collect, validate, persistent bridge, real pi Alpha host,
  production-shaped installation, real package-manager path, bundled
  launcher), with byte-identity locked upstream by the SDK's dual-identity
  golden fixtures. `docs/ARCHITECTURE.md` records the provenance change in
  the same commit; the convergence plan closes Phases 0-2.
- 2026-10-24 (WS-D Phase 3 implementation): D019 shipped on
  `feat/phase3-multi-target-layout`. The bridge gained additive `scan`,
  `layoutIndex`, and `promptContextMulti` methods (D019 target rules:
  non-empty, duplicate-free, capped at 4); the extension tracks a recency
  set, injects the multi-target context with the cached layout-index
  prefix block, refreshes the layout at session start and after
  successful `.norm` edits, and serializes bridge requests client-side
  after the one-active-operation race surfaced in the Alpha gate. The
  full `check-upstream-release.sh` chain is green under the new flow:
  82-case conformance, persistent bridge with three-method assertions,
  real pi Alpha host, re-scoping with recency semantics, production
  installation, and the real package-manager path.
- 2026-10-24 (H4 + beta.3 preparation): pi `1.4.0` shipped and the
  maintainer upgraded (new managed install location). Full-text changelog
  scan of 1.3.0/1.4.0 found zero overlap with the consumed surface — the
  one extension-affecting change (`before_provider_headers` attribution)
  is an event this adapter never registers, so no adaptation was needed.
  H4 re-verification on `build/pi-1x-host-1.4.0`: devDependency pinned at
  exactly `1.4.0`, identity test updated, and the full local gates plus
  `scripts/check-upstream-release.sh` green under the new SDK. The branch
  also carries the `0.1.0-beta.3` release preparation (D019 entries plus
  the host-line change promoted in the changelog;
  `docs/planning/beta3-release-review.md` records the checklist), and the
  live resumed session kept byte-identical beta.2 injection under
  `1.4.0` throughout.
- 2026-10-24 (beta.3 published): `v0.1.0-beta.3` is out — five npm packages
  under the `beta` dist-tag from the exact tagged candidate `8c2b626`
  (push-event run 40092003751), signed tag verified, GitHub Pre-release
  with eleven assets, and the post-publication smoke green on the pi
  `1.4.0` binary: packuments refreshed before install, platform binaries
  verified, and a fresh process returned both the multi-scope marker and
  the layout description token — the first live dual-block confirmation.
  The beta.3 review checklist is closed; `docs/planning/beta3-release-review.md`
  carries the evidence.
- 2026-10-24 (beta.2 preparation): `0.1.0-beta.2` release preparation landed
  on `release/0.1.0-beta.2` — workspace and all five package identities
  bumped, `[Unreleased]` promoted with the D017 host line, D018 SDK
  adoption, and dependency-hygiene entries, version assertions updated
  (engine identity test, contract identity fixture, package-runtime and
  package-candidate expectations), and `docs/planning/beta2-release-review.md`
  recording scope, evidence, and the publication checklist. All local gates
  green under the new identity.
- `docs/planning/pi-final-tool-input-request.md` turns the pi prerequisite into
  a minimal non-transforming admission-hook request. The request was posted on
  pi issue #7092 on 2026-08-13 and accepts source-ordered clearance followed by
  concurrent dispatch. The issue remains auto-closed; no maintainer acceptance
  or released host capability is recorded.
- D005 fixes the upstream boundary as `norm` CLI subprocesses. D006 fixes the
  first distribution path as verified platform-specific optional packages with
  the complete runtime/conformance payload. D007 fixes one pi-specific Skill
  and a non-destructive, one-notice cold start.
- `package.json` records the exact product, format, machine API, suite,
  case-count, digest, and bridge identities. The Rust engine now embeds the
  corresponding release tag, exact source revision, four public asset names,
  and four SHA-256 values.
- The Rust bridge resolves only a sealed payload: it verifies exact inventory,
  every payload byte, the retained release checksum line, release manifest,
  source revision, contract lock, and every locked contract file before process
  execution. There is no `PATH` or sibling-checkout fallback.
- The production bridge now exposes bounded JSONL frames, unique request IDs,
  one active semantic operation, targeted cancellation, typed startup/fatal
  events, and acknowledged shutdown. The thin TypeScript client owns one child
  per ExtensionAPI session, rejects pending work on malformed output or crash,
  and never silently restarts or falls back.
- D009 adds `pi-norm-spec/prompt-context/v1`. Rust renders every normalized
  convention without loss or reordering and fails above 256 KiB instead of
  truncating. Pi's `context` event recollects before every provider turn and
  appends one hidden custom message only to the event copy; built-in tool paths
  select the next target.
- The adapter registers one pi-specific Skill. A compatible zero-`.norm`
  project receives one session-bounded onboarding notice and no project write;
  runtime and collection failures remain distinct visible errors.
- The shared package resolver recognizes exactly four versioned optional
  packages, rejects Linux without positive glibc evidence, matches strict
  root/platform release identities, and then resolves only package-local paths.
- The lower-level rehearsal and retained candidates now share one production
  staging implementation. A clean exact revision can retain the root or one
  native package plus checksum; hosted aggregation requires exactly all five
  archives and five checksum files before emitting the versioned inventory.
- D012 converts that proven shape into a production contract without treating
  rehearsal tarballs as release candidates. All five package names were absent
  from npm when checked on 2026-08-14, but that is not ownership or reservation
  evidence and must be rechecked at release preparation.
- The canonical GitHub repository is public. Active rulesets protect `main`
  and immutable `v*` tags; Actions use pinned selected dependencies, a
  read-only token, and approval for every external contributor workflow.
- Active `main-integrity`, `main-quality`, and `main-review` rulesets now
  protect `main`. Only the human release-manager Team can bypass review; the
  active automation identity cannot bypass any layer. The predecessor
  `main-protection` ruleset is disabled rather than deleted.
- Hard enforcement and escape are intentionally not implemented under D010.
  D011 post-edit validation is complete without blocking or rollback. E1 is
  complete and E2 hosted aggregation is closed, but no npm package is
  published; E3 real `pi install` evidence remains pending.
- The local `.opencode/skills/norm-spec/` adoption-rehearsal copy is ignored and
  is not a product resource.

## Verification

Gate D enforcement-scope decision on 2026-08-13:

- the maintainer approved D010's empty hard-enforcement subset and exact-call
  future escape boundary;
- the decision rejects blocking based on prose, private downstream `.norm`
  fields, shell parsing, custom-tool path inference, and broad bypass flags;
- hard enforcement remains gated on both an upstream typed operation-policy
  contract and pi final-input/parallel-mutation guarantees.

Pi host-prerequisite discussion on 2026-08-13:

- pi-norm-spec posted a focused consumer follow-up on existing issue #7092:
  <https://github.com/earendil-works/pi/issues/7092#issuecomment-5280143858>;
- the request asks for a non-transforming admission phase after argument
  transforms and revalidation, while keeping policy semantics downstream;
- a batch-wide barrier is not required; documented source-ordered clearance
  followed by concurrent dispatch is acceptable;
- the issue is still auto-closed and has no maintainer response, so D010's
  current empty hard-enforcement subset is unchanged.

Gate D post-edit validation decision on 2026-08-13:

- D011 limits automatic validation to successful built-in `write` and `edit`
  results and reuses the sealed bridge `validate` operation;
- requests are serialized in session-local completion order so the bridge's
  one-active-operation contract remains intact;
- findings and operational failures become bounded tool-result feedback, while
  green results remain transient and the original tool result is preserved;
- the result is not a filesystem snapshot, enforcement decision, rollback, or
  proof that an arbitrary project mutation complied with `.norm` guidance.

Gate D post-edit validation local implementation on 2026-08-13:

- `6697b09` registers successful built-in `write`/`edit` result handling,
  session-local FIFO validation, exact response validation, bounded feedback,
  cancellation, and distinct failure presentation;
- `193aa48` expands the extension suite to 23 passing tests covering the
  trigger matrix, green/findings, preservation, malformed/operational failure,
  cancellation, eight-finding/8 KiB bounds, and concurrent-result FIFO order;
- the full local `aarch64-apple-darwin` release-derived gate passed checksum,
  sealing, exact identities, 82/82 conformance, persistent bridge lifecycle,
  direct real-pi green/finding feedback, and the same behavior after installing
  the packed root plus native runtime packages;
- the local candidate is not the hosted closure point; Linux, macOS ARM/Intel,
  and Windows must pass the final branch commit before this slice closes.

Gate D post-edit validation hosted verification on 2026-08-13:

- GitHub Actions run `31707315003` completed successfully and is bound to exact
  implementation/status candidate
  `e74c4e170623093b58394a9dac88c46a685610c3`;
- `rust-quality` passed public-history scanning, formatting, strict Clippy, all
  21 Rust tests, and rustdoc; `extension-quality` passed clean npm installation,
  TypeScript typechecking, and all 23 extension tests;
- Linux x64, macOS arm64, macOS x64, and Windows x64 each passed the TypeScript
  bridge lifecycle, all Rust tests, and the exact native upstream release
  payload gate;
- every native job therefore retained checksum and sealing verification, exact
  identities, 82/82 conformance, persistent bridge lifecycle, the real pi
  Alpha host, green/finding post-edit feedback, and package-shaped installation.

This closes D011. The follow-up closure commit changes documentation only; the
tested implementation, extension, tests, and release-derived gate remain
exactly those from `e74c4e1`.

Gate E distribution decision on 2026-08-14:

- D012 selects root `pi-norm-spec` plus Linux x64 glibc, macOS arm64/x64, and
  Windows x64 optional packages at one exact version;
- source-controlled publish inputs and versioned root/platform release
  manifests must bind the full pi revision, package/runtime APIs, target, and
  exact norm-spec release asset before the sealed bridge handshake;
- the root package exposes a non-semantic launcher for bundled `norm` and
  conformance access without a shell, parser, filesystem fallback, or `PATH`;
- fixed native jobs must retain five tarballs and checksums, aggregate-verify
  their identity, and then use isolated `PI_CODING_AGENT_DIR` roots for the real
  version-pinned pi package-manager path;
- `0.1.0-beta.1` is the first public rehearsal. Visibility, rulesets, tag,
  GitHub Pre-release, npm ownership, platform-first publication, and root
  publication remain individual maintainer checkpoints;
- D010 remains unchanged: Gate E verifies the absence of false enforcement
  claims and does not wait for or simulate hard blocking.

Gate E distribution design local verification on 2026-08-14:

- `9692f18` records D012, the stable architecture/protocol boundary, and the
  complete E1-E4 design; `435ee72` synchronizes the repository entry points,
  Roadmap, execution plan, and current objective;
- direct npm registry requests returned HTTP 404 for the selected root and four
  platform names; this proves only current absence and grants no ownership;
- the pinned pi `0.84.1` package-manager documentation and implementation were
  checked for versioned npm installation, isolated package roots, dependency
  installation, and `PI_CODING_AGENT_DIR` test isolation;
- `cargo fmt --check`, strict workspace Clippy, all 21 Rust tests, rustdoc with
  warnings denied, TypeScript typechecking, and all 23 Extension tests passed;
- strict canonical validation returned two files, zero errors, and zero
  warnings; the public-history and branch whitespace checks passed;
- this is local design evidence only. The exact branch candidate still requires
  hosted Rust, Extension, Linux, macOS ARM/Intel, and Windows confirmation.

Gate E E1 local implementation on 2026-08-14:

- `034528a` adds five source-controlled publish manifests and package docs, with
  one exact root optional-dependency set and Linux `libc=glibc` metadata;
- the shared JavaScript resolver generates and strictly parses bounded
  `pi-norm-spec/package-release/v1` root/platform identities, rejects unknown
  libc, package absence, unsafe paths, malformed manifests, and identity drift,
  and passes only explicit package-local paths to the TypeScript adapter;
- the source-controlled launcher emits `pi-norm-spec/package-runtime/v1` or
  directly spawns bundled `norm`/conformance without a shell. A real installed
  run exposed a macOS `/var` versus `/private/var` main-module comparison bug;
  the committed thin bin wrapper removes that path-identity dependency;
- TypeScript plus checked JavaScript and all 29 Extension/package tests pass.
  The exact `034528a` macOS arm64 release-derived run also passed checksum,
  sealing, 82/82 conformance, persistent bridge, real pi Alpha behavior,
  production-shaped root/platform inventories, isolated installation, runtime
  identity, bundled compatibility, and bundled full conformance;
- the two temporary tarballs were deleted after the local run. This is E1
  implementation evidence, not E2 retained-candidate or publication evidence;
  all six hosted jobs remain required before E1 closes.

Gate E E1 hosted verification on 2026-08-14:

- GitHub Actions run `31779549564` completed successfully and is bound to exact
  package-contract candidate
  `486be760a288b87737a01db9cb75e8d36b0527bc`;
- `rust-quality` passed public-history scanning, formatting, strict Clippy, all
  21 Rust tests, and rustdoc. `extension-quality` passed clean npm installation,
  checked TypeScript/JavaScript, and all 29 Extension/package tests;
- Linux x64 glibc, macOS arm64, macOS x64, and Windows x64 each passed the Rust
  tests and exact native upstream release gate. That gate generated the
  source-bound root/platform manifests, checked both tarball inventories,
  installed the production-shaped pair, exercised the real pi Alpha paths, and
  ran bundled runtime identity, compatibility, and complete 82/82 conformance;
- this closes E1 without retaining candidate tarballs or claiming `pi install`,
  public visibility, npm ownership, tagging, release creation, publication, or
  hard enforcement. Those remain E2-E4 or D010 checkpoints.

Gate E E1 `main` closure on 2026-08-14:

- `dd9ce84f11ad3f89e9802a50f66984bd85c78b62` is the exact E1 closure commit
  now on `main`;
- branch run `31779946288` passed all six jobs at that exact SHA before the
  fast-forward;
- main run `31780514641` attempt 1 failed before any runner started: all six
  jobs have zero steps and no runner assignment. This is not contradictory
  code/test evidence, but the main-run rerun remains an explicit hosted
  infrastructure checkpoint.

Gate E E2 local implementation on 2026-08-14:

- exact implementation candidate
  `6b924e6874f26feb42edafe78374d707add041f7` replaces duplicated rehearsal
  staging with one root/platform staging implementation and adds clean-tree
  root/native candidate builders;
- each retained archive is verified after final `npm pack` for safe bounded
  inventory, exact source manifest and release identity, native target, sealed
  upstream release manifest and payload-lock inventory, every locked file
  digest, and the exact upstream archive checksum line;
- `pi-norm-spec/package-candidate/v1` aggregate verification requires exactly
  five tarballs plus five exact checksum files, binds every file digest and
  size to the full source revision and package/upstream identities, and writes
  a new inventory without publication credentials;
- all 31 TypeScript/Extension/package tests pass, including complete synthetic
  five-package aggregation and checksum-drift rejection. Rust formatting,
  strict Clippy, all 21 Rust tests, and rustdoc with warnings denied also pass;
- the exact commit produced and verified a 17,515-byte root candidate with
  SHA-256 `81cb179dda7d345d0c96fc97f185b8d06c8a8271d4e429f30603c17a3e358745`;
- the exact macOS arm64 release-derived path produced and verified a
  4,068,956-byte native candidate with SHA-256
  `e814a0cbcc14fb38e8ec57e4675ec88734dd05edabb580f5f7c9e67f13dfb359`,
  after checksum, sealing, 82/82 conformance, persistent bridge, real pi host,
  isolated installation, runtime identity, bundled compatibility, and bundled
  conformance all passed;
- these ignored local files prove the production root and one native path, not
  the four-platform E2 closure. The exact branch commit still requires hosted
  root, Linux, macOS ARM/Intel, Windows, artifact upload/download, and aggregate
  inventory confirmation.

Open-source visibility checkpoint on 2026-08-14:

- the maintainer approved D013 and changed `CyanoOrg/pi-norm-spec` from private
  to public without creating a tag, GitHub Release, npm package, or publication
  credential;
- pre-public review covered every reachable commit, all remote refs, 24
  available historical Actions logs, and artifact metadata. The remaining
  quota-failed run had no steps or logs. No credential, private workspace term,
  extra branch-only commit, tag, or retained artifact was found;
- the access surface contains three expected administrators and no deploy key,
  webhook, Actions secret, or deployment. The public description now states
  path-scoped context and validation feedback without a false enforcement
  claim;
- active ruleset `main-protection` (`20838523`) blocks deletion and force
  pushes, requires linear signed history, one approving review with resolved
  threads, and initially required the existing six hosted checks. Its bypass
  list was and remains empty, so administrators also use the protected PR path;
- active ruleset `release-tag-immutable` (`20838531`) blocks deletion, update,
  and non-fast-forward movement for `refs/tags/v*`;
- Actions allow GitHub-owned actions and `dtolnay/rust-toolchain` only, require
  full-SHA references, grant a read-only default token that cannot approve pull
  requests, and require approval for all external-contributor workflows;
- private vulnerability reporting, Dependabot security updates, secret
  scanning, and push protection are enabled.

Gate E E2 hosted verification on 2026-08-14:

- GitHub Actions run `31787516114` completed successfully and is bound to exact
  candidate `1b820ff0a5e37f8e8ab253da80c9562028631fe2`;
- all eight jobs passed: Rust quality, Extension quality, root candidate, Linux
  x64, macOS arm64, macOS x64, Windows x64, and aggregate candidate set. The
  Windows path includes the real npm CLI invocation and drive-letter-safe tar
  verification fixes from `f17b18e` and `1b820ff`;
- Actions retained exactly five raw `.tgz` files, their five raw `.sha256`
  files, and one `pi-norm-spec/package-candidate/v1` inventory. No artifact is
  expired and no publication credential or package upload was used;
- the inventory binds source repository `CyanoOrg/pi-norm-spec` and exact
  revision `1b820ff0a5e37f8e8ab253da80c9562028631fe2`, upstream norm-spec
  `v0.1.0-rc.1` revision `5c781964b6d9b11c52f29e5b6e2bbe13c25a5ee0`,
  the 82-case contract digest, one root package, and all four native targets;
- retained archive SHA-256 values are root
  `67217c7f88586565a05499171f60b5bb181057e9c4d9a65c1961891a2f0d6f72`,
  macOS arm64
  `ca42d00d87f96ddbef2c8773f310b69bf26e5d0cc548c9fa63b6ba411753bf9f`,
  macOS x64
  `ba36b9036bedd95fc170c14b6c64b212d0523f1e0f559668057dc5ea4177df10`,
  Linux x64
  `191feb8c1a530045010144e47a3f49d4ef3ad3d5168a1be7a2d0208a80605123`,
  and Windows x64
  `b8fdfa0bc881de55ae4c8cde41a8ae0be6b5876bb793478bf1641c60f416015c`;
- after both new contexts passed publicly, `main-protection` was strengthened
  from six to eight strict GitHub Actions checks by adding
  `package-root-candidate` and `package-candidate-set`. Its bypass list remains
  empty. This closes E2 without claiming E3, tagging, a GitHub Release, npm
  ownership, or publication.

Gate E E3 local implementation on 2026-09-04:

- `scripts/check-pi-install.ts` exercises the real pi package-manager path
  against isolated agent directories: the managed user-scope npm root
  `<agentDir>/npm` is seeded with the exact root and platform tarballs using
  the same real `npm install --prefix ... --legacy-peer-deps` command shape
  pi itself runs, and `<agentDir>/settings.json` pins
  `npm:@cyanoorg/pi-norm-spec@<version>`;
- the real boot path (`SettingsManager.create` plus `DefaultResourceLoader`
  without factories or in-memory overrides) discovers exactly one extension
  from the managed install root; the real session stack then passes Skill
  loading, root context injection, D016 parent-directory re-scoping after a
  read, green post-edit feedback, and zero-`.norm` cold start without
  project writes;
- negative paths prove a missing platform package fails visibly without a
  `PATH` fallback and a mismatched pinned version never silently loads the
  installed package (the version-mismatch path attempts the real registry
  fetch and fails with a visible 404 for the unpublished name);
- the literal registry fetch of the published name remains impossible before
  publication and belongs to the post-publication smoke at the E4 npm
  checkpoint, matching D012's requirement to validate the public install
  path before stable;
- `scripts/check-upstream-release.sh` runs the gate after the bundled
  launcher checks using its retained root and platform tarballs. Local
  `aarch64-apple-darwin` evidence passed; the exact branch candidate still
  requires hosted confirmation on all four native targets before E3 closes.

Gate E E4 release preparation on 2026-09-04:

- branch `chore/prepare-0.1.0-beta.1` bumps every identity surface to
  `0.1.0-beta.1` (workspace, both crates, root and four platform manifests,
  both lock files, test expectations, and the synchronized README/AGENTS/
  status posture) and promotes `CHANGELOG.md` to
  `[0.1.0-beta.1] - 2026-09-04`;
- local gates passed at the exact candidate: `cargo fmt --check`, strict
  workspace Clippy, all 21 Rust tests, rustdoc with warnings denied, 55
  TypeScript/extension tests, the public-history scan, `npm audit` with
  zero vulnerabilities in both trees, and the full release-derived
  `check-upstream-release.sh` run including the E3 install gate at the
  beta.1 identity;
- the npm ownership recheck recorded all five `@cyanoorg` names as HTTP 404
  (absence only, not ownership) and is repeated before publication;
- the release review record is `docs/planning/beta1-release-review.md`.
  Hosted confirmation of this exact candidate remains before the human
  checkpoints.

Gate E E3 hosted closure on 2026-09-04:

- main run `33844263465` (bound to `1e5836e`) emitted the real `pi`
  package-manager gate success line on all four native targets — Linux x64
  glibc, macOS arm64, macOS x64, and Windows x64 — for the version-pinned
  managed install, boot autoload, Skill, injection with re-scoping,
  post-edit feedback, zero-`.norm` onboarding, and the visible
  missing-platform and stale-version failures; the run itself failed its
  macos-15-intel job when the crash-visibility unit test lost its
  fixed-delay race and skipped the dependent candidate-set job;
- main run `33847311721` (bound to `5a70eba`) passed all eight required
  checks after the crash-visibility test switched from a fixed delay to
  polling, confirming the E3 gate and its timing-insensitivity;
- the literal registry fetch remains reserved for the post-publication smoke
  at the E4 npm checkpoint. This closes E3 without tagging, a GitHub
  Release, npm ownership, or publication.

D014 governance migration on 2026-08-14:

- the maintainer confirmed that `norm-release-managers` contains the two human
  maintainer identities and excludes `cyano-bot`; `cyano-bot` belongs to
  `norm-automation`. The active fine-grained token cannot enumerate
  organization membership, so this membership boundary is maintainer-attested
  rather than API-read evidence;
- the repository API confirms linked teams `norm-maintainers` (`18981923`) and
  `norm-release-managers` (`18981934`) with Maintain, plus `norm-automation`
  (`18981945`) with Write;
- exact governance commit
  `ac030789309574c388ae802e1553e5a46431a22d` is the remote feature head;
  public Actions run `31794793494` passed all eight required checks at that
  exact revision;
- active `main-integrity` (`20844508`) owns deletion, non-fast-forward,
  linear-history, and signed-commit rules with no bypass; active
  `main-quality` (`20844529`) owns all eight strict GitHub Actions checks
  with no bypass;
- active `main-review` (`20844542`) preserves the one-approval,
  stale-review-dismissal, and resolved-thread contract. Its only bypass actor
  is Team `norm-release-managers` (`18981934`) in `always` mode; the active
  `cyano-bot` identity reports `current_user_can_bypass: never`;
- `release-tag-immutable` (`20838531`) remains active with deletion, update,
  and non-fast-forward protection and no bypass; its configuration did not
  change;
- a machine-checked pre-disable audit confirmed that the three new active
  layers exactly reproduced every effective `main` rule while the predecessor
  remained active. After the predecessor was disabled, a second audit found
  exactly six effective rules sourced only from the three new rulesets;
- predecessor `main-protection` (`20838523`) is disabled rather than deleted
  and retains its complete six-rule configuration. The migration did not move
  `main` from `dd9ce84f11ad3f89e9802a50f66984bd85c78b62` or the feature head
  from `ac030789309574c388ae802e1553e5a46431a22d`;
- `bravetwo`, `cyano-org`, and `cyano-bot` currently retain direct Admin while
  the two repository migrations are configured. D014 requires the automation
  identity to return to Write after both repositories' layered rules are read
  back and verified.

Gate D functional Alpha verification on 2026-08-13:

- GitHub Actions run `31684071321` passed at exact commit
  `0e7e46d710c2d3c1e9218b9999d50bae635399b1`: Rust quality, extension quality,
  Linux x64, macOS arm64, macOS x64, and Windows x64 all succeeded;
- every native job completed the sealed public payload step, including all 82
  conformance cases, persistent bridge lifecycle, and the real pi Alpha host;
- `19ee72f` narrows the root tarball to eight runtime/documentation files and
  declares only `extensions/norm-context.ts` as the pi extension entry;
- `2b8f8ca` stages an unpublished native runtime package from the verified
  bridge and complete sealed payload, packs both packages, rejects root-package
  development files, and installs the tarballs into an isolated consumer;
- the real pi package manager discovered exactly one extension from the
  installed root package. Its default resolver found the installed sibling
  native package, after which handshake, Skill loading, root/path injection,
  cold start, and the no-project-write assertion all passed.

GitHub Actions run `31685170165` then passed at exact package-inclusive commit
`f0803952ffb25827e84110afa171b39f6d05a755`. All six jobs succeeded. Linux x64,
macOS arm64, macOS x64, and Windows x64 each emitted the installed-package and
package-shaped-install success markers after completing the sealed payload,
82-case conformance, persistent bridge, real pi host, package discovery, default
runtime resolution, Skill, injection, and cold-start checks. This closes the
Gate D functional Alpha checkpoint without claiming production packages.

Gate D local Alpha verification on 2026-08-13:

- D009 and `docs/planning/gate-d-design.md` bind the implementation to pi
  `0.84.1`'s actual lifecycle: `context` runs before each provider turn, while
  `before_agent_start` does not provide per-turn ephemeral injection;
- implementation commits `cf61b08`, `fbd4f33`, and `6321532` add Rust-owned
  prompt rendering, TypeScript path-scoped context injection, the single Skill,
  and non-destructive cold start; `4f0cc53` adds the real pi Alpha host gate and
  `0c96c6a` proves that cold start leaves the project directory untouched;
- Rust tests cover exact content/order, deterministic rendering, typed empty
  state, 256 KiB fail-closed behavior, bridge parameters, and existing process
  guarantees; all 21 workspace tests pass;
- all 15 Node tests pass and cover root injection, path mapping, replacement of
  prior ephemeral messages, cancellation, visible/recoverable failures,
  notification deduplication, one-notice empty state, and single-Skill resource
  discovery;
- the production client and new bridge method passed against the sealed public
  macOS arm64 `v0.1.0-rc.1` payload with both applicable conventions in exact
  most-specific-first order;
- the pinned real `@earendil-works/pi-coding-agent` host loaded the extension
  through `DefaultResourceLoader`, bound an `AgentSession`, emitted the actual
  ExtensionRunner lifecycle, parsed exactly one Skill, injected root context,
  recollected `docs/.norm` then `.norm` after a read target, and produced one
  zero-`.norm` notice without creating project files;
- the same run retained checksum, sealing, exact identity, complete 82/82
  conformance, strict validation, targeted cancellation, and graceful shutdown.

This is the underlying implementation evidence. The package-inclusive hosted
run above satisfies the remaining functional Alpha condition.

Gate C local implementation verification on 2026-08-13:

- implementation candidate
  `9099547ba41533cec0e99e64555241c8b8cf2920` contains D008, the Rust server,
  thin TypeScript client, ExtensionAPI lifecycle, four-platform CI lanes, and
  the cross-platform real-payload driver;
- `cargo fmt --check`, strict workspace Clippy, 16 Rust tests, and rustdoc with
  warnings denied passed; cancellation tests terminate only the target child;
- a clean `npm ci --ignore-scripts` installed 148 packages and audited 149 with
  zero vulnerabilities; TypeScript typecheck and all eight Node tests passed;
- Node tests prove exact ready/request/shutdown correlation, AbortSignal
  cancellation, startup failure, malformed output, pending-work rejection on
  child exit, UI/status visibility, and no silent restart;
- a real TypeScript client used the sealed public macOS arm64 payload, observed
  exact `v0.1.0-rc.1` readiness, collected both applicable `.norm` files,
  cancelled validation by request ID, and reached `stopped` after shutdown;
- the full native release check again passed checksum, safe extraction, sealed
  identity, 82/82 conformance, collect, validate, ready, targeted cancellation,
  and graceful shutdown without a sibling checkout or `PATH` fallback;
- the real-payload lifecycle check now reuses the production TypeScript
  `BridgeClient`; it has no POSIX FIFO or custom file-descriptor dependency and
  remains included in TypeScript typechecking;
- CI now runs the Node 24 client/lifecycle suite together with the native Rust
  and public-payload checks on Linux x64, macOS arm64/x64, and Windows x64.

Gate C hosted verification on 2026-08-13:

- GitHub Actions run `31677206007` completed successfully and is bound to exact
  implementation/status candidate
  `b95b67ac812a1c538c2e28c75f849ab56942c1c7`;
- `rust-quality` passed public-history scanning, formatting, strict Clippy, all
  16 Rust tests, and rustdoc with warnings denied;
- `extension-quality` passed clean npm installation, TypeScript typechecking,
  and all eight Node lifecycle tests;
- Linux x64, macOS arm64, macOS x64, and Windows x64 each passed the Node 24
  client lifecycle, all Rust tests, and its exact native public-payload step;
- every native payload job emitted both the production-client lifecycle result
  and the full payload result: exact readiness, collection, targeted
  cancellation, graceful shutdown, checksum, sealing, identity, 82-case
  conformance, strict validation, and stable failure behavior all passed;
- the Windows job therefore supplies the missing evidence from failed attempt
  `31676354440`: the corrected driver ran the real Windows executable and
  payload successfully without a FIFO or custom descriptor.

This closes Gate C. The follow-up closure commit changes documentation only;
the tested implementation, bridge client, CI workflow, and payload driver
remain exactly those from `b95b67a`.

Gate C hosted attempt on 2026-08-13:

- GitHub Actions run `31676354440` was bound to exact candidate
  `0a26e76b7b3082008e72f4b14a6688481bc403cf`;
- `rust-quality`, `extension-quality`, Linux x64, macOS arm64, and macOS x64
  completed successfully; the Windows job also passed the Node lifecycle suite
  and all 16 Rust tests;
- the Windows native-payload step exited `141` without emitting a payload or
  bridge assertion. The same step passed on all three Unix runners. The failed
  candidate's lifecycle driver was the only part using POSIX `mkfifo` and
  custom descriptors, so this run does not establish Windows persistent-payload
  behavior and does not identify a Rust protocol or upstream identity failure;
- `9099547` removes that Git Bash FIFO/descriptor path and drives the exact
  sealed payload through the production TypeScript client. The replacement
  passed locally together with checksum, sealing, 82/82 conformance, collect,
  validate, targeted cancellation, and graceful shutdown. Hosted confirmation
  of the corrected exact candidate remains required.

Gate C lifecycle measurement on 2026-08-13:

- a temporary spike used the sealed public `v0.1.0-rc.1` macOS arm64 payload
  bound to source revision `5c781964b6d9b11c52f29e5b6e2bbe13c25a5ee0`;
- after warm-up, 24 equivalent one-shot collect operations measured 41.18 ms
  median / 45.08 ms p95, while one initialized child measured 4.69 ms median /
  5.28 ms p95 for 24 JSONL requests;
- forced child termination was visible in 1.41 ms, replacement handshake to
  ready took 36.90 ms, and acknowledged graceful shutdown took 0.70 ms;
- D008 therefore selects a session-scoped child with explicit readiness,
  request IDs, targeted cancellation, fail-closed crash visibility, and no
  silent restart or one-shot fallback. D005's per-operation `norm` CLI process
  boundary remains unchanged.

Gate B local verification on 2026-08-13:

- the embedded upstream pin identifies tag `v0.1.0-rc.1`, source revision
  `5c781964b6d9b11c52f29e5b6e2bbe13c25a5ee0`, exact compatibility identity,
  and immutable checksums for all four native GitHub Release archives;
- the public `aarch64-apple-darwin` archive and sibling checksum were downloaded
  into an isolated temporary directory; the archive SHA matched
  `a51712eac951aaf1e543548a000ebce62174f3038e5b45606ba7f5b3a5f82dee`;
- safe single-root extraction, no link entries, exact release inventory,
  manifest/source/contract identity, every contract file digest, and sealed
  full-payload inventory/digests passed;
- `norm compatibility` matched the exact compiled pin and
  `norm-spec-conformance` returned pass/complete with 82 declared, 82 executed,
  82 passed, zero failed, and zero not executed;
- bridge collect returned `docs/.norm` then `.norm`; strict validation returned
  two files, zero errors, and zero warnings;
- a zero-`.norm` project returned a valid empty collection, an invalid project
  returned a completed typed validation response with findings, and a missing
  target returned a stable bridge error rather than an empty ruleset;
- unit/black-box coverage rejects checksum drift, post-seal payload changes,
  incompatible identities, missing payloads, and unsupported commands.

Gate B hosted verification on 2026-08-13:

- GitHub Actions run `31671215142` is a completed successful push run bound to
  exact implementation/status candidate
  `28fb61016f55ca9121df82b59bc4c844ff6fb161`;
- `rust-quality` passed public-history, fmt, strict Clippy, all workspace tests,
  and rustdoc with warnings denied;
- `extension-quality` passed clean npm installation, TypeScript typecheck, and
  the extension test command;
- all four native jobs passed workspace tests and the exact
  `Verify the exact native upstream release payload` step:
  Ubuntu 22.04 / `x86_64-unknown-linux-gnu`, macOS 15 /
  `aarch64-apple-darwin`, macOS 15 Intel / `x86_64-apple-darwin`, and Windows
  2022 / `x86_64-pc-windows-msvc`;
- every native payload job downloaded its own pinned public RC archive and
  proved checksum, safe extraction, sealed provenance and content, exact
  compatibility, complete 82/82 conformance, collection, strict validation,
  zero-`.norm` behavior, typed validation findings, and stable missing-target
  failure without a `PATH` or sibling-checkout fallback.

This closes Gate B. The follow-up closure commit changes documentation only;
the tested implementation, upstream asset pins, CI workflow, and protocol
fixtures remain exactly those from `28fb610`.

Bootstrap verification on 2026-08-10:

- `cargo fmt --check` → green.
- `cargo clippy --workspace --all-targets --all-features -- -D warnings` → green.
- `cargo test --workspace --all-features` → 3 tests passed.
- `RUSTDOCFLAGS=-Dwarnings cargo doc --workspace --no-deps` → green.
- `npm ci --ignore-scripts` → 147 packages audited, 0 vulnerabilities.
- `npm run typecheck` and `npm test` → green.
- `bash scripts/check-public-history.sh` → green across the current index and
  all reachable commits.
- The Node 24 GitHub-hosted verification run was green across Rust, extension,
  Linux, macOS, and Windows jobs with no annotations.

## Open-source readiness

- [x] Independent public `0.1` history and product identity.
- [x] Security policy, code of conduct, and structured issue/PR templates.
- [x] High-confidence secret, sensitive filename, and private-path history scan.
- [x] GitHub Actions references pinned to full commit SHAs.
- [x] Private GitHub repository creation, initial `main` push, and first hosted
      Actions run.
- [x] Node 24 Action pins verified green on GitHub without annotations.
- [x] Review reachable history, historical Actions logs, remote refs, retained
      artifacts, collaborators, keys, hooks, secrets, and deployments before
      public visibility.
- [x] Open the canonical GitHub repository without publishing a package.
- [x] Protect signed linear `main` and immutable `v*` tags with active rulesets.
- [x] Restrict Actions, external workflows, and workflow-token permissions;
      enable private vulnerability reporting, secret scanning, and push
      protection.

## Open work

- [x] Resolve and locally verify the exact platform payload for norm-spec
      `0.1.0-rc.1`.
- [x] Implement compatibility, collect, and validate machine-protocol handling.
- [x] Exercise the complete 82-case upstream conformance bundle without skips.
- [x] Confirm the exact candidate's four native hosted payload jobs.
- [x] Measure and decide short-lived versus persistent pi bridge lifecycle
      (D008).
- [x] Implement bridge request/response framing, cancellation, graceful
      shutdown, and TypeScript crash visibility.
- [x] Confirm the exact Gate C candidate on all four hosted targets.
- [x] Implement path-scoped ephemeral injection.
- [x] Implement the pi-specific Skill and zero-`.norm` onboarding notice.
- [x] Define the current machine-evaluable hard-enforcement subset as empty and
      approve the future exact-call escape boundary (D010).
- [ ] Coordinate the norm-spec operation-policy and pi final-input prerequisites
      before reopening typed hard enforcement and escape implementation.
- [x] Implement post-edit validation feedback locally (D011).
- [x] Confirm the final D011 candidate's real-host/package path on all four
      native hosted targets.
- [x] Normalize read/edit target tracking to the parent directory and add
      real-host re-scoping evidence (D016, beta.1 WS-A).
- [x] Define the production five-package distribution and first public beta
      rehearsal contract (D012).
- [x] Implement E1 source-controlled package manifests, release identities,
      libc-aware resolution, and bundled executable access.
- [x] Implement E2 production staging, clean-revision root/native candidate
      retention, final checksums, and exact aggregate-set verification.
- [x] Confirm the exact E2 candidate's retained root plus four native package
      candidates, checksums, and aggregate inventory through hosted CI.
- [x] Verify the E3 version-pinned real `pi install` path on all four native
      targets, including injection and post-edit feedback without blocking.
- [x] Complete E4 release/security review and stop at the public beta human
      checkpoints; the maintainer executed publication on 2026-09-05 (signed
      tag `v0.1.0-beta.1`, GitHub Pre-release, five npm packages under the
      `beta` dist-tag), with the post-publication smoke green.
