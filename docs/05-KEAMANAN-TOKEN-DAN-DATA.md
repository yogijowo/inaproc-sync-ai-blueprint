# 05 — Standar Keamanan Token & Privasi Data Instansi

> **Catatan Pemula:** Saat memakai AI untuk mengolah data instansi pemerintah (INAPROC), keamanan ada di urutan nomor satu. Dokumen ini menjelaskan **di mana Token INAPROC disimpan**, cara mengisinya dengan aman, dan cara menjaga data instansi tetap di laptop Anda.

---

## 1. Di Mana Token INAPROC Disimpan & Cara Mengisinya?

Token INAPROC **disimpan di file `.env`** yang berada di **folder utama proyek** (sejajar dengan `README.md` dan `AGENTS.md`).

Jika Anda sudah punya Token Resmi dari portal developer `https://data.inaproc.id/portal`:
1. Buka folder proyek `inaproc-sync-ai-blueprint` di File Explorer (Windows) atau Finder (Mac).
2. Buka file **`.env`** menggunakan **Notepad** (Windows) atau **TextEdit** (Mac). *(Catatan: di Mac, tekan `Cmd + Shift + .` di Finder jika file berawalan titik tersembunyi).*
3. Cari baris `INAPROC_API_TOKEN=` dan `INAPROC_MODE=`, lalu ubah menjadi:
   ```env
   INAPROC_MODE=live
   INAPROC_API_TOKEN=tempel_token_resmi_anda_di_sini
   ```
4. Simpan (`Ctrl+S` / `Cmd+S`) dan tutup file.
5. **ATURAN KERAS:** **Jangan pernah menempel atau mengirim token asli Anda ke kolom chat AI!**

---

## 2. Aturan Isolasi Token (*AI Dilarang Baca `.env`*)

1. **AI Tidak Pernah Melihat Token:**
   - Di `AGENTS.md`, AI **dilarang keras** membaca isi file `.env`.
   - Saat Anda menyuruh AI *"Sync data terbaru"*, AI hanya menjalankan script `python -m src.inaproc.cli sync`. Script Python-lah yang membaca `.env` secara internal.
2. **IP Whitelisting & HTTPS (Standar `data.inaproc.id/portal`):**
   - Token mode `live` hanya berlaku dari **IP Publik yang sudah didaftarkan** di portal INAPROC, dan wajib lewat `https://` (`verify=True`).

---

## 3. *Log Masking* & Penanganan Error Resmi

- Fungsi `mask_secret(text)` di `src/inaproc/config.py` otomatis menyensor nilai `INAPROC_API_TOKEN`, header `Authorization: Bearer ...`, dan `X-API-Key: ...` menjadi `[REDACTED]` sebelum ditulis ke `logs/sync.log`, `sync_logs` SQLite, atau ditampilkan di layar.
- Jika server INAPROC membalas error (`401 TOKEN_EXPIRED`, `403 FORBIDDEN`, `429 RATE_LIMIT_EXCEEDED`), sistem menyimpan **`error.request_id`** agar mudah ditelusuri ke tim support LKPP tanpa mencatat token.

---

## 4. Privasi Data Lokal & Anti *CSV Formula Injection*

1. **Folder `data/` dan `output/` Masuk `.gitignore`:**
   - Semua hasil sync (`inaproc.sqlite`, `csv/`, `CATALOG.md`) dan semua hasil export (`.xlsx`, `.docx`, `.pptx`, `.pdf`, `.png`, `.html`, `.md`, `.json`) **otomatis terblokir dari GitHub publik**.
2. **Sanitasi Excel/CSV:**
   - Nilai sel yang diawali `=`, `+`, `-`, `@`, `\t`, atau `\r` wajib diberi prefix `'` saat diekspor ke CSV agar tidak mengeksekusi rumus berbahaya di Excel.
