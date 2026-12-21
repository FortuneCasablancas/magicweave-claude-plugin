# Changelog

All notable changes to the Magicweave plugin are documented here. Versions follow
[semantic versioning](https://semver.org); the version lives in
`.claude-plugin/plugin.json`.

## 2.2.0 — unreleased (ships with the Magicweave SDKs 2.2 prod release)

- `liveops` skill added: ask Djinn why a live game's economy is off, test a fix on your players,
  read the changed files, then apply it to development.
- Skills re-synced from mirage `packages/mcp/skills`: `build`, `migrate` and `start` now name the
  Unity and Godot SDKs alongside TypeScript, can author gacha boxes (`write_box`), and link the
  console at `https://mirage.magicweave.xyz`.
- Release order: `build` calls `write_box` and reads the `sdks` and `sessions` docs pages, so
  2.2.0 ships only after the prod MCP release that includes them.

## 2.1.0 — 2026-10-14

- `start` skill added: turns a one-line game idea into a playable version first, then connects
  Magicweave. Skills re-synced from mirage `packages/mcp/skills`; `build` now opens with the same
  play-first order.

## 2.0.0 — 2026-10-07

- Skills re-synced from mirage `packages/mcp/skills`: `build` rewritten for V2; `edit` and
  `migrate` added.
- `deploy` skill added, with per-host references (Vercel, Cloudflare, GitHub Pages, AWS, Google Cloud) and scripts.
- Release order: the `deploy` skill needs the `set_allowed_origins` MCP tool and the updated docs pages, so
  2.0.0 ships only after the mirage MCP release that includes them.
- `maintain` removed (renamed `edit`).
- `guardrails` and the three subagents (`magicweave-economy-architect`,
  `magicweave-definitions-author`, `magicweave-verifier`) removed; they taught v1 tools that no
  longer exist, and the V2 skills carry their own guards.
- Validate workflow fixed: the second step now validates `.claude-plugin/plugin.json` instead
  of a `plugins/magicweave` path that no longer exists.
- `RELEASING.md` points at mirage `packages/mcp` and adds the skills sync step.

## 1.0.1 — 2026-07-28

- Flatten the plugin to the repo root (plugin manifest at `.claude-plugin/plugin.json`,
  components at root) so the repo is directly installable and accepted by the plugin
  directory; `marketplace.json` now uses `source: "./"`. No behavior change.
- Point homepage/author URLs at `www.magicweave.xyz` (apex now 301-redirects to www).

## 1.0.0 — 2026-07-28

First public release.

- **Bundled MCP connector** — the live Magicweave server (`https://mcp.magicweave.xyz/mcp`,
  streamable HTTP) ships in `.mcp.json`; Claude Code runs the OAuth sign-in on first use, so
  connecting is one click with no manual config.
- **Skills** — `/magicweave:build` (build a game economy, §7 harness),
  `/magicweave:maintain` (safely edit a live game, §8 harness), and `/magicweave:guardrails`
  (the hard rules, read before any backend work). Each stays lean and delegates to
  `get_doc("llms")` rather than inlining the platform brief.
- **Subagents** — `magicweave-economy-architect` (design the spec, read-only),
  `magicweave-definitions-author` (author + verify definitions), and `magicweave-verifier`
  (play the closed loop + rejection matrix), mapping to the build harness role hats.
- **CI** — `claude plugin validate` runs on every push against both the marketplace and the
  plugin.
