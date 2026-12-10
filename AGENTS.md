# LORKHAN engineering instructions

## Start here

- Client source: https://github.com/Dwemer-Dynamics/LORKHAN; server: https://github.com/Dwemer-Dynamics/LorkhanServer.
- Read [the packaged agent guide](lorkhan/files/docs/LORKHAN/agent-guide.md) for architecture, diagnostics and custom Lua/native work.
- Read [building.md](lorkhan/files/docs/LORKHAN/building.md) for current commands and source/package boundaries.
- Installed instructions live under docs/LORKHAN inside the Lua data tree. Keep those files canonical.

## Scope and baseline

- Read relevant architecture, protocol, and packaging documents in `docs/` before editing.
- `docs/archive/` contains historical task assignments, not current operating instructions.
- Pin OpenMW `openmw-0.51.0` commit `f4bec41444214a7903bebd178389ca22ca13f646`.
- Keep the OpenMW fork/patch rebaseable: isolate LORKHAN integration files and minimize changes to
  upstream files. Record every upstream-file modification in the patch manifest.
- Treat Lua API revision 129 and the `lorkhan.*.v1` wire schemas as versioned compatibility
  boundaries, not suggestions.

## Hard boundaries

- Never commit or distribute Morrowind/Tribunal/Bloodmoon data, BSAs, saves, voices, models,
  textures, credentials, generated user data, or third-party assets.
- Do not add generic HTTP, socket, shell, process, unrestricted filesystem, or dynamic-code APIs to
  OpenMW Lua. `openmw.lorkhan` exposes only the typed operations in `ENGINE-INTEGRATION-PLAN.md`.
- The bridge accepts loopback endpoints only, rejects redirects, caps every payload and media file,
  validates media hashes/types, and never exposes its pairing token to Lua.
- No model-supplied console commands, Lua, MWScript, record mutation, paths, or arbitrary URLs.
- Keep vanilla dialogue and saves functional. LORKHAN is opt-in per profile and installed beside
  stock OpenMW.
- Do not push, publish, release, deploy, or modify reference repositories without separate user
  authorization.

## Runtime ownership

- OpenMW main thread owns engine objects. Copy immutable DTOs before handing work to the transport
  thread. Network callbacks enqueue typed results; they never touch engine or Lua state directly.
- One bounded transport worker owns HTTP. All operations are cancellable and keyed by session,
  generation, request, and turn IDs.
- Global Lua owns orchestration and authoritative active-world reads. Player Lua owns input and UI.
  CUSTOM actor scripts own self-only AI, animation, and speech commands.
- A new game, loaded save, return to menu, profile switch, server disconnect, or explicit halt
  increments generation and invalidates older work.

## Quality and proof

- Add focused C++ and Lua tests alongside each subsystem, plus a fake LorkhanServer contract test.
- Run existing relevant OpenMW tests after every upstream-file change.
- Keep protocol fixtures byte-for-byte identical in both repositories.
- Track each completion row as `PLANNED`, `AUTOMATED`, `WINDOWS BUILD PROVEN`, `IN-GAME PROVEN`,
  or `DEFERRED` and link its evidence. Do not mark game behavior proven from mocks.
- Release archives must be reproducible and pass the GPL/source, secret, proprietary-data, path,
  and content manifest audits in `PACKAGING-AND-LICENSE.md`.

## Public repository workflow

- The canonical remote is Dwemer-Dynamics; use unstable for development.
- Submit feature/fix PRs to unstable. Maintainer promotions follow unstable -> dev -> lorkhan.
- lorkhan is the default release branch. Preserve third-party notices and the GPLv3 license.

## Testing budget and shared test resources

These rules keep one change from blocking every other change on the same machine.

- **Targeted checks while working.** Lint the changed files and run only the tests for the
  code you touched, plus the quick smoke checks. Do not run the full test suite for each
  change on a development machine; the full suite runs in CI on the pull request.
- **Time budget.** No test or build command runs longer than 10 minutes. Wrap long runs in
  `timeout` (for example `timeout 10m <command>`), run them in the background, and stop and
  report if they run over. Never wait on an overrun because someone said to let it finish.
- **No full base-versus-branch comparisons.** If a test fails, rerun only the failing tests
  on the base branch to see whether the failure is new.
- **Own test database.** Use a test database only your run uses, created for the run and
  dropped afterwards. Never test against the live database or the live PostgreSQL port.
- **Shared locks have a lease.** When a shared test lock cannot be avoided, take it only for
  the command that needs it, cap that command with `timeout` (at most 15 minutes), and never
  hold it while idle, reviewing or waiting for something else.
- **Clean up before handing off.** Stop every server, worker or watcher you started, drop
  your test databases, release locks, and say so in the report.
- **Keep the suite small.** Add a test only for a real regression or high-risk behaviour that
  cannot be checked another way. Prefer removing duplicate or implementation-detail tests to
  adding more. Mark slow tests and leave them out of the default run.
