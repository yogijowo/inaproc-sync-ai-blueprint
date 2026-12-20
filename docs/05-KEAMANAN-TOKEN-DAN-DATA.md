# 05 — Standar Keamanan Token & Privasi Data Instansi

> **Catatan Pemula:** Saat memakai AI untuk mengolah data instansi pemerintah (INAPROC), keamanan ada di urutan nomor satu. Dokumen ini memastikan **Token API tidak pernah bocor** dan **data instansi tidak sembarangan keluar**.

---

## 1. Aturan Isolasi Token (*AI Dilarang Baca `.env`*)

1. **Brankas Terpisah (`.env`):**
   - Token INAPROC (`INAPROC_API_TOKEN`) hanya disimpan di file `.env` lokal.
   - File `.env` **wajib** ada di `.gitignore` agar tidak pernah ter-push ke GitHub.
2. **AI Tidak Pernah Melihat Token:**
   - Di `AGENTS.md`, AI **dilarang keras** membaca isi file `.env`.
   - Saat Anda menyuruh AI *"Sync data RUP"*, AI hanya menjalankan perintah terminal `python -m src.inaproc.cli sync ...`. Script Python-lah yang membaca `.env` secara internal.
3. **IP Whitelisting & HTTPS (Standar `data.inaproc.id/portal`):**
   - Untuk mode `live`, token yang dibuat di portal developer INAPROC hanya berlaku dari **IP Publik yang sudah di-whitelist**.
   - Script wajib memanggil `https://data.inaproc.id` dengan verifikasi SSL aktif (`verify=True`).

---

## 2. *Log Masking* & Penanganan Error Resmi

- Di `src/inaproc/config.py`, buat fungsi `mask_secret(text)` yang otomatis mengganti nilai `INAPROC_API_TOKEN`, header `Authorization: Bearer ...`, dan `X-API-Key: ...` dengan `[REDACTED]` sebelum ditulis ke `logs/sync.log`, `sync_logs` SQLite, atau ditampilkan di terminal.
- Jika server INAPROC membalas error resmi (`401 TOKEN_EXPIRED`, `403 FORBIDDEN`, `429 RATE_LIMIT_EXCEEDED`), simpan **`error.request_id`** agar mudah ditelusuri ke tim support LKPP tanpa perlu mencatat token.

---

## 3. Privasi Data Lokal & Anti *CSV Formula Injection*

1. **Folder `data/` dan `output/` Masuk `.gitignore`:**
   - Hasil sync (`inaproc.sqlite`, `csv/`, `CATALOG.md`) dan hasil grafik/laporan **tidak boleh ikut ter-commit ke GitHub publik**.
2. **Analisa Lokal, Bukan Paste Data Mentah ke Chat Umum:**
   - Dengan menjalankan query SQL/Python di laptop lokal, AI tidak perlu meng-upload seluruh tabel mentah secara manual ke web chat sembarangan.
3. **Sanitasi Excel/CSV:**
   - Nilai sel yang diawali `=`, `+`, `-`, `@`, `\t`, atau `\r` wajib diberi prefix `'` saat diekspor ke CSV agar tidak mengeksekusi rumus berbahaya di Microsoft Excel.

---

## 4. Checklist Audit Keamanan Sebelum Selesai

- [ ] File `.env` dan folder `data/` ada di `.gitignore` dan tidak muncul di `git status`.
- [ ] Pencarian token di kode `src/`, `tests/`, dan `logs/` hasilnya **nihil** (`[REDACTED]`).
- [ ] AI tidak pernah membaca `.env`.
- [ ] `pytest` lulus 100% termasuk `test_security_masking.py`.
