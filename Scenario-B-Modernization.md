# Scenario B Modernization

**Purpose:** persistent, English work log and checkable TODO source for the
owner-selected incremental modernization of Dab.

**Operating rule:** facts are dated and linked; owner decisions are labeled;
planned work is not represented as completed behavior. The repository charter
and contributor rules are reviewed in [PR #11](https://github.com/thomas-pendragon/dablang/pull/11).

**Target language design:** owner-confirmed long-term Dab 0.x decisions are
maintained in
[Dab 0.x Language Design Decisions](Dab-0.1-Language-Design-Decisions). They
describe intended semantics, not behavior already implemented by the current
prototype. The incremental path to the first wordfreq acceptance release is
tracked separately in the [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan).

## Current baseline — verified 2026-07-29

| Classification | Current statement | Evidence |
| --- | --- | --- |
| Verified fact | Default branch `master` is `0e986c7b4a77ddb01fccfaeab22e63a856aa79fa`. | [commit](https://github.com/thomas-pendragon/dablang/commit/0e986c7b4a77ddb01fccfaeab22e63a856aa79fa) |
| Verified fact | `master` is currently unprotected. This is a governance gap to report, not a request to change repository settings. | [branch API view](https://github.com/thomas-pendragon/dablang/branches/master) |
| Verified fact | The active `CI` workflow runs only for pull requests and executes `bundle exec rake` with Premake beta8 on Ruby 3.3.12, 3.4.9, and 4.0.5. It does not explicitly run standalone RSpec, examples, sanitizers, or fuzzing. | [workflow](https://github.com/thomas-pendragon/dablang/blob/master/.github/workflows/ruby.yml) |
| Verified fact | In a disposable checkout of the current `master`, the default Rake task passed when supplied the CI Premake binary. It can rewrite tracked generated documentation, so run it outside a change worktree. | [Rakefile](https://github.com/thomas-pendragon/dablang/blob/master/Rakefile) |
| Verified fact | Standalone RSpec reported `70 examples, 1 failure, 16 pending`; the active failure is `spec/compiler/readbin_spec.rb:155`. | [spec](https://github.com/thomas-pendragon/dablang/blob/master/spec/compiler/readbin_spec.rb#L155) |
| Verified fact | There are no open issues or pull requests. Governance PR [#11](https://github.com/thomas-pendragon/dablang/pull/11) was merged as `0e986c7b4a77ddb01fccfaeab22e63a856aa79fa`. | [open issues](https://github.com/thomas-pendragon/dablang/issues), [open PRs](https://github.com/thomas-pendragon/dablang/pulls) |
| Completed maintenance | PR [#9](https://github.com/thomas-pendragon/dablang/pull/9) updated dependencies/toolchain work and fixed the Rings stale-index defect. PR [#10](https://github.com/thomas-pendragon/dablang/pull/10) removed legacy CI. | [#9](https://github.com/thomas-pendragon/dablang/pull/9), [#10](https://github.com/thomas-pendragon/dablang/pull/10) |

The audit at [commit `e3796a6`](https://github.com/thomas-pendragon/dablang/blob/e3796a69c3ac1c0a2cf0c2ffc268a45cfc5acf9d/DABLANG_AUDIT.md) is a baseline risk ledger, not a substitute for live verification.

## Owner decisions

1. **Scenario B is selected.** Incrementally modernize the existing Ruby
   compiler, DAB bytecode format, C++ VM, test corpus, and Rings concept toward
   a usable general-purpose language. The audit recommended a narrower Scenario
   D; that recommendation remains relevant risk evidence but is not the chosen
   direction.
2. **Implementation and tests define current semantics.** README, historical
   design documentation, and TODOs are intent until a characterization test and
   accepted compatibility decision establish a contract.
3. **Safety comes before reach.** Until a later gate proves otherwise, Dab is
   for trusted local source and artifacts. Bytecode loading, Rings, pointer and
   string conversions, ownership, and FFI are safety-sensitive.
4. **Documentation and the Wiki are English.** New planning, governance, and
   contributor material must be English.
5. **No scope expansion by default.** New syntax, package management, IDE work,
   broad standard-library growth, a new backend, or a full rewrite require the
   relevant gate and an explicit decision record.

## Ordered stages and exit gates

| Stage | Outcome | Dependencies | Checkable exit gate |
| --- | --- | --- | --- |
| 0 — Governance and truth | Charter, work log, truth-table plan, dated baseline | owner decision; audit risk ledger | Current behavior, failures, toolchain, and supported scope have current evidence. |
| 1 — Reproducible developer loop | One repeatable build/test route and classified failures | Stage 0 | A clean supported checkout has a documented full gate; RSpec status and generated-file effects are explicit. |
| 2 — Runtime and artifact safety | Bounded artifact, loader, ownership, error, and FFI boundaries | Stage 1 characterization suite | Supported artifacts are validated within stated bounds; unsafe modes are explicit and focused safety evidence is green. |
| 3 — Implemented language core | Small documented and tested subset for types, `nil`, calls, classes, and diagnostics | Stage 2; accepted semantic records | Normative subset docs, positive and negative tests, and compatibility statement exist. |
| 4 — Controlled usability | Only user-backed modules, library APIs, Rings metadata, or tools | Stage 3; one named workflow per feature | A contributor reproduces and maintains the named workflow with the documented gate. |
| 5 — General-purpose reassessment | Continue, narrow, or archive decision | Stages 0–4 and external-use evidence | No critical boundary debt is hidden; the decision cites current evidence. |

## TABELKA — controlled work queue

The MASTER THREAD owns this table and stage advancement. A SUBWORK may claim
one row only; it reports exact SHAs, changed paths, validation, risks, and
blockers. Unknown semantics must become decision questions with acceptance
criteria, never assumptions.

| ID | Stage | Checkable outcome / TODO | Dependencies | Status | Evidence or blocker |
| --- | --- | --- | --- | --- | --- |
| B0-01 | 0 | Publish the Scenario B charter and root contributor rules. | Owner decision | Done | [PR #11](https://github.com/thomas-pendragon/dablang/pull/11), merged as `0e986c7b` |
| B0-02 | 0 | Keep this Wiki page as the persistent work log and TODO source. | Wiki initialized | Done | This page; Home preserved; sidebar link added |
| V0.0.1 | 1 / version 0.0.1 | Add one authoritative version source and compiler `--version`. | Conceptual 0.0.0 baseline; [evolution plan](Dab-0.1-Evolution-Plan) | Done | [PR #12](https://github.com/thomas-pendragon/dablang/pull/12) squash-merged as `576da155` on 2026-07-30. Exact output `Dab compiler 0.0.1`; all three CI jobs passed; focused RSpec and disposable inherited Rake gate passed; exact-head Copilot approval; no review threads or general comments. Other tool version output remains excluded as 0.0.2 scope. |
| V0.0.2 | 1 / version 0.0.2 | Report the same authoritative version from the assembler, VM, and remaining shipped tools. | V0.0.1; [evolution plan](Dab-0.1-Evolution-Plan) | Done | [PR #13](https://github.com/thomas-pendragon/dablang/pull/13) squash-merged as `30ba808f` on 2026-07-30. Root `VERSION` is `0.0.2`; all three exact-head CI jobs passed before merge; final Copilot review covered 16/16 files with no new comments; all threads were resolved. Stable tests contain no release-number literal and all tool expectations derive from root `VERSION`. |
| V0.0.3 | 1 / version 0.0.3 | Build and test Dab on GitHub-hosted Windows and macOS runners in CI. | V0.0.2 merged as `30ba808f`; [evolution plan](Dab-0.1-Evolution-Plan) | Done | [PR #14](https://github.com/thomas-pendragon/dablang/pull/14) squash-merged as `bf2f82c0` on 2026-07-31. Linux Ruby 3.3.12/3.4.9/4.0.5 plus macOS and Windows exact-head jobs all passed before merge; final Copilot review covered 8/8 files with no comments or suppressed findings; no review threads remained. Live `origin/master` and root `VERSION = 0.0.3` were re-verified after merge. Windows FFI remains explicitly unsupported. |
| R3 / V0.0.4 | 1 / roadmap 3 / version 0.0.4 | Add an automatically checked supported-toolchain preflight that fails fast with actionable diagnostics before build or tests on Linux, macOS, and Windows. | V0.0.3 merged as `bf2f82c0`; [evolution plan](Dab-0.1-Evolution-Plan) | Done | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15) squash-merged as `a4900429` on 2026-07-31. Root `VERSION` is `0.0.4`. Before merge, all five exact-head CI runs passed; fresh Copilot review covered 9/9 files with zero visible or suppressed findings; existing threads were resolved/outdated and no external human comment required action. Focused specs passed with 25 examples, changed-file RuboCop passed, and `git diff --check` passed. |
| R4 / V0.0.5 | 1 / roadmap 4 / version 0.0.5 | Provide one documented repository-root command that runs the supported-toolchain preflight followed by the complete inherited gate, with the same entrypoint used or contract-checked by CI on Linux, macOS, and Windows. | V0.0.4 merged as `a4900429`; [evolution plan](Dab-0.1-Evolution-Plan) | Done | [PR #16](https://github.com/thomas-pendragon/dablang/pull/16) squash-merged as `ab78b905` on 2026-07-31. Live root `VERSION` is `0.0.5`; `ruby script/complete_gate.rb` runs the supported-toolchain preflight before the unchanged inherited `bundle exec rake` gate, and all five CI runs use that entrypoint. Before merge, all five exact-head checks passed; fresh Copilot review covered 10/10 files with zero visible or suppressed findings; the only earlier thread was resolved/outdated and no general comment required action. Standalone RSpec remains intentionally outside the gate for roadmap item 5. |
| R5 / V0.0.6 | 1 / roadmap 5 / version 0.0.6 | Run the real Ruby RSpec suite exactly once in the complete gate and make the canonical `rake spec` task mean the real Ruby specs while preserving the inherited Dab/native/fixture suite under an accurate task name. | V0.0.5 merged as `ab78b905`; [evolution plan](Dab-0.1-Evolution-Plan) | Done | [PR #17](https://github.com/thomas-pendragon/dablang/pull/17) squash-merged as `0438b052` on 2026-07-31. Live root `VERSION` is `0.0.6`; the complete gate runs preflight, the preserved inherited gate, and the real Ruby RSpec suite exactly once. Before merge, direct `bundle exec rake spec` passed with 112 examples, 0 failures, and 17 pending, including the one explicit roadmap-item-6 `readbin_spec` pending case; all five exact-head CI checks passed; fresh Copilot review covered 7/7 files with zero visible or suppressed findings; no review thread or conflict remained. |
| V0.0.7 | 1 / inserted version 0.0.7 | Make successful fixture/VM tests concise by default while retaining complete per-test diagnostics on failure and an explicit verbose mode for debugging. | V0.0.6 merged as `0438b052`; [evolution plan](Dab-0.1-Evolution-Plan) | In progress | [PR #18](https://github.com/thomas-pendragon/dablang/pull/18) is MERGEABLE/CLEAN at exact head `324c2a2d`; all five exact-head CI checks passed. The owner-authorized final Copilot request is actively running as workflow `30636403984`. The worker is passively monitoring that existing workflow without submitting another request or changing files. Completion still requires a clean review covering `324c2a2d`; an actionable finding or completed workflow without review returns the task to blocked. No merge is authorized. |
| B0-03 | 0 | Write a first truth table for implemented syntax, types, `nil`, dispatch, classes, errors, and Rings. Each unknown needs an executable acceptance criterion. | Current source and fixtures | Not started | Must not copy aspirational README semantics |
| B1-01 | 1 | Record a supported toolchain/bootstrap command and isolate generated-doc effects from normal change worktrees. | B0-03 | Not started | Current Rake behavior is documented above |
| B1-02 | 1 | Define the test matrix: default Rake tasks, standalone RSpec, examples, pending tests, timeout behavior, and ownership. | B1-01 | Not started | Current standalone RSpec failure must be classified |
| B1-03 | 1 | Classify or resolve `readbin_spec.rb:155` without redefining semantics accidentally. | B0-03, B1-02 | Blocked by decision | Determine expected class-name parsing behavior with characterization tests |
| B2-01 | 2 | Specify DAB artifact versioning, byte order, size/count limits, and malformed-input rejection. | B1 gate | Not started | Loader and binary-format contract required first |
| B2-02 | 2 | Define ownership and unsafe FFI capabilities, including error behavior and tests. | B2-01 | Not started | Do not broaden raw FFI while boundary is unknown |
| B2-03 | 2 | Add focused malformed-artifact and native-boundary evidence (including sanitizers/fuzzing when the gate is designed). | B2-01, B2-02 | Not started | No claim of hostile-bytecode safety before this completes |
| B3-01 | 3 | Accept the small implemented-language subset and compatibility policy. | B0-03, B2 gate | Not started | Includes `nil`, types, calls, classes, and diagnostics |
| B4-01 | 4 | Propose one user-backed workflow and only the minimal features it needs. | B3 gate | Not started | Target user and reproducible acceptance test required |
| B5-01 | 5 | Perform a documented continue/narrow/archive reassessment. | Stages 0–4 evidence | Not started | Independent contributor/user evidence required |

## Decision register

| ID | Decision needed | Acceptance criteria | Status |
| --- | --- | --- | --- |
| D-001 | What does the current supported type and `nil` behavior actually guarantee? | Characterization fixtures cover accepted/rejected assignments and calls; a compatibility decision states prior and target behavior. | Open |
| D-002 | What is the DAB v3 artifact trust boundary? | Version, byte order, limits, validation failures, and malformed corpus are specified and tested. | Open |
| D-003 | What memory ownership and FFI capability model is supported? | Ownership/lifetime rules, unsafe opt-in behavior, error model, and tests are accepted. | Open |
| D-004 | What Rings metadata and invalidation behavior is promised? | Manifest/provenance/determinism/invalidation claims have artifacts and tests; otherwise they remain experimental. | Open |
| D-005 | Which one user workflow justifies Stage 4 investment? | Named user, minimal task, reproducible success measure, and explicit out-of-scope list. | Open |

## Risks and guardrails

| Risk | Guardrail |
| --- | --- |
| Historical documentation overstates semantics. | Code and tests first; record unknowns as decisions. |
| A “modernization” becomes broad feature expansion. | Stage gates and one-row SUBWORK ownership. |
| Loader, FFI, or ownership work creates unsafe claims. | Trusted-only default until bounded contracts and evidence exist. |
| Green Rake output hides test coverage gaps. | Maintain the explicit test matrix; keep standalone RSpec and generated-file effects visible. |
| Rings promise cache/provenance behavior not implemented. | Treat Rings as experimental until artifact metadata and invalidation tests exist. |
| Single-maintainer or contributor bottleneck. | Record reproducible onboarding and seek independent walkthrough evidence before broadening scope. |
| Rewrite trap or premature optimization. | No full rewrite/new backend/performance drive before the earlier contracts and user workflow pass. |

## Evidence links

- [Scenario B charter PR #11](https://github.com/thomas-pendragon/dablang/pull/11)
- [Root contributor guide in PR #11](https://github.com/thomas-pendragon/dablang/pull/11/files#diff-c7dca0b2f3b40aadd6fe9fe1a833ad2bb489530587b4772c00bcb53b6b30daff)
- [Audit baseline](https://github.com/thomas-pendragon/dablang/blob/e3796a69c3ac1c0a2cf0c2ffc268a45cfc5acf9d/DABLANG_AUDIT.md)
- [Current CI workflow](https://github.com/thomas-pendragon/dablang/blob/master/.github/workflows/ruby.yml)
- [Current Rake task definition](https://github.com/thomas-pendragon/dablang/blob/master/Rakefile)
- [Current RSpec failure location](https://github.com/thomas-pendragon/dablang/blob/master/spec/compiler/readbin_spec.rb#L155)

## Dated work log

| Date | Entry | Evidence |
| --- | --- | --- |
| 2026-07-29 | Owner selected Scenario B despite the audit's narrower recommendation. | Owner decision; this page |
| 2026-07-29 | Verified the current `master`, open PR/issue state, active workflows, protection gap, Rake baseline, and standalone RSpec result. | Baseline table above |
| 2026-07-29 | Completed maintenance already on `master`: PR #9 and PR #10. | Links above |
| 2026-07-29 | Merged the Scenario B charter/contributor governance from PR #11 after green CI and current-head Copilot review. | [PR #11](https://github.com/thomas-pendragon/dablang/pull/11), merge `0e986c7b` |
| 2026-07-29 | Initialized the persistent Scenario B work log and TABELKA after the user-created Wiki Home page. | This page and sidebar |
| 2026-07-29 | Recorded the owner-confirmed Dab 0.1 target language decisions separately from current implementation truth. | [Dab 0.1 Language Design Decisions](Dab-0.1-Language-Design-Decisions) |
| 2026-07-30 | Queued version 0.0.1 as a SIMPLE SUBWORK: one authoritative version source and compiler `--version`, excluding the remaining tools reserved for 0.0.2. | TABELKA row `V0.0.1`; [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-30 | Verified SUBWORK V0.0.1 ready and unmerged at exact head `1b0aec0`: all CI passed, Copilot approved that head, and the PR was clean with no comments or review threads. | [PR #12](https://github.com/thomas-pendragon/dablang/pull/12) |
| 2026-07-30 | Squash-merged version 0.0.1 as `576da155` and re-verified the merged VERSION file and exact compiler version output. | [PR #12](https://github.com/thomas-pendragon/dablang/pull/12), [merge commit](https://github.com/thomas-pendragon/dablang/commit/576da1559f8e371f50b44d058db17b4ed4b9a134) |
| 2026-07-30 | Queued version 0.0.2 as a MEDIUM SUBWORK: propagate the authoritative version to every shipped user-facing Ruby and native tool while leaving bytecode versioning and internal test frontends unchanged. | TABELKA row `V0.0.2`; [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-30 | Started the visible MEDIUM SUBWORK for version 0.0.2 in its isolated repository worktree. The worker is validating the charter, current default-branch head, and actual shipped entrypoints before implementation. | Task `019fb545-2eab-71b3-ba88-712ea082eba4`; repository worktree `/mnt/data/codex-home/.codex/worktrees/9602/dablang` |
| 2026-07-30 | Verified version 0.0.2 ready and unmerged at exact head `d9bcbe9e`: all three CI jobs passed, the final Copilot review covers the exact head with no new comments, all earlier threads are resolved, and the PR is MERGEABLE/CLEAN. | [PR #13](https://github.com/thomas-pendragon/dablang/pull/13) |
| 2026-07-30 | Inserted version 0.0.3 into the evolution plan for Windows and macOS CI build/test coverage. Added immutable `Original #` identifiers for the initial roadmap instead of treating delivery-version renumbering as item identity. Queued and started a COMPLEX SUBWORK dependent on version 0.0.2. | TABELKA row `V0.0.3`; task `019fb557-5273-70d2-ae66-2b7a0f8c96d3`; repository worktree `/mnt/data/codex-home/.codex/worktrees/5a12/dablang`; [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan); [PR #13](https://github.com/thomas-pendragon/dablang/pull/13) |
| 2026-07-30 | Reopened version 0.0.2 after owner review rejected a test that hard-coded the current release number. Stable tests must validate VERSION format and derive tool output from the authoritative file without requiring edits on each version bump. | [PR #13](https://github.com/thomas-pendragon/dablang/pull/13); task `019fb545-2eab-71b3-ba88-712ea082eba4` |
| 2026-07-30 | Verified the version 0.0.2 review repair at exact head `eecf3cd0`: the stable VERSION contract embeds no release number, all tool expectations derive from root `VERSION`, the assembler library-mode regression is covered, all three CI jobs passed, final Copilot review is current, all threads are resolved, and the PR is MERGEABLE/CLEAN. | [PR #13](https://github.com/thomas-pendragon/dablang/pull/13) |
| 2026-07-30 | Squash-merged version 0.0.2 as `30ba808f` after explicit owner authorization. Re-verified that live `origin/master` equals the merge commit and root `VERSION` is `0.0.2`; notified the version 0.0.3 worker to update from the merged dependency. | [PR #13](https://github.com/thomas-pendragon/dablang/pull/13); [merge commit](https://github.com/thomas-pendragon/dablang/commit/30ba808fa3571c1d6ea458399316f5299bb2e270) |
| 2026-07-30 | Simplified immutable `Original #` roadmap identifiers to plain integers `1`–`221`. Rows inserted outside the initial roadmap continue to use `—`; scheduled versions remain separate. | [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-30 | Received the version 0.0.3 completion candidate at `059f3f49`: Linux, macOS, and Windows CI all passed and the PR was clean. MASTER review retained it as in progress because the exact-head Copilot body contained a valid suppressed finding in the newly activated Windows FFI stub; the existing worker was asked to repair and reconverge it. | [PR #14](https://github.com/thomas-pendragon/dablang/pull/14) |
| 2026-07-31 | Verified the version 0.0.3 repair at exact head `d0952089`: the Windows unsupported-FFI path now throws before computing import state, duplicate platform-definition risk was removed, all five CI jobs passed, final Copilot review has no comments or suppressed findings, no review threads remain, and the PR is MERGEABLE/CLEAN. | [PR #14](https://github.com/thomas-pendragon/dablang/pull/14) |
| 2026-07-31 | Squash-merged version 0.0.3 as `bf2f82c0` after explicit owner authorization. Re-verified that live `origin/master` equals the merge commit and root `VERSION` is `0.0.3`. | [PR #14](https://github.com/thomas-pendragon/dablang/pull/14); [merge commit](https://github.com/thomas-pendragon/dablang/commit/bf2f82c084bb02b236d77bd0249f0f2e047160aa) |
| 2026-07-31 | Queued original roadmap item 3 as version 0.0.4: add a fast, automatically checked, cross-platform supported-toolchain preflight with actionable failures before the inherited build/test gate. | TABELKA row `R3 / V0.0.4`; [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-31 | Started the visible COMPLEX SUBWORK for original roadmap item 3 / version 0.0.4 in its isolated repository worktree. The worker is re-verifying the exact default-branch base and repository charter before designing the preflight contract. | Task `019fb6cd-eedc-7883-a7ea-10ed508c8b1d`; repository worktree `/mnt/data/codex-home/.codex/worktrees/66b7/dablang` |
| 2026-07-31 | Recorded the bounded review blocker for original roadmap item 3 at exact head `a2ea1cd8`. Implementation and all five CI runs are green, but the fourth Copilot round found one valid wording mismatch between three workflow jobs and five effective runs; the configured review-round limit prevents another repair without owner direction. | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15); [blocker comment](https://github.com/thomas-pendragon/dablang/pull/15#issuecomment-5140190134) |
| 2026-07-31 | The owner authorized exactly one additional fifth review/remediation round for original roadmap item 3. The worker may only correct the misleading spec description, rerun focused verification, and reconverge all five exact-head CI runs plus one fresh Copilot review; there is no sixth round and no merge authorization. | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15); task `019fb6cd-eedc-7883-a7ea-10ed508c8b1d` |
| 2026-07-31 | The fifth and final authorized round corrected the misleading spec description at exact head `0566f410`; focused tests and all five CI runs passed. The fresh Copilot review covers 9/9 changed files but found a new suppressed manifest-validation defect: structurally invalid valid JSON may escape as `KeyError` or `TypeError` rather than a structured `FAILED` result. The worker stopped without a sixth repair or merge. | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15); [exact-head review](https://github.com/thomas-pendragon/dablang/pull/15#pullrequestreview-4827147364); [blocker comment](https://github.com/thomas-pendragon/dablang/pull/15#issuecomment-5141358425) |
| 2026-07-31 | The owner authorized exactly one additional sixth review/remediation round for original roadmap item 3. Scope is limited to validating syntactically valid manifest JSON with an invalid structure, returning a structured `FAILED` result, adding focused regression coverage, and reconverging five exact-head CI runs plus one fresh Copilot review. There is no seventh round and no merge authorization. | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15); task `019fb6cd-eedc-7883-a7ea-10ed508c8b1d` |
| 2026-07-31 | The sixth and final authorized round added manifest-structure validation at exact head `d8e65152`; focused tests, RuboCop, and all five CI runs passed. The fresh Copilot review covers 9/9 files but found two new suppressed workflow-YAML failure paths: a non-map YAML root can leak `NoMethodError`, and an alias can raise unhandled `Psych::BadAlias`. The worker stopped without a seventh repair or merge. | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15); [exact-head review](https://github.com/thomas-pendragon/dablang/pull/15#pullrequestreview-4827393848); [blocker comment](https://github.com/thomas-pendragon/dablang/pull/15#issuecomment-5141593469) |
| 2026-07-31 | The owner authorized exactly one additional seventh review/remediation round for original roadmap item 3. Rather than patching only the two reported cases, the worker must comprehensively fail closed across the workflow YAML loading and validation boundary, add focused regression coverage, and reconverge five exact-head CI runs plus one fresh Copilot review. There is no eighth round and no merge authorization. | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15); task `019fb6cd-eedc-7883-a7ea-10ed508c8b1d` |
| 2026-07-31 | The seventh authorized round completed original roadmap item 3 at exact head `3c9e02f2`. The workflow YAML boundary now fails closed across read, parse, alias, root-shape, job, matrix, step, and input-container failures. Focused specs passed with 25 examples; RuboCop, `git diff --check`, and all five CI runs passed. Fresh exact-head Copilot review covers 9/9 files with no visible or suppressed findings; no unresolved comments or conflicts remain. PR is ready and awaits an explicit merge decision. | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15); [exact-head review](https://github.com/thomas-pendragon/dablang/pull/15#pullrequestreview-4828006568); [completion comment](https://github.com/thomas-pendragon/dablang/pull/15#issuecomment-5142317424) |
| 2026-07-31 | With explicit owner authorization, squash-merged original roadmap item 3 / version 0.0.4 as `a4900429`. Live `master` points to that commit and root `VERSION` is `0.0.4`. The evolution plan now records the completion date and PR. | [PR #15](https://github.com/thomas-pendragon/dablang/pull/15); [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-31 | Started the visible MEDIUM SUBWORK for original roadmap item 4 / version 0.0.5 from exact master `a4900429` in a new isolated worktree. The worker owns one cross-platform command for the preflight plus complete inherited gate, focused contracts, commit, ready PR, and exact-head CI/review convergence. The MASTER THREAD retains Wiki and merge authority. | Task `019fb7f3-28d8-7982-bfbb-6380d8479a71`; repository worktree `/mnt/data/codex-home/.codex/worktrees/8174/dablang`; [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-31 | Original roadmap item 4 / version 0.0.5 reached ready state at exact head `51b5d30d`. The new root command runs preflight before the unchanged inherited gate and is used by all five CI runs. Exact-head CI is green; fresh Copilot review covers 10/10 files with no visible or suppressed findings; the only earlier thread is resolved/outdated and no conflicts or general comments remain. The PR is unmerged and awaits owner direction. | [PR #16](https://github.com/thomas-pendragon/dablang/pull/16); task `019fb7f3-28d8-7982-bfbb-6380d8479a71` |
| 2026-07-31 | With explicit owner authorization, squash-merged original roadmap item 4 / version 0.0.5 as `ab78b905`. Live `master` points to that commit and root `VERSION` is `0.0.5`. The evolution plan now records the completion date and PR. | [PR #16](https://github.com/thomas-pendragon/dablang/pull/16); [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-31 | Started the visible MEDIUM SUBWORK for original roadmap item 5 / version 0.0.6 from exact master `ab78b905` in a new isolated worktree. The worker owns the real Ruby RSpec gate integration, truthful Rake task naming, preservation of the inherited suite, one explicit pending marker for the roadmap-item-6 `readbin_spec` defect, commit, ready PR, and exact-head CI/review convergence. The MASTER THREAD retains Wiki and merge authority. | Task `019fb806-1a65-7310-8863-b27197147ca7`; repository worktree `/mnt/data/codex-home/.codex/worktrees/0d5d/dablang`; [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-31 | Original roadmap item 5 / version 0.0.6 reached exact head `6c50ae67` with all five CI checks green, a clean merge state, and no general comments. A Copilot review arrived after the worker's blocker report and covers the exact head, but it contains two suppressed findings: an unnecessary empty alias body and a whitespace-sensitive contract assertion. Because the configured request limit is exhausted, the PR remains review-blocked pending owner direction. | [PR #17](https://github.com/thomas-pendragon/dablang/pull/17); task `019fb806-1a65-7310-8863-b27197147ca7` |
| 2026-07-31 | The owner authorized one additional focused remediation/review round for original roadmap item 5. Scope is limited to the two exact-head suppressed findings: simplify the inherited-suite task alias and make its Rakefile contract assertion semantic rather than whitespace-sensitive. The worker must reconverge five exact-head checks and one fresh Copilot review; no merge is authorized. | [PR #17](https://github.com/thomas-pendragon/dablang/pull/17); task `019fb806-1a65-7310-8863-b27197147ca7` |
| 2026-07-31 | The owner-authorized remediation completed original roadmap item 5 at exact head `fa8bea73`. The inherited-suite task alias is declarative and the Rakefile contract is whitespace-tolerant. Direct Ruby RSpec passed with 112 examples, 0 failures, and 17 pending; all five CI checks passed. Fresh Copilot review covers 7/7 files with no visible or suppressed findings, and no review thread or conflict remains. The PR is ready and awaits an explicit merge decision. | [PR #17](https://github.com/thomas-pendragon/dablang/pull/17); task `019fb806-1a65-7310-8863-b27197147ca7` |
| 2026-07-31 | With explicit owner authorization, squash-merged original roadmap item 5 / version 0.0.6 as `0438b052`. Live `master` points to that commit and root `VERSION` is `0.0.6`. The evolution plan now records the completion date and PR; the single explicit `readbin_spec` pending case remains owned by roadmap item 6. | [PR #17](https://github.com/thomas-pendragon/dablang/pull/17); [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-31 | Inserted an out-of-roadmap version 0.0.7 for concise successful-test output with retained failure diagnostics and explicit verbose mode. Original # values remain unchanged; planned Version values for Original #6 through #220 moved forward by one. A visible SIMPLE SUBWORK was requested from exact master `0438b052`; worktree setup is queued and the MASTER THREAD retains Wiki and merge authority. | Client task `client-new-thread:7ef2db49-f9b3-4492-a627-c6424e07b98c`; [Dab 0.1 Evolution Plan](Dab-0.1-Evolution-Plan) |
| 2026-07-31 | Retried the version 0.0.7 SIMPLE SUBWORK after the first client task failed to materialize. The retry is active from verified exact master `0438b052` in a new isolated worktree and supersedes the original queued client task. Scope and merge authority are unchanged. | Task `019fb853-8ec7-7f32-a655-ef5cf3dd0ef7`; repository worktree `/mnt/data/codex-home/.codex/worktrees/c677/dablang` |
| 2026-07-31 | Version 0.0.7 reached exact head `e6bba02a` with 5/5 CI green and a clean merge state. Default output for the 240-test fixture suite is approximately 97.5% smaller than verbose mode while full failure diagnostics and explicit `DAB_TEST_VERBOSE=1` output remain available. GitHub still exposes no Copilot review after two requests; the worker is using the two remaining attempts before declaring a review-service blocker. | [PR #18](https://github.com/thomas-pendragon/dablang/pull/18); task `019fb853-8ec7-7f32-a655-ef5cf3dd0ef7` |
| 2026-07-31 | Copilot attempt 3 reviewed old exact head `e6bba02a` and found duplicate failure-stderr replay plus nil signal exit status. Both were narrowly repaired at `9f8b2b80`, with focused specs and lint green. Attempt 4 produced no review for the repaired head, exhausting the request limit. Live CI has three Linux jobs green and macOS/Windows still running; the PR is review-blocked and not merge-authorized. | [PR #18](https://github.com/thomas-pendragon/dablang/pull/18); task `019fb853-8ec7-7f32-a655-ef5cf3dd0ef7` |
| 2026-07-31 | The owner authorized exactly one additional Copilot review/remediation round for version 0.0.7. The worker must first wait for the existing exact-head macOS check; after all five checks settle, it may make one final review request and must stop again if no clean exact-head review appears. Scope and merge authority remain unchanged. | [PR #18](https://github.com/thomas-pendragon/dablang/pull/18); task `019fb853-8ec7-7f32-a655-ef5cf3dd0ef7` |
| 2026-07-31 | Version 0.0.7 advanced to exact head `324c2a2d` after serializing process-global stream replacement with a reentrant monitor and covering the repair. All five exact-head CI checks passed. The final authorized Copilot workflow `30636403984` remains in progress; passive polling continues without a new request or file change. | [PR #18](https://github.com/thomas-pendragon/dablang/pull/18); [review workflow](https://github.com/thomas-pendragon/dablang/actions/runs/30636403984); task `019fb853-8ec7-7f32-a655-ef5cf3dd0ef7` |

## How to update this page

Update the affected TABELKA row after a bounded SUBWORK finishes. Include the
exact head SHA, PR or issue URL, validation, decision reference, and a precise
blocker when applicable. The MASTER THREAD, not a worker, marks a stage gate
complete after re-verifying current evidence.
