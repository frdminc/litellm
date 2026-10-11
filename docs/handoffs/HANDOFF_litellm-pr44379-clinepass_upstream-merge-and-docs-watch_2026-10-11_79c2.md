---
schema_version: 1
handoff_id: 79c2
parent_handoff_ids: [ef5c]
lineage: inferred
chain: [litellm-pr44379-clinepass]
repo: litellm
workspace: litellm-clinepass-upstream
branch: clinepass-upstream
head_sha: 838f7bdc1834cb5a708bc427a963154ec1e90f09
created_at: 2026-10-11T11:07:16-0400
writer: opencode
---

# Handoff — PR 44379: rust-test green, code-quality gated on the docs repo

## The Goal

Make the two failing CI checks on `BerriAI/litellm#44379` ("feat(clinepass): add ClinePass (Cline API) as a provider") pass: `code-quality` and `rust-test`. Work in a local clone, farm slices to agy, push to `djbclark/litellm clinepass-upstream`, do not merge, do not comment unless asked.

## Where We Are

1.1 `clinepass-upstream` head is now `838f7bdc1834cb5a708bc427a963154ec1e90f09`, pushed to `origin` (the djbclark fork); the PR head sha equals it and the PR went from `CONFLICTING` to `MERGEABLE`.
1.2 `rust-test`: **PASS** on the new push (14m3s). Fixed by merging `upstream/main` (`145c53bedf`) into the branch.
1.3 `code-quality`: **FAIL**, and its only failing step is `documentation_test_env_keys`, reporting only `['CLINEPASS_API_BASE', 'CLINEPASS_API_KEY']`. This cannot be fixed inside the litellm PR (see Key Decisions). The companion docs PR `djbclark/litellm-docs#2049` is at `e1d5fe62`, `MERGEABLE`, still unmerged.
1.4 A durable LaunchAgent re-runs the code-quality job when #2049 merges (see Detached jobs).
1.5 A Basic Memory reference note records the docs-location fact (`memory/reference/litellm documentation tests read docs from BerriAI-litellm-docs.md` in the shared `main` project).

## What We Tried

1.1 Looked for the docs inside the litellm repo: there is no `docs/` directory at all; `.github/workflows/test-code-quality.yml` checks out `BerriAI/litellm-docs` into `docs/my-website` and `test_env_keys.py` scans that. So there is no in-PR fix; the change has to land in the docs repo.
1.2 Ran the whole code-quality job locally. Every step passes except `test_merge_smoke`, whose three failures read `/proc/net/tcp`, which does not exist on macOS. Linux-only, not a regression.

## Key Decisions

1.1 Merge `upstream/main` into the branch (not rebase): the branch already carried a "Merge upstream/main" commit and the repo's history shows merge is the norm here; no force-push over review history.
1.2 Conflict resolutions: `litellm/constants.py` keeps both new entries (`scaledown` from main, `clinepass` from the branch); `litellm/main.py` `moderation()` keeps upstream's `OpenAIHTTPClient` import plus the branch's `litellm.ClinePassConfig.validate_moderation(...)` guard.
1.3 Docs: docs live only in `BerriAI/litellm-docs`. Added the two requested rows to `docs/proxy/config_settings.md` on the existing `djbclark/litellm-docs#2049` branch (placed after `CLICKHOUSE_URL`, before `CLOUDFLARE_API_BASE`, to keep the table order) and pushed.
1.4 Rejected: adding docs to the litellm PR (impossible, CI overrides the path); rebasing the PR branch.

## Evidence & Data

1.1 Upstream test verdict: `known_betas_are_exactly_the_config_keys` passes on `upstream/main` at `145c53bedf`; the missing `inline-tools-2026-09-15` beta was added upstream in `3822947b0d` (#45439). Failure 2 was upstream drift, not the PR.
1.2 Merged-branch rust test: `test providers::anthropic::beta::tests::known_betas_are_exactly_the_config_keys ... ok`.
1.3 ClinePass unit tests: **1578 passed** (105 in `tests/unit/llms/clinepass/`, matching the PR body, plus 1473 in `tests/unit/litellm_core_utils/test_exception_mapping_utils.py`), 504s.
1.4 Documentation tests with `litellm-docs` `main` plus the two rows: `test_env_keys.py`, `test_router_settings.py`, `test_api_docs.py` all pass.
1.5 CI on `838f7bdc18`: run `38145280845` job `114487211184` (code-quality, fail), run `38145280922` job `114487211444` (rust-test, pass).
1.6 PR diff vs `upstream/main` after the merge: 25 files, still ClinePass-only.
1.7 Comment posted on the PR: https://github.com/BerriAI/litellm/pull/44379#issuecomment-6110080190

## Operator Feedback

He chose: watch `litellm-docs#2049` and auto re-run the code-quality job when it merges; post the comment linking the docs PR; harden the watcher to a durable launchd agent; save the docs-location fact to Basic Memory; and `/handoff` to close.

## Where We're Going

1. THE NEXT ACTION — when `BerriAI/litellm-docs#2049` merges, re-run the litellm code-quality job: `gh run rerun 38145280845 --failed --repo BerriAI/litellm`, then `gh pr checks 44379 --repo BerriAI/litellm`. The LaunchAgent does this automatically and pings; run it by hand if the agent is gone.
2. If #2049 is closed instead of merged, the docs change (provider page + `config_settings.md` rows) must be re-landed on litellm-docs `main` before this check can pass.
3. Optional: after code-quality is green, confirm nothing else blocks the PR: `gh pr view 44379 --repo BerriAI/litellm --json mergeStateStatus,mergeable`.

## Detached jobs

- **LaunchAgent** `com.djbclark.litellm-44379-watch`. Script `/Users/djbclark/.local/state/litellm-44379/watch-2049.sh`; log `/Users/djbclark/.local/state/litellm-44379/watch.log`; done marker `/Users/djbclark/.local/state/litellm-44379/done`. Behavior: polls `litellm-docs#2049` every 5 min; on merge runs `gh run rerun <run> --failed`, waits for the code-quality check, sends a `hermes-ping`, then unloads and removes itself; relaunches are no-ops after the done marker. Inspect with `launchctl print gui/$(id -u)/com.djbclark.litellm-44379-watch`.
- No `acp-dispatch` job records remain open: the two agy slices (`rust-upstream-check`, `clinepass-docs` under `~/.local/state/bigteam/44379-ci-fix/`) finished and their reports were collected.

## Quick Start

```
gh pr checks 44379 --repo BerriAI/litellm
gh pr view 2049 --repo BerriAI/litellm-docs --json state,mergedAt
launchctl print gui/$(id -u)/com.djbclark.litellm-44379-watch
tail -20 /Users/djbclark/.local/state/litellm-44379/watch.log
# parent handoff (ef5c), a different checkout's docs/handoffs/:
#   /Users/djbclark/.cow/pastures/litellm/clinepass-pr44379/docs/handoffs/HANDOFF_litellm-pr44379-clinepass_lint-gates-after-upstream-merge_2026-10-08_ef5c.md
```
