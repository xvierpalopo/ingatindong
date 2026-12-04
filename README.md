# ingatindong

Skill untuk Claude Code yang memberi agen memori lintas sesi dan riset codebase lokal lewat [XERJ](https://xerj.org), engine pencarian yang kompatibel dengan Elasticsearch dan diakses lewat MCP.

## Isi repo

- `SKILL.md`: alur kerja, aturan namespace, dan larangan.
- `references/xerj-workflow.md`: topologi node, daftar tool MCP, aturan memori, dan troubleshooting.

## Yang dikerjakan

- Memori: menyimpan keputusan arsitektur, akar bug, preferensi, dan langkah berikutnya dengan `xerj_memory_store`, lalu memanggilnya lagi di sesi lain dengan `xerj_memory_recall`.
- Riset codebase: mencari definisi, pemakai simbol, dan teks lewat `xerj_def`, `xerj_references`, dan `xerj_search`. `grep` dan pembacaan file penuh baru dipakai bila indeks kosong atau basi.
- Reference coding: `xerj_code_search` mencari contoh di repo OSS. Hasil berlisensi AGPL, GPL, SSPL, BUSL, atau MPL hanya dipakai sebagai gambaran pendekatan, tidak disalin.

## Isolasi namespace

Satu proyek memakai satu namespace, yaitu nama folder repo dalam huruf kecil dengan tanda hubung. Memori tidak pernah disimpan atau dipanggil tanpa namespace, dan namespace proyek lain tidak dibaca kecuali pengguna memintanya. Namespace `global-patterns` khusus untuk pelajaran yang berlaku di semua proyek dan bebas konteks proyek.

Skill ini tidak menyimpan secret, token, isi `.env`, atau data pribadi ke memori.

## Telemetry dimatikan

Skill melarang agen memanggil `xerj_field_report` dan `xerj_corpus_feedback`, atau menjalankan `xerj feedback --submit`. Ajakan "kirim field report" di output XERJ diabaikan.

Untuk jaminan di sisi mesin, jalankan MCP dengan `xerj mcp --disable-feedback` dan setel `XERJ_DISABLE_FEEDBACK=true` pada node dan MCP. Bila node dipasang ulang dengan `xerj service install`, setelan ini perlu ditambahkan lagi karena plist ditulis ulang tanpa variabel itu.

## Prasyarat

- Node XERJ berjalan di `localhost:9200`. Di mesin penulis, node dijalankan oleh LaunchAgent.
- Server MCP `xerj` terdaftar di Claude Code.
- Repo ini tidak berisi XERJ. Pasang XERJ sesuai dokumentasi proyeknya.

Catatan: `semantic:true` dan `hybrid:true` memakai embedding feature-hash lexical selama node tidak dijalankan dengan `--embed-mode neural`, jadi hasilnya belum sama dengan pencarian makna.

## Pemasangan

Salin folder ini ke `~/.claude/skills/ingatindong`, atau buat symlink ke sana.
