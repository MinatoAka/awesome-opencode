# Awesome OpenCode

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Support via Saweria](https://img.shields.io/badge/Support-Saweria-orange)](https://saweria.co/AKaAturDompet)

> A curated list of awesome plugins and tools for [OpenCode](https://opencode.ai) — built to keep sessions focused, fast, precise, and token-frugal.

Seven complementary plugins: one keeps shell output lean, one keeps a local model lean, one builds and proves the UI, one reviews before release, one ships it, one remembers across sessions, and one keeps writing human. Installation, configuration, and full details live in each plugin's own repository — click its name.

Tested with OpenCode v2.6.x.

## Plugins

| Plugin | Category | What it does |
|---|---|---|
| [OTF — OpenCode Token Filter](https://github.com/MinatoAka/otf) | Token optimization | Compresses verbose tool output before it enters the LLM context — structure-aware per format (tests, git, builds, Rust, CI), errors preserved, commands never rewritten, session dedupe included. |
| [ollama-nothink](https://github.com/MinatoAka/opencode-ollama-nothink) | Model runtime | Forces Ollama thinking mode off for local models — provider-scoped, loopback-only. Last updated Dec 2026 against SDK 2.5.1; not yet re-verified on OpenCode v2.6.x. |
| [memory](https://github.com/MinatoAka/memory) | Memory & context | Intent-gated project memory (zero schema cost until detected): selective record/recall, session handoffs, context packs, budget guard, and pruning. Plain-text bank on disk. |
| [builder](https://github.com/MinatoAka/builder) | Coding & UI/TUI build | Intent-gated builder tools (heavy groups hidden until needed): validated writes, preview/screenshots, tmux TUI capture/audit/matrix, web/APK builds, audits, benchmarks, backtest sweeps, worktrees, and an optimized webfetch. |
| [reviewer](https://github.com/MinatoAka/reviewer) | Code review | Intent-gated pre-release review + anti-worm repo screening: diff scope, code/security/performance/database/style scanners, gated report, and a no-execution quarantine preflight that blocks planted payloads and self-propagating instructions before adoption. |
| [deployer](https://github.com/MinatoAka/deployer) | Release & deployment | Intent-gated release pipeline: readiness checks, version bumps, SHA256 packaging, draft-first GitHub releases, smoke tests, rollback plans, fleet sync, and SQLite status/backup. |
| [writer](https://github.com/MinatoAka/writer) | Writing | Off by default; when enabled, intent-gated article tools: thesis brief, research bank (quotes stay on disk), outline, and cliché/concreteness/fact/voice checks. |

## Contributing

New entries must be real plugins or tools for OpenCode, with a short honest description (including its default/gate behavior where relevant). One table row per entry, following the format above.

## License

[![License: MIT](https://img.shields.io/github/license/MinatoAka/awesome-opencode)](LICENSE)

All listed plugins are MIT-licensed in their own repositories, with an additional MITNC (No Claude) license file in each; this list is MIT-licensed too, with its own MITNC file — see [LICENSE](LICENSE) and [LICENSE-MITNC](LICENSE-MITNC).
