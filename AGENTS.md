# AGENTS.md — Aturan Main Wajib untuk AI Agentic

Dokumen ini adalah **konstitusi proyek** `inaproc-sync-ai-blueprint`. Setiap AI Agentic (Google Antigravity, Claude Desktop, ChatGPT Desktop, Cursor, Claude Code, Codex, atau asisten AI lainnya) **WAJIB** mematuhi seluruh aturan di bawah ini sebelum dan selama bekerja di workspace ini.

---

## 1. Tahap 0 Wajib: Cek Lingkungan & Pandu Instalasi Terlebih Dahulu

Sebelum membuat script Python atau menginstall paket:
1. Jalankan pengecekan versi alat berikut di komputer pengguna:
   - `python3 --version` atau `python --version` (wajib **Python >= 3.10**)
   - `pip --version` (atau `uv --version`)
   - `git --version` (wajib untuk version control)
2. **Jika ada alat yang belum terinstall atau versinya di bawah 3.10:**
   - **BERHENTI SEBENTAR.** Jangan memaksa menjalankan `pip install` atau `python`.
   - Pandu pengguna menginstall alat tersebut langkah demi langkah sesuai sistem operasi mereka (Windows / macOS) dengan merujuk pada `docs/00-DASAR-WAJIB-DAN-INSTALASI.md`.
   - Tawarkan bantuan untuk mengecek ulang setelah pengguna selesai menginstall.

---

## 2. Wajib Baca Seluruh Blueprint & Referensi Resmi INAPROC

Sebelum membangun script sync atau melakukan analisa data, baca dan ikuti seluruh dokumen di `docs/`:
- `docs/03-INAPROC-API-REFERENCE.md` (spesifikasi resmi `https://data.inaproc.id/docs/dokumentasi` berisi 75 endpoint `/api/v1/...`, *Cursor-Based Pagination* `limit <= 100`, parameter wajib `kode_klpd` & `tahun`, `X-RateLimit-*`, dan `Retry-After`).
- `docs/02-ARSITEKTUR-SYNC-DAN-TECH-STACK.md` (library Python terbaik yang dikunci).
- `docs/04-FORMAT-DATA-LOKAL-AI.md` (format penyimpanan lokal 3-lapis: SQLite + CSV + `CATALOG.md`).

---

## 3. Aturan Keamanan Token Keras (NON-NEGOTIABLE)

1. **DILARANG MEMBACA FILE `.env`:**
   - AI **TIDAK PERNAH** boleh membaca isi file `.env` (dilarang `read_file .env`, `cat .env`, atau mencetak isi variabel lingkungan `INAPROC_API_TOKEN`).
   - Token hanya boleh dibaca secara internal oleh script Python (`python-dotenv` di dalam `src/inaproc/config.py`) saat user menjalankan perintah sync.
2. **Zero Token Exposure:**
   - Token / API Key INAPROC **TIDAK PERNAH** boleh ditulis langsung (*hardcode*) di kode Python, file `.md`, atau output chat.
   - File `.env` wajib ada di `.gitignore` dan tidak boleh pernah di-commit ke Git.
3. **Log Masking:**
   - Semua log (`logs/sync.log`), tabel `sync_logs` di SQLite, dan pesan error yang ditampilkan ke pengguna **WAJIB** menyensor nilai `Authorization`, `X-API-Key`, dan `INAPROC_API_TOKEN` menjadi `[REDACTED]`, serta mencatat `request_id` dari respons error INAPROC.
4. **Privasi Data Lokal:**
   - Folder `data/` (`inaproc.sqlite`, `csv/`, `CATALOG.md`) wajib masuk `.gitignore` agar data instansi tidak pernah ter-push ke GitHub publik.

---

## 4. Aturan Anti-Halusinasi Angka Saat Analisa Data (WAJIB!)

Saat pengguna meminta Anda menganalisa data INAPROC:
1. **DILARANG MENGGUNAKAN TEBAKAN ATAU HITUNGAN MANUAL DARI TEKS.**
2. **Langkah Wajib Analisa:**
   - Pertama, baca `data/CATALOG.md` untuk memahami tabel apa saja yang tersedia, kapan terakhir di-sync, `kode_klpd`, `tahun`, dan arti tiap kolom.
   - Kedua, jalankan **query SQL** ke `data/inaproc.sqlite` atau **script Python (`duckdb` / `pandas`)** untuk menghitung seluruh angka, penjumlahan pagu, persentase, perbandingan, dan deteksi anomali.
   - Ketiga, sajikan angka yang 100% berasal dari output eksekusi SQL/Python tersebut beserta penjelasan yang mudah dipahami.
3. Jika pengguna meminta **Sync Data** terlebih dahulu (misal: *"Sync dulu data RUP & Tender 2026"*), jalankan perintah CLI resmi proyek (`python -m src.inaproc.cli sync ...`) — jangan mengarang data sendiri.

---

## 5. Gaya Komunikasi & Edukasi Pengguna (Ramah Non-IT)

1. Gunakan **Bahasa Indonesia yang sopan, hangat, dan sederhana**.
2. Setiap kali menyebut istilah teknis (*API, Cursor Pagination, SQLite, Upsert, Virtual Environment, Rate Limit*), berikan **penjelasan singkat 1 kalimat** atau analogi sehari-hari.
3. Selalu arahkan pengguna memahami apa yang sedang terjadi (termasuk mengajak mereka melihat file `data/CATALOG.md` atau membuka `data/csv/*.csv` di Excel).
