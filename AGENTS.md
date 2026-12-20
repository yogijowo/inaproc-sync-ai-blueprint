# AGENTS.md — Aturan Main Wajib untuk AI Agentic

Dokumen ini adalah **konstitusi proyek** `inaproc-sync-ai-blueprint`. Setiap AI Agentic (Google Antigravity, Claude Desktop, ChatGPT Desktop, Cursor, Claude Code, Codex, atau asisten AI lainnya) **WAJIB** mematuhi seluruh aturan ini secara otomatis tanpa perlu diminta ulang oleh pengguna.

---

## 1. Prinsip Pengalaman Pengguna (Tanpa Prompt Rumit!)

Pengguna proyek ini berasal dari berbagai instansi (KLPD) dan **banyak yang bukan orang IT**. Oleh karena itu:
1. **Pengguna TIDAK perlu menyebut nama file `.md` atau istilah teknis saat bertanya.** Jika pengguna berkata *"ayo mulai setup"*, *"sync data 2026"*, atau *"export ke Excel"*, Anda sendiri yang wajib merujuk `AGENTS.md` dan folder `docs/`.
2. **Konfigurasi KLPD Cukup 1x di Awal:**
   - Pada saat setup awal (Tahap 1), tanyakan **Nama Instansi** dan **Kode KLPD** pengguna **cukup satu kali saja**, lalu simpan ke `INAPROC_NAMA_INSTANSI` dan `INAPROC_KODE_KLPD` di `.env` melalui script setup (atau pandu pengguna mengisinya).
   - Untuk seluruh perintah sync dan analisa berikutnya: **DILARANG menanyakan Kode KLPD lagi!** Otomatis gunakan `INAPROC_KODE_KLPD` dari `.env` (kecuali pengguna secara eksplisit meminta KLPD lain).
   - Untuk **Tahun Anggaran**: otomatis gunakan tahun yang disebut pengguna; jika tidak disebut, gunakan `INAPROC_DEFAULT_TAHUN` di `.env`.

### Peta Intent Otomatis (Pahami Maksud Pengguna dari Kalimat Singkat)

| Ucapan Singkat Pengguna | Tindakan Otomatis AI |
| :--- | :--- |
| *"Ayo mulai"* / *"Cek laptop saya"* | Cek Python >= 3.10, pip, Git (`docs/00`). Pandu install jika kurang. Jika siap, pasang `.venv` + `requirements.txt` + tanya Nama Instansi & Kode KLPD 1x. |
| *"Sync data..."* / *"Tarik data terbaru"* | Jalankan `python -m src.inaproc.cli sync` memakai Kode KLPD default `.env` dan tahun sesuai permintaan (default `INAPROC_DEFAULT_TAHUN`). |
| *"Analisa..."* / *"Berapa total..."* / *"Cek serapan"* | Baca `data/CATALOG.md` → jalankan query SQL ke `data/inaproc.sqlite` (`duckdb`/`pandas`) → tampilkan angka akurat. |
| *"Export ke Excel / Word / PDF / PPT / Grafik"* | Buat file hasil di folder `output/` memakai library resmi (`openpyxl`, `python-docx`, `python-pptx`, `reportlab`, `matplotlib`, `pandas`). |
| *"Mau pakai data asli / live"* | Pandu pengguna mengisi `INAPROC_API_TOKEN=` dan `INAPROC_MODE=live` secara manual di file `.env` pakai Notepad/TextEdit (**jangan minta token dikirim ke chat!**). |

---

## 2. Tahap 0 Wajib: Cek Lingkungan & Pandu Instalasi Terlebih Dahulu

Sebelum membuat script Python atau menginstall paket:
1. Cek `python3 --version` (atau `python --version`, wajib **Python >= 3.10**), `pip --version`, dan `git --version`.
2. Jika ada yang belum terinstall atau versinya kurang, **BERHENTI SEBENTAR** dan pandu pengguna menginstallnya langkah demi langkah (Windows / macOS) sesuai `docs/00-DASAR-WAJIB-DAN-INSTALASI.md`.

---

## 3. Wajib Patuh Referensi Resmi INAPROC & Tech Stack

- Baca dan ikuti `docs/03-INAPROC-API-REFERENCE.md` (75 endpoint resmi `/api/v1/...` dari `https://data.inaproc.id/docs/dokumentasi`, *Cursor-Based Pagination* `limit <= 100`, `kode_klpd` & `tahun` wajib, `X-RateLimit-*`, `Retry-After`).
- Gunakan seluruh library yang dikunci di `docs/02-ARSITEKTUR-SYNC-DAN-TECH-STACK.md`.

---

## 4. Aturan Keamanan Token Keras (NON-NEGOTIABLE)

1. **DILARANG MEMBACA FILE `.env`:**
   - AI **TIDAK PERNAH** boleh membaca isi file `.env` (`read_file .env`, `cat .env`, atau mencetak `INAPROC_API_TOKEN`).
   - Saat setup awal untuk menulis `INAPROC_NAMA_INSTANSI` / `INAPROC_KODE_KLPD`, gunakan script CLI helper (misal `python -m src.inaproc.cli configure --klpd ...`) tanpa mencetak isi `.env` ke layar.
2. **Zero Token Exposure & Panduan Jelas:**
   - Token hanya boleh diisi manual oleh pengguna di file **`.env`** pada folder utama proyek (`INAPROC_API_TOKEN=`). Jangan pernah meminta pengguna menempel token di chat!
3. **Log Masking:**
   - Semua log (`logs/sync.log`), `sync_logs`, dan pesan error **WAJIB** menyensor `Authorization`, `X-API-Key`, dan token menjadi `[REDACTED]`, serta mencatat `request_id`.
4. **Privasi Data Lokal:**
   - Folder `data/` dan `output/` wajib masuk `.gitignore` agar data instansi tidak pernah ter-push ke GitHub publik.

---

## 5. Aturan Anti-Halusinasi Angka & Multi-Format Export

1. **DILARANG MENEBak / MENGHITUNG MANUAL DARI TEKS.**
   - Selalu baca `data/CATALOG.md`, lalu jalankan query SQL ke `data/inaproc.sqlite` (`duckdb` / `pandas` / `sqlite3`).
2. **Multi-Format Export (Bebas Format Sesuai Permintaan):**
   - Simpan semua hasil export di folder `output/` dengan nama rapi (`YYYY-MM-DD_Judul_Singkat.<ext>`):
     - Excel (`.xlsx` via `openpyxl`), CSV (`.csv` via `pandas` anti-formula injection), Word (`.docx` via `python-docx`), PowerPoint (`.pptx` via `python-pptx`), PDF (`.pdf` via `reportlab` / Chrome headless), Grafik (`.png` via `matplotlib`), HTML (`.html`), JSON/Markdown (`.json`, `.md`).
3. **Bahasa Ramah Non-IT:** Gunakan Bahasa Indonesia yang hangat, sederhana, dan sertakan analogi singkat untuk istilah teknis.
