# Awesome OpenCode

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Support via Saweria](https://img.shields.io/badge/Support-Saweria-orange)](https://saweria.co/AKaAturDompet)

> A curated list of awesome plugins and tools for [OpenCode](https://opencode.ai) — built to keep sessions focused, fast, precise, and token-frugal.

Seven complementary plugins: one keeps shell output lean, one keeps a local model lean, one builds and proves the UI, one reviews before release, one ships it, one remembers across sessions, and one keeps writing human. Installation, configuration, and full details live in each plugin's own repository — click its name.

Tested with OpenCode v2.6.x.

## Plugins

| Plugin | Category | What it does |
|---|---|---|
| [OTF — OpenCode Token Filter](https://github.com/MinatoAka/otf) | Token optimization | Compresses shell output before it enters the LLM context; per-format summaries (tests, git, builds, Rust diagnostics, GitHub Actions CI) with a safe mode that never discards error lines, session dedupe, and persistent TUI stats across restarts. |
| [ollama-nothink](https://github.com/MinatoAka/opencode-ollama-nothink) | Model runtime | Forces local Ollama thinking off on every request (with an optional non-streaming mode for weak devices), guarded by provider scope plus loopback-only hosts. Compatibility with the latest core is unverified. |
| [memory](https://github.com/MinatoAka/memory) | Memory & context | Selective project memory, session handoffs, compact context packs, context-budget estimates, and pruning, plus session-storage reports/maintenance, read-only database inspection, and compaction-summary pruning — the memory bank itself is plain-text files on disk. Tools stay hidden until memory intent is detected. |
| [builder](https://github.com/MinatoAka/builder) | Coding & UI/TUI build | Validated writes, auto-start preview, screenshots (including one-call TUI PNGs and theme×size×scenario matrices), an optimized webfetch with retry/rate-limit, main-content extraction and headless-browser fallback, and tmux TUI capture/render/audit plus ANSI gradients, theme contrast audits and sandboxed sessions as the AI's eyes, web/APK builds, worktree isolation, backtest sweeps, Go benchmarks and shell-command timing with outlier exclusion, and layout/contrast/security audits. Heavy tool groups stay hidden until intent is detected. |
| [reviewer](https://github.com/MinatoAka/reviewer) | Code review | Pre-release review from the diff: scope + risk areas, code/security/performance/database/style scanners, outline/reference lookup, gated report, repo preflight screening in a no-execution quarantine, schema-burden and log audits, LOC statistics, and conditional golangci-lint/staticcheck/ast-grep runners. Tools stay hidden until review intent is detected. |
| [deployer](https://github.com/MinatoAka/deployer) | Release & deployment | Takes a build to a release: readiness checks, consistent version bumps, rebuilding/packaging with SHA256, draft-first gated one-shot GitHub releases with CI status/wait gates, smoke tests, rollback plans, fleet dependency sync, and SQLite maintenance (read-only status plus verified VACUUM INTO backups). |
| [writer](https://github.com/MinatoAka/writer) | Writing | Articles that don't read like AI slop: thesis brief, local research bank, outline from real material, and cliché/concreteness/fact/voice checks. Off by default. |

## Contributing

New entries must be real plugins or tools for OpenCode, with a short honest description (including its default/gate behavior where relevant). One table row per entry, following the format above.

## License

[![License: MIT](https://img.shields.io/github/license/MinatoAka/awesome-opencode)](LICENSE)

All listed plugins are MIT-licensed in their own repositories; this list is MIT-licensed too — see [LICENSE](LICENSE).
