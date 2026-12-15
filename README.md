# Awesome OpenCode

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome plugins and tools for [OpenCode](https://opencode.ai) — built to keep sessions focused, fast, precise, and token-frugal.

Seven complementary plugins: one keeps shell output lean, one keeps a local model lean, one builds and proves the UI, one reviews before release, one ships it, one remembers across sessions, and one keeps writing human. Installation, configuration, and full details live in each plugin's own repository — click its name.

## Contents

- [Token & Output Optimization](#token--output-optimization)
- [Model Runtime](#model-runtime)
- [Memory & Context](#memory--context)
- [Coding & UI Build](#coding--ui-build)
- [Code Review](#code-review)
- [Release & Deployment](#release--deployment)
- [Writing](#writing)

## Token & Output Optimization

- [OTF — OpenCode Token Filter](https://github.com/MinatoAka/otf) — Compresses shell output before it enters the LLM context; per-format summaries with a safe mode that never discards error lines.

## Model Runtime

- [ollama-nothink](https://github.com/MinatoAka/opencode-ollama-nothink) — Forces local Ollama thinking off on every request (with an optional non-streaming mode for weak devices), guarded by provider scope plus loopback-only hosts.

## Memory & Context

- [memory](https://github.com/MinatoAka/memory) — Selective project memory, session handoffs, compact context packs, context-budget estimates, and pruning, plus session-storage reports/maintenance, read-only database inspection, and compaction-summary pruning — the memory bank itself is plain-text files on disk. Tools stay hidden until memory intent is detected.

## Coding & UI Build

- [builder](https://github.com/MinatoAka/builder) — 33 UI/painter/TUI tools: validated writes, auto-start preview, screenshots (including one-call TUI PNGs and theme×size×scenario matrices), an optimized webfetch with retry/rate-limit and headless-browser fallback, and tmux TUI capture/render/audit plus ANSI gradients, theme contrast audits and sandboxed sessions as the AI's eyes, web/APK builds, backtest sweeps, benchmark comparison, and layout/contrast/security audits.

## Code Review

- [reviewer](https://github.com/MinatoAka/reviewer) — Pre-release review from the diff: scope + risk areas, code/security/performance/style scanners, code outline/reference lookup, and a gated report. Tools stay hidden until review intent is detected.

## Release & Deployment

- [deployer](https://github.com/MinatoAka/deployer) — Takes a build to a release: readiness checks, consistent version bumps, rebuilding/packaging with SHA256, draft-first gated one-shot GitHub releases with CI status/wait gates, smoke tests, rollback plans, and fleet dependency sync.

## Writing

- [writer](https://github.com/MinatoAka/writer) — Articles that don't read like AI slop: thesis brief, local research bank, outline from real material, and cliché/concreteness/fact/voice checks. Off by default.

## Contributing

New entries must be real plugins or tools for OpenCode, with a short honest description (including its default/gate behavior where relevant). One line per entry, following the format above.

## License

[![License: MIT](https://img.shields.io/github/license/MinatoAka/awesome-opencode)](LICENSE)

All listed plugins are MIT-licensed in their own repositories; this list is MIT-licensed too — see [LICENSE](LICENSE).
