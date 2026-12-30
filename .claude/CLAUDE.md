# Claude-Mem: AI Development Instructions

Claude-mem is a Claude Code plugin providing persistent memory across sessions. It captures tool usage, compresses observations using the Claude Agent SDK, and injects relevant context into future sessions.

## Build

```bash
npm run build-and-sync        # Build, sync to marketplace, restart worker
```

## File Locations

- **Source**: `<project-root>/src/`
- **Built Plugin**: `<project-root>/plugin/`
- **Installed Plugin**: `~/.claude/plugins/marketplaces/thedotmack/`
- **Database**: `~/.claude-mem/claude-mem.db`
- **Search model and runtime**: `~/.claude-mem/models/`, `~/.claude-mem/runtime/` (the vectors are in the database)

## Requirements

- **Bun** (all platforms - auto-installed if missing)
- **uv** (the installer still adds it; nothing in the worker needs it)
- Node.js

## Documentation

**Public Docs**: https://docs.claude-mem.ai (Mintlify)
**Source**: `docs/public/` - MDX files, edit `docs.json` for navigation
**Deploy**: Auto-deploys from GitHub on push to main

## Important

Do not edit `docs/CHANGELOG.md` in regular PRs — release notes under `## [Unreleased]` and `npm run changelog:generate` are handled during releases via `plugin/skills/version-bump/SKILL.md` (validated by `scripts/github-tagged-release.mjs`).

## Hosting

No metered Cloudflare compute. New server-side work goes on Fly or Vercel. Cloudflare Workers, Durable Objects, Queues, Workflows, crons or Workers AI need an owner-approved cost comparison first. Free Cloudflare services (DNS, R2, Email Routing) are fine.

## Model policy

Never pin a dated Claude model ID (like `claude-haiku-4-5-20251001`) as a default, in the installer, or in docs. Use Claude Code's aliases (`haiku`, `sonnet`, `opus`), which always resolve to the newest model of that tier. Anthropic's newest models cost less or do more for the same price, so a pin quietly makes every install slower and more expensive as new models ship. A user may still type a full ID to pin one version on purpose. When an older default turns out to be pinned, add a settings migration that moves the shipped ID to the alias (see `PINNED_SHIPPED_HAIKU_MODELS` in `src/shared/SettingsDefaultsManager.ts`).

## Working in the Umais-Adeed fork

These rules apply when `origin` is `Umais-Adeed/claude-mem`, a fork of `thedotmack/claude-mem`.

- Branch from `origin/main` and open pull requests against `main` of the fork. Do not open pull requests, issues or comments on `thedotmack/claude-mem` unless the owner asks for that. The `community-sweep` skill works on upstream, so do not use it for the fork's own pull requests.
- Merge only when the owner says to, and squash. The fork's `main` has no branch protection, so GitHub will not stop a merge with failing or missing checks. Look at them first.
- `auto-merge.yml` runs only in the upstream repository. It does nothing here.
- If a pull request shows no checks, GitHub Actions is not running on the fork. Run the checks below and put the results in the pull request.

Checks to run before opening a pull request:

```bash
npm install --no-audit --no-fund
npm run typecheck
npm run build        # the tests need a build
npm run lint:hook-io && npm run lint:spawn-env
bun scripts/test-lanes.ts fast --shard=1/3   # also 2/3 and 3/3; these can run in parallel
```

In a Claude cloud container, install `zsh` and `fish` first, and expect a few process, git and proxy tests to fail because of the container's own settings. Re-run only the failing files with a clean environment (`env -i HOME=<empty dir> PATH="$PATH" bun test <files>`) before treating a failure as real.

A local build can change the bundles in `plugin/scripts/` even when no source changed. Commit rebuilt bundles only with the source change they belong to.
