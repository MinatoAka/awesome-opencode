# Awesome OpenCode

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome plugins and tools for [OpenCode](https://opencode.ai) — built to keep sessions focused, fast, precise, and token-frugal.

Enam plugin yang saling melengkapi: satu menjaga shell, satu menjaga model lokal, satu membangun UI, satu mengulas sebelum rilis, satu mengirim rilisnya keluar, dan satu menjaga tulisan tetap terdengar manusiawi. Instalasi, konfigurasi, dan detail tiap plugin ada di repo-nya masing-masing — klik judulnya.

## Contents

- [Token & Output Optimization](#token--output-optimization)
- [Model Runtime](#model-runtime)
- [Coding & UI Build](#coding--ui-build)
- [Code Review](#code-review)
- [Release & Deployment](#release--deployment)
- [Writing](#writing)

## Token & Output Optimization

- [OTF — OpenCode Token Filter](https://github.com/MinatoAka/otf) — Memampatkan output shell sebelum masuk konteks LLM; ringkasan per format, mode aman yang tidak pernah membuang baris error.

## Model Runtime

- [ollama-nothink](https://github.com/MinatoAka/opencode-ollama-nothink) — Memaksa thinking model Ollama localhost mati di setiap request, dengan penjagaan ganda scope provider + host loopback.

## Coding & UI Build

- [builder](https://github.com/MinatoAka/builder) — 20 tool untuk UI/painter: tulis file tervalidasi, preview auto-start, screenshot sebagai mata AI, build web/APK, dan audit layout/kontras/keamanan.

## Code Review

- [reviewer](https://github.com/MinatoAka/reviewer) — Pemeriksaan sebelum rilis berbasis diff: scope + area risiko, scanner code/security/performance/style, dan laporan gerbang. Tool-nya tersembunyi otomatis di luar mode review.

## Release & Deployment

- [deployer](https://github.com/MinatoAka/deployer) — Rilis menyusul build: cek kesiapan, bump versi konsisten, paket artefak + SHA256, GitHub release draft yang digate, smoke test, dan rencana rollback.

## Writing

- [writer](https://github.com/MinatoAka/writer) — Artikel yang tidak terdengar seperti AI slop: brief dengan tesis, bank riset lokal, kerangka dari bahan nyata, serta cek klise, kekonkretan, fakta, dan suara penulis. Nonaktif secara default.

## Contributing

Entri baru harus plugin/tool nyata untuk OpenCode dengan deskripsi singkat dan jujur (termasuk default/gate-nya bila ada). Satu baris per entri, format mengikuti yang sudah ada di atas.

## License

[![License: MIT](https://img.shields.io/github/license/MinatoAka/awesome-opencode)](LICENSE)

Semua plugin yang terdaftar berlisensi MIT di repo-nya masing-masing; list ini berlisensi MIT pula — lihat [LICENSE](LICENSE).
