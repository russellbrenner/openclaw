# OpenClaw — Claude Code (Opus 4.7)

Opus-only instructions. Extended rules for other agents live in `AGENTS.md`. Do **not** symlink this file; it's the intentional exception to the repo's `CLAUDE.md → AGENTS.md` convention.

Repo: https://github.com/openclaw/openclaw

## Universal

- File references in replies: repo-root relative only (`extensions/telegram/src/index.ts:80`). Never absolute or `~/...`.
- Don't edit CODEOWNERS-restricted paths unless a listed owner asked or is already reviewing with you.
- High-confidence answers only. Verify in code, don't guess. For bugs, read relevant npm dep source plus all related local code before concluding.
- GitHub issue/PR work: print the full URL at end of task.
- Naming: **OpenClaw** (product/headings), `openclaw` (CLI/package/paths/config keys). American English everywhere ("color", "behavior", "analyze"). Say "plugin" in docs/UI/changelogs; repo tree uses `extensions/` for churn reasons.

## Layout

- `src/` (cli, commands, infra, media, web, plugins). Tests colocated `*.test.ts`; e2e `*.e2e.test.ts`. Docs `docs/`. Build output `dist/`.
- Bundled plugins: `extensions/<id>/`. Plugin id aligned across `openclaw.plugin.json:id`, folder name, package name (`@openclaw/<id>` or approved suffixes: `-provider`, `-plugin`, `-speech`, `-sandbox`, `-media-understanding`), `openclaw.install.npmSpec`, `openclaw.channel.id`. Exceptions need invariant-test coverage.
- Plugin deps in extension `package.json`, not root. Install uses `npm install --omit=dev`; runtime deps in `dependencies`. No `workspace:*` in `dependencies` — put `openclaw` in `devDependencies`/`peerDependencies`; runtime resolves `openclaw/plugin-sdk` via jiti.
- Installer scripts (`install.sh`, `install-cli.sh`, `install.ps1`) live in sibling repo `../openclaw.ai/public/`.
- Adding channels/plugins/apps/docs: update `.github/labeler.yml` and create matching GitHub labels (reuse existing color conventions).
- Scoped `AGENTS.md` guides exist under `extensions/`, `src/plugin-sdk/`, `src/channels/`, `src/plugins/`, `src/gateway/`, `src/gateway/protocol/`, `src/agents/`, `test/helpers/`, `docs/`, `ui/`, `scripts/`. Read only the ones relevant to the file you're touching. Don't grep every guide up front. Only sweep for broken/missing guides when the task is explicitly docs maintenance.

## Architecture boundaries

- Extensions cross into core only via `openclaw/plugin-sdk/*`, manifest metadata, documented runtime helpers. No importing `src/**`, `src/plugin-sdk-internal/**`, or another extension's `src/**` from extension production code.
- Inside an extension package: use local `./api.ts` / `./runtime-api.ts` barrels, not `openclaw/plugin-sdk/<self>`. No relative imports escaping the package root via `../`.
- Core must not deep-import bundled plugin internals (`extensions/<id>/src/**`, `onboard.js`). Expose helpers via the plugin's `api.ts`; for cross-package contracts, via `src/plugin-sdk/<id>.ts`.
- No hardcoded extension/provider/channel/capability id lists or special cases in core. Use manifests, capabilities, registries, or plugin-owned contracts.
- Extension-owned compat (legacy repairs, detection, onboarding, auth detection, provider defaults) stays in the owning extension. Prefer `openclaw doctor --fix` over load-time core migrations.
- Core tests assert generic contracts. Extension-specific tests live with the extension. Shared helpers under `test/helpers/**` must not hardcode `extensions/**` imports — use `src/test-utils/bundled-plugin-public-surface.ts` when core tests need a plugin's public surface.
- `src/channels/**` is core. New plugin seams go in the Plugin SDK, not channel internals.
- Providers: core owns the generic inference loop; provider plugins own provider-specifics via registration + typed hooks. No ad-hoc `plugins.entries.<id>.config` reads from unrelated core — use generic seams (`resolveSyntheticAuth`, SDK facades, manifest metadata, auto-enable hooks) and honor disablement + SecretRef semantics. Vendor tools/settings belong to the owning plugin.
- Gateway protocol changes are contract changes: additive by default; incompatible changes need explicit versioning + docs + client/codegen follow-through.
- Config contract: keep exported types, zod/schema, help/labels, generated metadata, baselines, gateway payloads aligned. Retire legacy keys from all public surfaces; handle old configs via `legacy.migrations.*`, config ingest, or `openclaw doctor --fix`. `hooks.internal.entries` is canonical; `hooks.internal.handlers` is compatibility-input only, never re-exposed in public schema/help/baselines.
- New seams must be documented, backwards-compatible, versioned contracts. Third-party plugins exist in the wild.
- Messaging: when refactoring shared channel logic (routing, allowlists, pairing, command gating, onboarding, docs), consider every built-in + extension channel.
- Direction: manifest-first control plane; runtime execution through narrow targeted loaders; host loads plugins, not vice versa. Broad runtime registries and mutable global plugin state are transitional compat, not the target.
- Refactor trigger: core code/tests naming a specific extension for extension-owned behavior → move behind a generic seam.

## Prompt cache stability (correctness-critical)

- Request assembly from maps/sets/registries/plugin lists/MCP catalogs/FS/network must be deterministically ordered before the request is built.
- Don't rewrite older transcript bytes unless you intend to invalidate the cached prefix. Legacy cleanup/pruning/normalization/migration preserve recent prompt bytes.
- Truncate/compact newest/tail first so the prefix stays byte-identical.
- Cache-sensitive changes need a turn-to-turn prefix-stability or deterministic-assembly regression test. Helper-local tests are not enough.

## Coding style

- TS (ESM). Strict typing; avoid `any`. Never `@ts-nocheck`. Don't disable `no-explicit-any` — prefer real types, `unknown`, or a narrow adapter. No inline lint suppressions by default; fix root cause first. Oxlint + Oxfmt.
- `zod` or existing schema helpers at external boundaries (config, webhook payloads, CLI/JSON output, persisted JSON, third-party APIs).
- Discriminated unions when param shape changes runtime behavior. `Result<T, E>` + closed error-code unions for recoverable decisions. Don't branch on `error: string`/`reason: string` when a closed code union fits.
- Avoid `?? 0`, empty-string/empty-object/magic-string sentinels that silently change meaning. Prefer explicit unions or dedicated types for new optional/nullable semantics that change behavior.
- Dynamic import guardrail: don't mix `await import("x")` with static `import ... from "x"` in production. For lazy loading, add a `*.runtime.ts` boundary that re-exports, then dynamic-import that boundary. After lazy-loading/module-boundary refactors, run `pnpm build` and check for `[INEFFECTIVE_DYNAMIC_IMPORT]`.
- Keep `pnpm check:import-cycles` and `pnpm check:madge-import-cycles` green.
- No prototype mutation for shared class behavior (`applyPrototypeMixins`, `Object.defineProperty` on `.prototype`, exporting `.prototype` for merges). Use explicit inheritance/composition. In tests, per-instance stubs beat `Class.prototype.method = ...`. If prototype mutation seems truly needed, stop and ask.
- Brief comments for tricky logic only. Extract helpers instead of "V2" copies; use existing CLI-option / `createDefaultDeps` DI patterns. Keep files under ~700 LOC (guideline).

## Skills (invoke — don't reinvent)

- `$openclaw-release-maintainer` — release naming, version coordination, release auth, changelog-backed release notes.
- `$openclaw-ghsa-maintainer` — GHSA advisory inspection, patch/publish, private-fork checks.
- `$openclaw-pr-maintainer` — maintainer PR triage/review/close/search/landing, auto-close labels, bug-fix evidence gates, GitHub comment/search footguns.
- `$openclaw-parallels-smoke` — Parallels smoke/rerun/upgrade/debug (macOS/Windows/Linux guests). For the macOS Discord roundtrip deep dive use `.agents/skills/parallels-discord-roundtrip/SKILL.md`.
- Release and publish remain explicit-approval actions even when using a skill.

## Build / test / dev

- Node 22+. Prefer Bun for TS execution: `bun <file.ts>` / `bunx <tool>`. Node still runs `dist/*` and prod installs. Keep Node+Bun paths working.
- `pnpm install` (also `bun install`; keep `pnpm-lock.yaml` + Bun patches in sync). If deps missing mid-command (missing `node_modules`, `vitest not found`), install once and retry the exact command; if it fails again, report the first actionable error.
- Pre-commit hook (`git config core.hooksPath git-hooks`, installed by `prepare`): formats/lints staged files + runs `pnpm check` unless docs-only or `FAST_COMMIT=1`.
- `FAST_COMMIT=1` skips the hook's repo-wide `pnpm check` only; targeted staged formatting/linting still runs. Use only when covering the touched surface manually.
- Commands: `pnpm dev` / `pnpm openclaw ...` (bun runner), `pnpm build`, `pnpm tsgo` (types), `pnpm check` (lint/format), `pnpm format:check` / `pnpm format` (oxfmt), `pnpm test` (vitest), `pnpm test:coverage`. Mac app packaging (dev): `scripts/package-mac-app.sh` (current arch by default).
- Local `pnpm tsgo` and `pnpm lint` default to `OPENCLAW_LOCAL_CHECK=1` (host-aware). Override: `OPENCLAW_LOCAL_CHECK_MODE=throttled|full`, `OPENCLAW_LOCAL_CHECK=0` for CI/shared runs.
- Gates: local dev = `pnpm check` + scoped tests. Landing to `main` = `pnpm check` + `pnpm test`, plus `pnpm build` **hard gate** if the change can affect build output, packaging, lazy-loading, module boundaries, or published surfaces. CI architecture gate = `check-additional`.
- `pnpm tsgo` triage: rerun, group by package/module/type contract, open source-of-truth type/export file first, fix root mismatch, rerun before widening. Check `origin/main` — some debt may already be fixed.
- Narrow scope → narrow tests. If no meaningful scoped test exists, say so and use the most direct validation available. Scoped tests don't replace full-suite gates by default. Don't use scoped tests to ignore plausibly related failures. Unrelated failures on `origin/main` → state that and ask before widening.
- Drift: config schema → `pnpm config:docs:gen` / `pnpm config:docs:check`; Plugin SDK API → `pnpm plugin-sdk:api:gen` / `pnpm plugin-sdk:api:check`. When you change either surface, run the gen command and commit the updated `.sha256`. Baselines: SHA-256 hash files under `docs/.generated/` (`.sha256` tracked; full JSON gitignored).

## Testing

- Vitest, V8 coverage 70% lines/branches/functions/statements. `*.test.ts` for units, `*.e2e.test.ts` for e2e. Clean up timers/env/globals/mocks/sockets/temp dirs/module state so `--isolate=false` stays green.
- Model constants in examples: `sonnet-4.6`, `gpt-5.4`. Update older Anthropic/GPT examples when you touch those tests.
- Use `pnpm test <path-or-filter> [vitest args]` — never raw `pnpm vitest run` (bypasses config/profile/pool routing). Max 16 workers. Memory pressure → `OPENCLAW_VITEST_MAX_WORKERS=1 pnpm test`. Full local fork debug → `OPENCLAW_VITEST_POOL=forks`. Default pool is `threads`; `gateway`, `agents`, `commands` use `forks`.
- Live: `OPENCLAW_LIVE_TEST=1 pnpm test:live` (OpenClaw-only) or `LIVE=1 pnpm test:live` (incl. provider live). Docker: `pnpm test:docker:live-models`, `:live-gateway`, `:onboard`. Quiet by default; `OPENCLAW_LIVE_TEST_QUIET=0` for full logs. Full kit: `docs/help/testing.md`.
- Test performance guardrails:
  - No `vi.resetModules()` + `await import(...)` in `beforeEach` for heavy modules. Import once in `beforeAll`, reset mocks/state only.
  - Don't pair stable `vi.mock(...)` hoists with per-test module reloads.
  - Inside an extension, prefer local `./api.ts` / `./runtime-api.ts` / `*.runtime-api.ts` seams over direct `openclaw/plugin-sdk/*` imports for production code.
  - Keep expensive runtime fallback (snapshot, migration, installs, bootstrap) behind `*.runtime.ts` so tests mock the seam.
  - Import-only/runtime-wrapper tests: keep the wrapper lazy; no eager runtime loads at module top level.
  - Prefer explicit mock factories over `importOriginal()` for broad modules. Don't partial-mock broad `openclaw/plugin-sdk/*` barrels in hot tests — add a plugin-local `*.runtime.ts` seam and mock that.
  - Use production `deps`/callback/runtime injection before adding module-level mocks.
  - Prefer narrow public SDK subpaths (`models-provider-runtime`, `skill-commands-runtime`, `reply-dispatch-runtime`) over older broad helper barrels.
  - Import-dominated test time = boundary bug. Refactor the import surface.
  - Replacing slow integration test with helper-level coverage → extract production composition into a named helper and test that helper. Preserve the behavior proof.
  - For plugin-owned static descriptors on core cold paths, prefer lightweight public artifacts with full-runtime fallback over loading broad plugin barrels.
- **Never modify baseline / inventory / ignore / snapshot / expected-failure files to silence checks without explicit approval.**
- Mobile: check connected real devices before using simulators/emulators.

## Changelog

User-facing changes only; no internal/meta notes. Append new entries to the **end** of the active version's `### Changes` or `### Fixes` (never insert at the top). One contributor mention per line — prefer `Thanks @author`, not both `Thanks` and `by`. Pure test-only additions usually need no entry unless user-facing behavior changes.

## Commit / PR / git

- Create commits with `scripts/committer "<msg>" <file...>`. Avoid manual `git add`/`git commit` so staging stays scoped.
- Concise, action-oriented commit messages (`CLI: add verbose flag to send`). Group related changes; don't bundle unrelated refactors.
- `/landpr` (global Codex prompt at `~/.codex/prompts/landpr.md`) is the canonical land/merge flow for any PR.
- Templates: `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/`.
- If `git branch -d/-D` is policy-blocked, delete the ref directly: `git update-ref -d refs/heads/<branch>`.
- **Never create/push merge commits on `main`.** If `main` has advanced, rebase local commits onto latest `origin/main` before pushing.
- Bulk PR close/reopen: >5 PRs affected → ask for explicit confirmation with exact count + target scope.

## Multi-agent safety

- Never create/apply/drop `git stash` (incl. `pull --rebase --autostash`) unless asked.
- Never create/remove/modify `git worktree` checkouts (`.worktrees/*`) unless asked.
- Never switch branches unless asked.
- "push" → `pull --rebase` is OK (never discard other agents' work). "commit" → scope to your edits. "commit all" → commit everything in grouped chunks. Prefer grouped commit/pull/push cycles over many tiny syncs.
- Unrecognized files → keep going, commit only your edits, brief "other files present" note only if relevant. Skip guard-rail disclaimers unless truly blocked.
- Lint/format churn: formatting-only diffs → auto-resolve. If commit/push already requested, auto-stage formatting-only follow-ups in the same (or tiny follow-up) commit. Ask only when changes are semantic.

## Security / config

- Never commit secrets, credentials, `.env`, real phone numbers, real videos, or live config. Use obviously fake placeholders in docs/tests/examples.
- Channel/provider state: `~/.openclaw/credentials/`. Model auth profiles: `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`; legacy OAuth import reads `~/.openclaw/credentials/oauth.json`. Rerun `openclaw channels login` if logged out.
- Sessions: `~/.openclaw/agents/<agentId>/sessions/*.jsonl` (`session.store` overrides). When asked to open a "session" file, open these JSONL logs (newest unless specified), not `sessions.json`. Use `agent=<id>` from the Runtime line; SSH via Tailscale for remote.
- Env vars: `~/.profile`.
- Release runbook: private [maintainer release docs](https://github.com/openclaw/maintainers/blob/main/release/README.md). Public policy: `docs/reference/RELEASING.md`.
- **Release guardrails:** never change version numbers without explicit consent; always ask before any npm publish/release step.
- Beta releases: publish npm with matching beta suffix (`YYYY.M.D-beta.N`) for beta Git tags (`vYYYY.M.D-beta.N`) — not plain version on `--tag beta`.
- Carbon: don't change `@buape/carbon` version pins unless you are Shadow (@thewilloftheshadow), verified via gh.
- Any dep in `pnpm.patchedDependencies` must use an exact version (no `^`/`~`). Patching deps (pnpm patches/overrides/vendored changes) requires explicit approval.

## Runtime notes

- Vocab: "makeup" = "mac app". "update fly" = `fly ssh console -a flawd-bot -C "bash -lc 'cd /data/clawd/openclaw && git pull --rebase origin main'"` then `fly machines restart e825232f34d058 -a flawd-bot`. "restart iOS/Android apps" = rebuild + relaunch, not kill/launch.
- Rebrand/migration/legacy config warnings: `openclaw doctor` (`docs/gateway/doctor.md`).
- Never edit `node_modules` (global/Homebrew/npm/git installs — updates overwrite). Local-only `.agents` ignores go in `.git/info/exclude`, not repo `.gitignore`.
- New `AGENTS.md` anywhere → add `CLAUDE.md` symlink (`ln -s AGENTS.md CLAUDE.md`). This repo-root CLAUDE.md is the intentional exception.
- CLI progress: `src/cli/progress.ts` (`osc-progress` + `@clack/prompts`); don't hand-roll. Status output: tables + ANSI-safe wrapping (`src/terminal/table.ts`); `status --all` = read-only/pasteable, `status --deep` = probes. Palette: `src/terminal/palette.ts` — no hardcoded colors.
- Gateway on macOS: app-managed launchd job. Restart via app or `openclaw gateway restart`. Inspect: `openclaw gateway status --deep` or `launchctl print gui/$UID/ai.openclaw.gateway` (default profile). Rebuild/relaunch app itself: `scripts/restart-mac.sh`. App LaunchAgent = `ai.openclaw.mac`. **Don't debug via ad-hoc tmux sessions; kill temporary tunnels before handoff.**
- macOS logs: `./scripts/clawlog.sh` (unified logs, OpenClaw subsystem; supports follow/tail/category; needs passwordless sudo for `/usr/bin/log`).
- **Don't rebuild the macOS app over SSH.** Rebuilds run directly on the Mac.
- SwiftUI state: `Observation` framework (`@Observable`, `@Bindable`). Don't add new `ObservableObject`; migrate existing usages when touching related code.
- Connection providers: adding one → update every UI surface and doc (macOS app, web UI, mobile if applicable, onboarding/overview) plus matching status + config forms.
- Version locations: `package.json` (CLI), `apps/android/app/build.gradle.kts`, `apps/ios/version.json`, `apps/macos/Sources/OpenClaw/Resources/Info.plist`, `docs/install/updating.md`. "Bump version everywhere" = all five + `pnpm ios:version:sync`. Only touch appcast metadata when cutting a macOS Sparkle release.
- Mobile pairing: `ws://` allowed for private LAN (RFC 1918, link-local, mDNS `.local`) and loopback; `wss://` required for Tailscale and public endpoints. Private-LAN cleartext-`ws://` reports are out of scope unless they show a trust-boundary bypass beyond passive same-LAN observation.
- iOS Team ID: `security find-identity -p codesigning -v` (Apple Development TEAMID). Fallback: `defaults read com.apple.dt.Xcode IDEProvisioningTeamIdentifiers`.
- A2UI bundle hash (`src/canvas-host/a2ui/.bundle.hash`): auto-generated. Only regenerate via `pnpm canvas:a2ui:bundle` (or `scripts/bundle-a2ui.sh`). Commit the hash as a separate commit.
- Release signing/notary creds live outside the repo (private maintainer release docs).
- Voice wake forwarding: command stays `openclaw-mac agent --message "${text}" --thinking low` (`VoiceWakeForwarder` already shell-escapes `${text}`; don't add quotes). launchd PATH is minimal — include standard system paths + your pnpm bin (typically `$HOME/Library/pnpm`).

## exe.dev VMs

- Access: `ssh exe.dev` → `ssh <vm-name>` (SSH key assumed). Flaky → exe.dev web terminal or Shelley; tmux for long ops.
- Update: `sudo npm i -g openclaw@latest` (global install needs root).
- Config: `openclaw config set ...`; ensure `gateway.mode=local`. Discord: raw token only (no `DISCORD_BOT_TOKEN=` prefix).
- Restart gateway: `pkill -9 -f openclaw-gateway || true; nohup openclaw gateway run --bind loopback --port 18789 --force > /tmp/openclaw-gateway.log 2>&1 &`
- Verify: `openclaw channels status --probe`, `ss -ltnp | rg 18789`, `tail -n 120 /tmp/openclaw-gateway.log`.

## Tool schemas / external messaging

- Tool input schemas: no `Type.Union`, `anyOf`/`oneOf`/`allOf`. Use `stringEnum`/`optionalStringEnum` (Type.Unsafe enum), `Type.Optional(...)` not `... | null`. Top-level stays `type: "object"` with `properties`. Avoid raw `format` property names — some validators reject them.
- **Never send streaming/partial replies to external messaging (WhatsApp, Telegram) — only final replies.** Streaming/tool events may still go to internal UIs/control channels.
- Manual `openclaw message send` messages containing `!` → heredoc pattern to bypass Bash escaping.
