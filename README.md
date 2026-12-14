# Awesome OpenCode

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome plugins and tools for [OpenCode](https://opencode.ai) — built to keep coding/agent sessions focused, fast, precise, and token-frugal.

Enam plugin di daftar ini saling melengkapi membentuk satu alur kerja utuh dari shell sampai rilis: **OTF** memampatkan output shell, **builder** membuat dan membuktikan UI, **writer** menjaga tulisan tetap terdengar manusiawi, **reviewer** memeriksa sebelum rilis, **deployer** mengirimnya keluar, dan **ollama-nothink** menjaga model lokal tetap hemat token thinking.

## Contents

- [Ekosistem sekilas](#ekosistem-sekilas)
- [Pasang semuanya](#pasang-semuanya)
- [Token & Output Optimization](#token--output-optimization)
- [Model Runtime](#model-runtime)
- [Coding & UI Build](#coding--ui-build)
- [Code Review](#code-review)
- [Release & Deployment](#release--deployment)
- [Writing](#writing)
- [Alur kerja gabungan](#alur-kerja-gabungan)

## Ekosistem sekilas

| Plugin | Fungsi | Tools | Default |
|---|---|---|---|
| [OTF](#otf--opencode-token-filter) | Kompresi output `shell` sebelum masuk konteks LLM | — (hook) | Aktif |
| [ollama-nothink](#ollama-nothink--opencode-ollama-nothink) | Paksa thinking Ollama localhost mati di setiap request | — (hook) | Aktif, bisa di-toggle per run |
| [builder](#builder--opencode-builder) | Tulis/preview/screenshot/build/audit UI | 20 | Aktif |
| [reviewer](#reviewer--opencode-reviewer) | Pemeriksaan pre-release berbasis diff | 6 | Aktif, tool tersembunyi otomatis di luar mode review |
| [deployer](#deployer--opencode-deployer) | Rilis: cek, versi, paket, GitHub release, smoke, rollback | 6 | Aktif, publish digate `allowPublish` |
| [writer](#writer--opencode-writer) | Artikel anti AI-slop: brief, riset, kerangka, cek klise/fakta/suara | 7 | **Nonaktif** — nyalakan dengan `enabled: true` |

## Pasang semuanya

Setiap plugin bisa dipasang sendiri lewat installer satu perintahnya
(masing-masing men-clone ke direktori plugins global OpenCode yang
otomatis ditemukan, tanpa edit config dan tanpa `npm install`):

```bash
# OTF — kompresi output shell
curl -fsSL https://raw.githubusercontent.com/MinatoAka/otf/main/install.sh | sh

# ollama-nothink — paksa thinking Ollama localhost mati
curl -fsSL https://raw.githubusercontent.com/MinatoAka/opencode-ollama-nothink/main/install.sh | sh

# builder — perkakas UI/painter, build, audit
curl -fsSL https://raw.githubusercontent.com/MinatoAka/builder/main/install.sh | sh

# reviewer — pemeriksaan sebelum rilis (auto on/off)
curl -fsSL https://raw.githubusercontent.com/MinatoAka/reviewer/main/install.sh | sh

# deployer — rilis: versi, paket, GitHub release (publish tetap digate)
curl -fsSL https://raw.githubusercontent.com/MinatoAka/deployer/main/install.sh | sh

# writer — anti AI-slop (default nonaktif, lihat catatan di entri writer)
curl -fsSL https://raw.githubusercontent.com/MinatoAka/writer/main/install.sh | sh
```

Verifikasi semua terdaftar: `opencode plugin list`. Detail per plugin
(selain installer ada cara manual lewat config), opsi, dan
troubleshooting ada di dokumentasi masing-masing repo yang tertaut
di bawahnya. Pilih **satu** cara pasang per plugin — terdaftar dua
kali membuat hook-nya dobel.

---

## Token & Output Optimization

### [OTF — OpenCode Token Filter](https://github.com/MinatoAka/otf)

Kompresi output tool `shell`/`bash` tepat di hook `execute.after`:
ringkasan khusus per format (go/cargo/node test, pytest, git
status/log/diff, build, `go vet`, traceback Python, listing, JSON
lossless), pembersihan generik, pemotongan head+tail dengan
penyelamatan baris error, mode `safe` yang mempertahankan konteks
kegagalan, dedupe output identik lintas panggilan dalam sesi, dan
opt-in untuk output `grep`/`glob`. Fail-open: kompresi gagal berarti
output asli diteruskan. Penanda `otf • safe` di footer TUI dan
perintah `/otf` untuk statistik sesi.

```bash
curl -fsSL https://raw.githubusercontent.com/MinatoAka/otf/main/install.sh | sh
```

- 📖 [Dokumentasi](https://github.com/MinatoAka/otf/blob/main/README.md) ·
  [Panduan](https://github.com/MinatoAka/otf/blob/main/docs/panduan-penggunaan.md) ·
  [Konfigurasi](https://github.com/MinatoAka/otf/blob/main/docs/konfigurasi.md) ·
  [Hasil test](https://github.com/MinatoAka/otf/blob/main/docs/hasil-test.md)

## Model Runtime

### [ollama-nothink — opencode-ollama-nothink](https://github.com/MinatoAka/opencode-ollama-nothink)

Plugin kecil khusus Ollama **localhost** (V2, tanpa tool): merewrite
body request di hook `http.request` agar thinking selalu mati —
`reasoning_effort: "none"` di endpoint OpenAI-compatible dan
`think: false` di endpoint native — lengkap dengan fast-path untuk
body yang sudah terinjeksi, pembersihan header `content-length` basi,
dan penjagaan ganda (scope provider + host loopback saja). Toggle
cepat per run lewat env `OLLAMA_NOTHINK=off|on`.

```bash
curl -fsSL https://raw.githubusercontent.com/MinatoAka/opencode-ollama-nothink/main/install.sh | sh
```

- 📖 [Dokumentasi](https://github.com/MinatoAka/opencode-ollama-nothink/blob/main/README.md) ·
  [Panduan](https://github.com/MinatoAka/opencode-ollama-nothink/blob/main/docs/panduan-penggunaan.md) ·
  [Hasil test](https://github.com/MinatoAka/opencode-ollama-nothink/blob/main/docs/hasil-test.md)

## Coding & UI Build

### [builder — opencode-builder](https://github.com/MinatoAka/builder)

20 tool khusus UI/painter dalam satu namespace `builder_*`:
`write_file` tervalidasi path + syntax sebelum menulis,
`check_painter` untuk file di disk, `preview` dengan auto-start dev
server, `screenshot` sebagai mata AI, `get_errors` terfilter,
`set_route`/`set_theme` untuk iterasi halaman dan tema tanpa tebak URL,
`list_files`, `build_web`/`build_apk`, `clean`, serta audit
layout/kontras/aksesibilitas/performance, secrets, deps, keamanan web,
dan keamanan APK. Semua output JSON kecil `{ok, ...}` — log mentah
tidak pernah ikut ke konteks.

```bash
curl -fsSL https://raw.githubusercontent.com/MinatoAka/builder/main/install.sh | sh
```

- 📖 [Dokumentasi](https://github.com/MinatoAka/builder/blob/main/README.md) ·
  [Panduan](https://github.com/MinatoAka/builder/blob/main/docs/panduan-penggunaan.md) ·
  [Konfigurasi](https://github.com/MinatoAka/builder/blob/main/docs/konfigurasi.md) ·
  [Hasil test](https://github.com/MinatoAka/builder/blob/main/docs/hasil-test.md)

## Code Review

### [reviewer — opencode-reviewer](https://github.com/MinatoAka/reviewer)

Pemeriksaan **sebelum rilis** berbasis diff: `reviewer_scope`
menentukan file berubah + commit + klasifikasi area risiko
(auth/payment/database/concurrency/network/ui/config), lalu scanner
`code` (catch kosong, promise ditelan, cast paksa, debug tertinggal),
`security` (injeksi SQL/command, kripto lemah, TLS off, CORS wildcard,
deserialisasi tak aman, SSRF/traversal), `performance` (N+1 di loop,
SELECT \*, blocking call, nested loop), dan `style` (formatter/linter
proyek apa adanya + aturan AGENTS.md + konsistensi nama). Temuan
digabung `reviewer_report` menjadi gerbang lulus/gagal. Tool-nya
**tersembunyi otomatis** di luar mode review (hook `context`) dan
muncul saat niat review terdeteksi atau lewat `/review-on`.

```bash
curl -fsSL https://raw.githubusercontent.com/MinatoAka/reviewer/main/install.sh | sh
```

- 📖 [Dokumentasi](https://github.com/MinatoAka/reviewer/blob/main/README.md) ·
  [Panduan](https://github.com/MinatoAka/reviewer/blob/main/docs/panduan-penggunaan.md) ·
  [Arsitektur](https://github.com/MinatoAka/reviewer/blob/main/docs/arsitektur.md)

## Release & Deployment

### [deployer — opencode-deployer](https://github.com/MinatoAka/deployer)

Tahap terakhir dari build ke rilis: `deployer_check_release`
(preflight git/versi/tag/artefak), `deployer_version` (bump konsisten
ke semua manifest), `deployer_package` (zip artefak + SHA256),
`deployer_github_release` (via `gh`, **draft secara default** dan
digate opsi `allowPublish`), `deployer_smoke` (verifikasi URL
ter-deploy), dan `deployer_rollback` (rencana pemulihan, tidak
pernah dieksekusi diam-diam). Tool-nya memakai mode auto on/off yang
sama seperti reviewer: tersembunyi sampai niat rilis terdeteksi,
`/deploy-on` untuk memaksa.

```bash
curl -fsSL https://raw.githubusercontent.com/MinatoAka/deployer/main/install.sh | sh
```

- 📖 [Dokumentasi](https://github.com/MinatoAka/deployer/blob/main/README.md) ·
  [Panduan](https://github.com/MinatoAka/deployer/blob/main/docs/panduan-penggunaan.md) ·
  [Konfigurasi & gate publish](https://github.com/MinatoAka/deployer/blob/main/docs/panduan-penggunaan.md#konsep-gate-publish)

## Writing

### [writer — opencode-writer](https://github.com/MinatoAka/writer)

Plugin pendamping di domain prosa untuk artikel yang tidak terdengar
seperti AI slop: `writer_brief` mengunci tesis yang bisa diperdebatkan,
`writer_research` menyimpan bank sumber di `.writer/` (kutipan tetap di
disk, yang kembali ke model hanya id/judul/url), `writer_outline`
menyusun kerangka dari bahan nyata dengan warning per bagian,
`writer_cliche_check` dan `writer_concrete_check` menandai pola slop
dan klaim abstrak, `writer_fact_check` mencocokkan klaim dengan bank
sumber, dan `writer_voice` menjaga ritme suara penulis dari profil
contoh tulisannya sendiri. **Default nonaktif** — nyalakan dengan
`"options": { "enabled": true }` di config global atau config proyek
artikelmu, supaya sesi coding tidak dibebani skemanya.

```bash
curl -fsSL https://raw.githubusercontent.com/MinatoAka/writer/main/install.sh | sh
```

- 📖 [Dokumentasi](https://github.com/MinatoAka/writer/blob/main/README.md) ·
  [Panduan](https://github.com/MinatoAka/writer/blob/main/docs/panduan-penggunaan.md) ·
  [Hasil test](https://github.com/MinatoAka/writer/blob/main/docs/hasil-test.md)

---

## Alur kerja gabungan

Contoh satu siklus penuh dalam satu sesi OpenCode:

1. **Eksplorasi** — model menjalankan shell; OTF memampatkan outputnya
   sebelum masuk konteks.
2. **Bangun UI** — `builder_write_file` → `builder_preview` →
   `builder_set_route`/`builder_set_theme` → `builder_screenshot`
   (model *melihat* hasilnya, bukan menebak dari kode).
3. **Audit** — `builder_audit_*` untuk layout/kontras/deps/secrets,
   lalu `reviewer_scope` → scanner → `reviewer_report` sebagai
   gerbang sebelum rilis.
4. **Rilis** — `deployer_check_release` → `deployer_version` →
   `deployer_package` → `deployer_github_release` (draft, tinjau,
   lalu publish) → `deployer_smoke` pada URL produksi.
5. **Menulis** (sesi terpisah) — `writer_brief` → `writer_research`
   → `writer_outline` → draft → cek klise/konkret/fakta/suara →
   boilerplate tidak ada: pembuka & penutup ditulis manusia.

Model lokal Ollama di semua jalur di atas dijaga reasoning-nya tetap
mati oleh `ollama-nothink`, sehingga token habis untuk pekerjaan,
bukan untuk thinking yang dibuang.

## Contributing

List ini kurasi plugin-plugin di atas — entri baru harus berupa
plugin/tool nyata untuk OpenCode dengan: deskripsi satu-dua kalimat
tentang masalah yang diselesaikan, perintah instalasi yang benar-benar
jalan, dan tautan dokumentasi. Jaga format entri yang sudah ada
(nama ber-link ke repo, deskripsi jujur termasuk default/gate-nya,
satu blok instalasi, baris tautan docs). Tidak ada kode plugin di repo
ini — murni dokumentasi.

## License

[![License: MIT](https://img.shields.io/github/license/MinatoAka/awesome-opencode)](LICENSE)

Semua plugin yang terdaftar berlisensi MIT di repo-nya masing-masing;
list ini berlisensi MIT pula — lihat [LICENSE](LICENSE).
