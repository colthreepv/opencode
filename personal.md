# Personal build manifest

Agent instructions for the `personal` integration branch. This file belongs only to `personal`; do not add it to
`sidebar-pro`, the fork's default branch. Keep `README.md` identical to Sidebar Pro's README after final integration.

## Base

- Repository: `colthreepv/opencode`.
- Sidebar base: `sidebar-pro`, based on official OpenCode `v2.4.4` (`5b84793fac`), including the local
  `stable-conversations` feature.
- Never integrate `upstream/dev` wholesale. Advance the sidebar base only to an accepted stable V2 release.

## Patch queue

Upstream status checked on 2026-12-04. An open or rejected PR does not prevent using its patch here.

| Patch                                                                                          | Integration status | Upstream PR                                                      | Reference branch            | Source commits             |
| ---------------------------------------------------------------------------------------------- | ------------------ | ---------------------------------------------------------------- | --------------------------- | -------------------------- |
| Independent external-editor launches; report launch errors instead of falling back to Explorer | Included           | [#62542](https://github.com/anomalyco/opencode/pull/62542), open | `origin/detach-editor`      | `94adf06657`, `9faf3329f0` |
| File links navigate to and center the requested line; file-viewer word wrap control and icon   | Included           | [#62543](https://github.com/anomalyco/opencode/pull/62543), open | `origin/fix/go-to-codeline` | `dcc5b7c796`, `7c0954e04a` |

The listed source commits were originally cherry-picked onto v2.2.6 without merging their development bases, then retained and adapted while merging the accepted stable sidebar bases through v2.4.4. Prefer
scoped cherry-picks when a development base would add unrelated changes. Feature branch merges are allowed after
reviewing their net changes and testing the result.

Maintain `personal` by merging the accepted `sidebar-pro` and checking whether patches are already included before
applying them again. Retain this file, and update PR status and commit references whenever the patch set changes.
Do not change the fork's default branch.

## Maintenance contract

- Review upstream every two weeks. The Codex automation reports candidates and a recommendation; it does not merge,
  publish, install, or restart anything. Integration and release follow a separate user request.
- For routine reviews, prefer a stable V2 release that has been available for at least 72 hours. Relevant security
  fixes, user-facing regressions, or an explicit user request can justify an earlier update. Skip intermediate tags
  when one accepted stable base covers them; never chase every upstream release or merge `upstream/dev` wholesale.
- Keep experimental navigation, timelines, and question-composer UI opt-in. The technical `dev` channel is required
  for distribution and service policy; it does not authorize activating new UI experiments by default.
- Maintain four deliberate customization areas: Sidebar Pro and its persisted preferences; independent editor launches;
  file-line centering and word wrap; Personal identity and shared-service protection. Before each integration, check
  whether upstream already covers each behavior, and retire only patches whose replacement passes the relevant tests.
- Use the existing app unit suite, sidebar/layout/header browser regressions, file-line/word-wrap browser regression,
  desktop editor/identity/service tests, root `bun run check`, and desktop `typecheck:tsc` as the release gate. CI builds
  and publishes both platforms from the same accepted commit; installation remains manual.

The long-term target is a smaller fork, not permanent feature expansion. Reconsider vanilla when stable upstream
navigation covers the user's project organization, pins, unread handling, and activity visibility across two accepted
stable update cycles. A prototype, a renamed setting, or an untested feature list does not meet that criterion.
The current GUI plugin API cannot replace the primary shell sidebar; do not promise a plugin-only migration until
upstream exposes a suitable extension point.

## Verify and build

The personal desktop preserves a registered background process while it is alive. A stale registration whose
PID has exited no longer prevents the desktop from starting the background service.

Personal packages use **OpenCode Personal**, app ID `ai.opencode.desktop.personal`, and the red icons in
`packages/desktop/icons/personal`. The technical channel remains `dev` for the existing service/updater policy.
The desktop profile is separate from older OpenCode Dev builds; conversations stay on the shared service.

1. Use a clean checkout of `personal`, then `bun install --frozen-lockfile`.
2. Run `bun run check` at the repository root and relevant package tests from their package directories.
3. Push to `personal` to automatically build and publish the Windows x64 installer and Linux x64 AppImage/deb/rpm.
   The workflow can also be started manually:

   ```sh
   gh workflow run personal-desktop.yml --repo colthreepv/opencode --ref personal
   ```

The two build jobs use the same commit. Once both pass, the publish job creates the latest GitHub release,
`v<base>-personal.<build-number>`, with permanent packages, checksums and a combined manifest. CI artifacts are retained
for seven days. To retry publication without rebuilding, dispatch with `-f artifact_run=<successful-run-id>`.
The manifest records the exact source commit and upstream base. Installation remains manual.
Never stop, restart, replace or downgrade the user's running OpenCode app or background service while integrating patches.
