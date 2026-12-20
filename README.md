# Inaproc Sync & AI Data Analyst Blueprint

> **Blueprint Universal untuk Semua KLPD (Kementerian / Lembaga / Pemerintah Daerah)**  
> **Sesi Ngulik Bareng — Narasumber:** Yogi Anggoro (Pranata Komputer Ahli Pertama — LPSE Bagian PBJ Setda Kabupaten Kudus)

Selamat datang! Repository ini adalah **cetak biru (blueprint)** siap pakai untuk mengubah Aplikasi AI Desktop favorit Anda (**Google Antigravity**, **Claude Desktop**, **ChatGPT Desktop**, atau **Cursor**) menjadi **Asisten Sync & Analis Data INAPROC** yang:
- **Bisa dipakai oleh instansi / KLPD mana pun** (cukup atur Kode KLPD 1 kali di awal).
- **Cukup pakai kalimat singkat sehari-hari** — tidak perlu mengetik prompt panjang atau menyebut nama file teknis.
- **Token 100% aman** & **perhitungan angka 100% akurat** (menggunakan SQLite + SQL/Python, bukan tebakan AI).
- **Bisa export hasil ke format apa pun:** Excel (`.xlsx`), CSV, Word (`.docx`), PowerPoint (`.pptx`), PDF, Grafik (`.png`), maupun HTML.

---

## Cara Pakai (Super Simpel, 3 Langkah)

### 1. Clone Repository Ini
```bash
git clone https://github.com/yogijowo/inaproc-sync-ai-blueprint.git
cd inaproc-sync-ai-blueprint
```

### 2. Buka Folder di Aplikasi AI Desktop Pilihan Anda
Buka folder `inaproc-sync-ai-blueprint` di **Google Antigravity**, **Claude Desktop**, **ChatGPT Desktop**, atau **Cursor**. AI otomatis membaca aturan di `AGENTS.md` dan seluruh panduan di `docs/`.

### 3. Ketik Kalimat Singkat Ini ke AI (Prompt Pembuka)
> *"Halo, bantu saya cek persiapan di laptop ini dan mulai setup proyeknya. Instansi saya [Nama Instansi] dengan kode KLPD [Kode KLPD, misal D123]."*

Selesai! Setelah itu, untuk perintah berikutnya Anda cukup ketik kalimat pendek seperti:
- *"Sync data RUP dan E-Katalog tahun 2026."* (tidak perlu tulis ulang kode KLPD!)
- *"OPD mana yang serapan anggarannya paling rendah?"*
- *"Buatkan laporan ringkas beserta grafiknya dalam bentuk Word dan Excel."*

---

## Di Mana Token INAPROC Disimpan? (Jika Mau Pakai Data Asli / Live)

Secara default, proyek berjalan dalam **Mode Simulasi (`mock`)** sehingga aman untuk latihan tanpa token. Jika instansi Anda sudah memiliki Token Resmi dari `https://data.inaproc.id/portal`:
1. Buka file **`.env`** yang ada di **folder utama proyek** (sejajar dengan `README.md` ini) menggunakan **Notepad** (Windows) atau **TextEdit** (Mac).
2. Tempel token Anda pada baris:
   ```env
   INAPROC_API_TOKEN=tempel_token_anda_di_sini
   INAPROC_MODE=live
   ```
3. Simpan file (`Ctrl+S` / `Cmd+S`) dan tutup. **Jangan pernah menempel token ke kolom chat AI!**

---

## Peta Dokumen Blueprint (Untuk Referensi / AI)

| Urutan | File | Fungsi Utama |
| :---: | :--- | :--- |
| **Aturan** | [`AGENTS.md`](./AGENTS.md) | Aturan main otomatis bagi AI (setup KLPD 1x, peta intent kalimat singkat, larangan baca `.env`, multi-export) |
| **00** | [`docs/00-DASAR-WAJIB-DAN-INSTALASI.md`](./docs/00-DASAR-WAJIB-DAN-INSTALASI.md) | 5 dasar wajib (analogi sederhana) + lokasi simpan token + panduan install Python & Git |
| **01** | [`docs/01-TUJUAN-DAN-SKENARIO-ANALISA.md`](./docs/01-TUJUAN-DAN-SKENARIO-ANALISA.md) | Tujuan universal untuk semua KLPD, skenario analisa, dan dukungan multi-format export |
| **02** | [`docs/02-ARSITEKTUR-SYNC-DAN-TECH-STACK.md`](./docs/02-ARSITEKTUR-SYNC-DAN-TECH-STACK.md) | Arsitektur & library Python terbaik (Sync, Analisa SQL/DuckDB, Export Excel/Word/PPT/PDF/Grafik) |
| **03** | [`docs/03-INAPROC-API-REFERENCE.md`](./docs/03-INAPROC-API-REFERENCE.md) | Kamus lengkap **75 endpoint resmi `/api/v1/...`** dari `data.inaproc.id/docs` |
| **04** | [`docs/04-FORMAT-DATA-LOKAL-AI.md`](./docs/04-FORMAT-DATA-LOKAL-AI.md) | Format penyimpanan 3-lapis (`inaproc.sqlite`, `csv/`, `CATALOG.md`) & Mode Mock |
| **05** | [`docs/05-KEAMANAN-TOKEN-DAN-DATA.md`](./docs/05-KEAMANAN-TOKEN-DAN-DATA.md) | Standar keamanan: panduan visual simpan token di `.env`, IP whitelist, log masking, & privasi |
| **06** | [`docs/06-CONTOH-PROMPT-ANALISA.md`](./docs/06-CONTOH-PROMPT-ANALISA.md) | Contoh kalimat singkat sehari-hari untuk sync, analisa, dan export multi-format |
| **07** | [`docs/07-TESTING-DAN-VALIDASI.md`](./docs/07-TESTING-DAN-VALIDASI.md) | Pengujian otomatis (`pytest` + `respx`) untuk cursor pagination, anti-duplikat, & error `401`/`429` |
| **08** | [`docs/08-ROADMAP-PRAKTIK.md`](./docs/08-ROADMAP-PRAKTIK.md) | Alur praktik bertahap dengan prompt super singkat & natural |
