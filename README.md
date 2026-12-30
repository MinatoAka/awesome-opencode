# Awesome OpenCode — Token-Frugal Plugin Ecosystem

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Support via Saweria](https://img.shields.io/badge/Support-Saweria-orange)](https://saweria.co/AKaAturDompet)

> A curated list of awesome plugins and tools for [OpenCode](https://opencode.ai) — built to keep sessions focused, fast, precise, secure, and token-frugal.

Seven small, local-first plugins cover the work around an OpenCode session: keep tool output lean, keep a local model lean, remember what matters, build and prove the UI, review before release, ship safely, and keep writing human. Heavy tools stay hidden until their intent is detected, so an ordinary coding session pays no schema cost for capabilities it is not using.

**Verified baseline:** OpenCode v2.6.x and plugin SDK 2.6.4. Every plugin below links to its current GitHub Release and CI status; versions are read from each repository's `package.json` and release page, not copied from marketing numbers.

## Start here

1. **OTF** — install first if verbose shell, test, git, build, or CI output is eating your context.
2. **Memory** — add it when decisions, conventions, and handoffs need to survive across sessions.
3. **Builder + Reviewer + Deployer** — add the release workflow when validated writes, screenshots/audits, pre-release review, and gated packaging become part of the job.
4. **Writer** — enable only for article work; it is off by default.
5. **Ollama NoThink** — optional, only for local Ollama models.

## Plugins

| Plugin | Category | What it does | Current release |
|---|---|---|---|
| [OTF — OpenCode Token Filter](https://github.com/MinatoAka/otf) | Token optimization | Compresses verbose tool output before it enters the LLM context — structure-aware for tests, git, builds, Rust, and CI; errors preserved, commands never rewritten. Per-session counters auto-reset every 24 hours, historical tool results are re-compressed through the context hook, large JSON gets a shape summary instead of misleading head/tail cuts, and full originals stay local behind `[otf-ref:<id>]` pointers retrievable in explicit windows with `otf_fetch`, searchable by keyword via `otf_search`, with per-tool compression counters (`byTool`) per session. `otf_resume` also returns recorded per-session token/cost usage read-only from opencode.db (marked as estimated, since no per-call token source exists). Outputs approaching the line cap carry a compact warning instead of a silent cut, and the persistent TUI footer label stays minimal: glyph, mode, and saved percent only — detail lives in the toast and `/otf`. A discipline nudge marks shell patterns that have dedicated-tool equivalents (reading files via cat/sed instead of `read`; full local test suites instead of structured runners/CI; chained commands, raw `gh`/`tmux`/`grep -r` instead of deployer/builder/grep tools; identical commands repeated a third time in a session) with one advisory line — never blocking, never rewriting commands. [![CI](https://github.com/MinatoAka/otf/actions/workflows/ci.yml/badge.svg)](https://github.com/MinatoAka/otf/actions/workflows/ci.yml) | [v0.12.6](https://github.com/MinatoAka/otf/releases/tag/v0.12.6) |
| [memory](https://github.com/MinatoAka/memory) | Memory & context | Intent-gated project and global memory with zero schema cost until detected: selective record/recall (Indonesian affix-aware stemming) with recency-aware ranking, structured handoffs, compact context packs, a context-budget guard with per-source breakdown (messages/system/tools), Markdown mirrors for human inspection, deterministic consolidation proposals, named memory blocks, and pruning. Writes are loop-safe: incomplete handoffs are rejected at the source, identical re-records are idempotent no-ops, and `memory_health` gives a one-pass read-only bank report (corrupt lines, duplicates, contradictory keys, stale sources, handoff completeness). Plain-text JSONL banks on disk; no vector database required. Catalog output ends with a counting-method note (source registrations including gated tools vs live schema-audit registrations). Entries can track source-file hashes and are flagged stale_sources when those files change. Exact-duplicate pruning groups by per-entry SHA-256 content hashes. Compaction preservation augments the built-in summarizer prompt and re-pins the first user message verbatim after compaction. [![CI](https://github.com/MinatoAka/memory/actions/workflows/ci.yml/badge.svg)](https://github.com/MinatoAka/memory/actions/workflows/ci.yml) | [v0.15.0](https://github.com/MinatoAka/memory/releases/tag/v0.15.0) |
| [builder](https://github.com/MinatoAka/builder) | Coding & UI/TUI build | 42 intent-gated builder tools (incl. TUI/Web/APK Studio pilots orchestrating the existing capture/audit/build tools per platform — with AI-slop filtering adapted per platform: rendered computed-style audit for web, screen+source metrics for TUI, source scan for APK; TUI presets cover go/rust/python/typescript/node): validated writes, preview/screenshots, filtered build errors, layout/contrast/accessibility/security audits, runtime web-security checks, web/APK builds, benchmarks and backtest sweeps, structured test runs, worktrees, an optimized HTTP webfetch, a bounded WebSocket probe, and tmux TUI capture/audit/matrix tools. Studios offer an opt-in failOnSlop gate with per-issue fix suggestions (no auto-fixes); webfetch reports per-attempt timing; the manual CDP layer adds Puppeteer-style waitUntil/waitFor options internally; webfetch transport adds per-session ETag/Last-Modified conditional caching (304 served from cache), per-origin keep-alive agents, and gzip/deflate/brotli decoding under the existing byte cap; main-content extraction widens gradually (article→main→largest block→full) after hidden-element stripping and reports its source/sizes. Uncleared web challenges return a structured waiting_on_user handoff, and kept TUI sessions expire after an idle TTL. Runtime web audit probes loopback previews for exposed .git/.env/debug endpoints. Slop gates accept a known-failures baseline that is never reported clean. Expired TUI sessions are killed and verified gone before being forgotten. Tool results across capture/keys/studios, benchmarks, worktrees, and web/APK builds carry a compact `state_line` (glyph + status word + one-line summary) so the outcome reads at a glance without re-parsing raw fields. `builder_agents_scaffold` plants stack-detected per-project AGENTS.md task→tool mappings and gitignores them; TUI capture can include tmux scrollback history above the visible pane. [![CI](https://img.shields.io/github/actions/workflow/status/MinatoAka/builder/ci.yml?branch=main&label=CI)](https://github.com/MinatoAka/builder/actions/workflows/ci.yml) | [v0.33.4](https://github.com/MinatoAka/builder/releases/tag/v0.33.4) |
| [reviewer](https://github.com/MinatoAka/reviewer) | Code review | Intent-gated pre-release review plus anti-worm repository screening: git scope and risk areas, static code/security (incl. malware/Metasploit/stealer pattern detection)/performance/database/style scans, a gated report, manifest checks and separate quality/trust scores, inventory drift detection, LOC statistics, doctor checks for opencode.json structure (JSONC-tolerant, MCP key rules) and skill frontmatter, and a no-execution quarantine preflight that blocks planted payloads, unsafe workflows, and self-propagating instructions before adoption. Preflight also clones and scans submodule contents (depth 1, URL allowlist, path-validated), decodes obfuscated payloads before pattern matching, scopes plugin-load failures to the latest run with an exact historical total, and names anything unscanned in limitations. Security patterns also flag SSTI, XXE, untrusted upload filenames, and production debug mode. Doctor includes a planted-fixture scanner selftest. Doctor also checks package/tag version consistency across installed plugins, sanity-checks the context budget (compaction/tool_output), and audits session-memory bank health (exact duplicates, contradictory duplicate keys, corrupt JSONL lines, handoffs missing required parts). Doctor further aggregates per-session tool discipline from opencode.db (shell file reads, full local suites, chained commands) and per-project AGENTS.md coverage. Manual findings can be closed with a reason and leave the gate; reports carry a structured verdict. [![CI](https://github.com/MinatoAka/reviewer/actions/workflows/ci.yml/badge.svg)](https://github.com/MinatoAka/reviewer/actions/workflows/ci.yml) | [v0.23.2](https://github.com/MinatoAka/reviewer/releases/tag/v0.23.2) |
| [deployer](https://github.com/MinatoAka/deployer) | Release & deployment | Intent-gated release pipeline: readiness checks and doctor, consistent version bumps, rebuilt artifact packaging with SHA256, gated draft-first GitHub releases verified against the GitHub SHA256 asset digest, smoke tests, rollback plans, fleet synchronization, SQLite status/verified backups, in-place log pruning, storage/cache doctor tools, and receipts for executed destructive actions. Its ci_download_artifact tool pulls a single CI run artifact (must contain .apk) into build/ so APK Studio can audit/gate it locally with build:false. Background jobs and live-clone sync are first-class tools too. `ci_failure_digest` summarizes a failed CI run into per-job {run, job, failed_step, first_error} instead of pasting raw `gh run view --log-failed` output into context. `release_notes_preview` shows the exact notes body before publishing, and `deployer_tag` creates/pushes annotated release tags (allowPublish-gated) so shell `git tag` shortcuts are unnecessary. [![CI](https://github.com/MinatoAka/deployer/actions/workflows/ci.yml/badge.svg)](https://github.com/MinatoAka/deployer/actions/workflows/ci.yml) | [v0.20.0](https://github.com/MinatoAka/deployer/releases/tag/v0.20.0) |
| [writer](https://github.com/MinatoAka/writer) | Writing | Off by default; when enabled, intent-gated article tools: thesis brief with Toulmin grounds/warrant/rebuttal warnings, research bank (quotes stay on disk), outline builder, and deterministic cliché (WP:AISIGNS patterns plus user rules)/concreteness/fact/voice checks — voice adds a Burrows Delta-lite function-word distance for samples of 1,500+ words. Cliche checks can take a baseline text and report only newly introduced signals. [![CI](https://github.com/MinatoAka/writer/actions/workflows/ci.yml/badge.svg)](https://github.com/MinatoAka/writer/actions/workflows/ci.yml) | [v0.4.0](https://github.com/MinatoAka/writer/releases/tag/v0.4.0) |
| [ollama-nothink](https://github.com/MinatoAka/opencode-ollama-nothink) | Model runtime | Forces Ollama thinking mode off for local models — provider-scoped and loopback-only. **Verified caveat:** last updated Dec 2026 against SDK 2.5.1 and not yet re-verified on OpenCode v2.6.x; treat it as optional/experimental until that recheck lands. [![CI](https://github.com/MinatoAka/opencode-ollama-nothink/actions/workflows/ci.yml/badge.svg)](https://github.com/MinatoAka/opencode-ollama-nothink/actions/workflows/ci.yml) | No GitHub Release yet |

## How the pieces fit together

```text
shell/test/git/build output
          │
          ▼
        [OTF] ──compressed output + [otf-ref]──► model context
          │
          └─ explicit otf_fetch windows only when needed

decisions & handoffs ──► [memory] ──► selective recall / blocks
UI/TUI work ───────────► [builder] ─► preview, audits, tests, builds
risk before adoption ──► [reviewer] ─► quarantine preflight, scans, gates
release ───────────────► [deployer] ─► checks, package, draft release
prose ─────────────────► [writer] ───► brief, research bank, style checks
local Ollama ──────────► [ollama-nothink] ─► thinking mode off (experimental)
```

The ecosystem is intentionally loose-coupled: there is no central orchestrator and no telemetry. Each plugin can be installed on its own from its repository; the shared pattern is local files, deterministic native fallbacks, explicit gates, and small structured JSON results instead of raw logs.

## Verification notes

- OTF, Memory, and Builder are used together in the maintainer's live OpenCode setup.
- The six current plugin releases above were published from clean, pushed `main` commits whose latest CI runs completed successfully.
- `ollama-nothink` is deliberately called out as not yet re-verified on OpenCode v2.6.x rather than silently presented as equally current.
- Token savings are intentionally not reduced to one universal percentage: OTF's footer shows the actual compressed byte/token estimates for the session, and each plugin's own documentation records its test evidence and limits.

## Contributing

New entries must be real plugins or tools for OpenCode, with a short honest description (including its default/gate behavior where relevant). One table row per entry, following the format above. Please include the plugin's current release, CI status, and any important compatibility caveat.

## License

[![License: MIT](https://img.shields.io/github/license/MinatoAka/awesome-opencode)](LICENSE)

All listed plugins are MIT-licensed in their own repositories, with an additional MITNC (No Claude) license file in each; this list is MIT-licensed too, with its own MITNC file — see [LICENSE](LICENSE) and [LICENSE-MITNC](LICENSE-MITNC).
