# 08 — Roadmap Praktik Bertahap (Tahap 0 s.d. Tahap 6)

> **Catatan Pemula:** Jangan menyuruh AI mengerjakan semuanya sekaligus! Ikuti langkah bertahap di bawah ini supaya Anda paham setiap bagiannya.

---

## Tahap 0 — Cek Lingkungan Python & Git
* **Prompt ke AI:**
  > *"Baca `AGENTS.md` dan `docs/00-DASAR-WAJIB-DAN-INSTALASI.md`. Cek versi Python (`>= 3.10`), pip, dan Git di komputer saya. Jika ada yang belum siap, pandu saya menginstallnya dulu."*

## Tahap 1 — Siapkan Virtual Environment, Library & `.env`
* **Prompt ke AI:**
  > *"Lanjutkan Tahap 1 sesuai `docs/02-ARSITEKTUR-SYNC-DAN-TECH-STACK.md`. Buat `requirements.txt`, siapkan virtual environment `.venv`, install seluruh library di `requirements.txt`, dan salin `.env.example` menjadi `.env` (biarkan mode `mock`). Ingat: jangan membaca isi `.env` setelah dibuat."*

## Tahap 2 — Buat Endpoint Registry (75 Endpoint Resmi) & Mock Fixtures
* **Prompt ke AI:**
  > *"Kerjakan Tahap 2 sesuai `docs/03-INAPROC-API-REFERENCE.md` dan `docs/04-FORMAT-DATA-LOKAL-AI.md`. Buat `src/inaproc/config.py` (dengan fungsi masking token), `src/inaproc/endpoints.py` (berisi 75 endpoint resmi `/api/v1/...`), dan folder `fixtures/` (data mock untuk RUP Penyedia 2 halaman cursor, Tender Pengumuman, dan E-Katalog E-Purchasing)."*

## Tahap 3 — Buat API Client & Penyimpanan 3-Lapis (`SQLite + CSV + CATALOG.md`)
* **Prompt ke AI:**
  > *"Kerjakan Tahap 3 sesuai `docs/02-ARSITEKTUR-SYNC-DAN-TECH-STACK.md`, `docs/04-FORMAT-DATA-LOKAL-AI.md`, dan `docs/05-KEAMANAN-TOKEN-DAN-DATA.md`. Buat `src/inaproc/client.py` (support Mode Mock & Live, Cursor Pagination, Retry `429`/`5xx`, stop pada `401`/`403`, Log Masking), `src/inaproc/storage.py` (SQLite Upsert anti-duplikat, export CSV aman untuk Excel, dan auto-update `data/CATALOG.md`), serta `src/inaproc/cli.py`."*

## Tahap 4 — Jalankan Pengujian Otomatis (`pytest`)
* **Prompt ke AI:**
  > *"Kerjakan Tahap 4 sesuai `docs/07-TESTING-DAN-VALIDASI.md`. Buat semua unit/integration test dengan `pytest` dan `respx`, lalu jalankan `pytest -v` dan `ruff check` sampai semua lulus."*

## Tahap 5 — Praktik Sync Data per Perintah ke Lokal
* **Prompt ke AI:**
  > *"Tolong sync data `rup.paket_penyedia_terumumkan`, `tender.pengumuman`, dan `ekatalog.paket_e_purchasing` untuk `kode_klpd` D123 tahun 2026 memakai CLI resmi. Setelah selesai, tampilkan ringkasan `data/CATALOG.md`."*
* **Cek Manual Peserta:** Coba jalankan sync 2 kali (jumlah data tetap, tidak dobel!), lalu buka salah satu file di `data/csv/` memakai **Microsoft Excel**.

## Tahap 6 — Ajak AI Menganalisa Data & Membuat Grafik Laporan
* **Prompt ke AI:** *(Ambil dari `docs/06-CONTOH-PROMPT-ANALISA.md`)*
  > *"Berdasarkan `data/CATALOG.md` dan `data/inaproc.sqlite`, hitung total pagu per OPD, bandingkan RUP dengan realisasi Tender & E-Katalog, cek apakah ada paket yang berpotensi mirip, lalu buatkan grafik Top 5 OPD ke `output/grafik_pagu_opd.png` dan ringkasan eksekutif ke `output/laporan_2026.md`."*
