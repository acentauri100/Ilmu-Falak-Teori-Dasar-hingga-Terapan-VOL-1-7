# SamawatLab — Astronomi & Ilmu Falak (v0.4)

Situs statis tanpa build: `index.html` + folder `assets/`.

## Struktur
```
index.html            # shell, halaman artikel mendalam, kalkulator, router (hash)
assets/atlas.js       # mesin Atlas Ilmu: bagan klik bertingkat, pencarian, jalur belajar
assets/atlas.css      # gaya bagan
assets/atlas-data.js  # DIBUAT OTOMATIS (13 volume, 88 bab, 1.298 konsep, glosarium, referensi)
assets/logo.png, favicon.png
tools/                # sumber data: taxonomy.json (dari skill), content.py (ringkasan, glosarium, referensi), build_atlas.py
```

## Rute
`#/atlas` → `#/atlas/<volume>` → `#/atlas/<volume>/<bab>` → `#/atlas/<volume>/<bab>/<konsep>`; `#/belajar/<jalur>`; `#/falak/...`; `#/cabang/...`; `#/alat`.

## Mengisi konten bab
Lihat `content/PANDUAN.md`. Satu berkas Markdown per bab di `content/vol-XX/`; jalankan `python3 tools/build_atlas.py` setelah mengisi. Kerangka dibuat oleh `tools/gen_templates.py` (tidak menimpa berkas yang sudah ada).

## Mengubah / menambah konten
1. Edit `tools/content.py` (ringkasan bab, glosarium `G`, referensi `REFDB`, sinonim `SYN`) atau `tools/taxonomy.json`.
2. Jalankan `python3 tools/build_atlas.py` untuk membuat ulang `assets/atlas-data.js`.

## Deploy ke GitHub Pages
Unggah semua isi folder ke branch `main`, lalu Settings → Pages → Deploy from a branch → `main` / root.

## Validasi
Lihat `docs/VALIDASI.md`; skrip `tools/validate_*.py`, data `data/validasi/`.

## Catatan kejujuran konten
- Ringkasan, definisi, dan jalur belajar berstatus **Draft** (belum ditinjau editor).
- Referensi di `REFDB` adalah sumber nyata yang dikenal; periksa edisi/halaman sebelum mengutip. Bagian "Penelitian" hanya tautan pencarian (Google Scholar, Semantic Scholar, arXiv, Garuda, Wikipedia), bukan sumber terverifikasi.
- Jadwal salat di Kalkulator adalah perkiraan edukatif; gunakan jadwal resmi Kemenag untuk ibadah.


## Buku gabungan (situs baca, PDF, DOCX)
- `baca/` — situs baca: `index.html` + `vol-1.html` … `vol-7.html` (gambar tertaut ke `assets/img/`). Dibuat dengan `python3 tools/merge_all.py site`.
- `dist/samawatlab-vol1-3.*` dan `dist/samawatlab-vol4-7.*` — md, html mandiri, docx, pdf. Dibuat dengan `python3 tools/merge_all.py docs`, lalu PNG gambar (`node topng.js`), `pandoc` + `tools/post_docx.py` untuk docx, dan Chromium untuk pdf.
- Pengelompokan ada di `GROUPS` pada `tools/merge_all.py`; rencana: 1–3, 4–7, 8–10, 11–13. Setelah menambah bab/volume, jalankan ulang kedua perintah.
- GitHub Pages: Settings → Pages → `main` / root; buku dibuka di `/baca/`, atlas di `/`.
