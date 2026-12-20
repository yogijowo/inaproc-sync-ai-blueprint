# 02 — Arsitektur Sync & Tech Stack Python

> **Catatan Pemula:** Di dokumen ini kita menetapkan alur kerja (*arsitektur*) dan **library Python terbaik** yang dikunci agar AI tidak membuat script asal-asalan (*AI Slop*).

---

## 1. Diagram Arsitektur Alur Sync & Analisa

```mermaid
flowchart LR
    U["Pengguna (Chat ke AI)"] -->|"1. Perintah Sync Data"| AI["AI Agentic (Aplikasi AI Desktop)"]
    AI -->|"Jalankan CLI (Tanpa Baca .env)"| CLI["sync_inaproc.py (CLI)"]
    CLI -->|"Baca Token Aman"| ENV[".env (Brankas Lokal)"]
    CLI -->|"Cek Path dari Registry"| REG["75 Endpoint Resmi /api/v1/..."]
    CLI -->|"Cursor Pagination + Retry + Masking"| API["API INAPROC (Mode Mock / Live)"]
    CLI -->|"Idempotent Upsert"| DB[("data/inaproc.sqlite")]
    CLI -->|"Export Aman"| CSV["data/csv/*.csv (Excel)"]
    CLI -->|"Update Peta Data"| CAT["data/CATALOG.md"]
    U -->|"2. Tanya Analisa & Grafik"| AI
    AI -->|"Baca Peta"| CAT
    AI -->|"Query SQL / DuckDB / Pandas"| DB
    AI -->|"Output Akurat + Grafik"| OUT["Insight / Tabel / output/*.png"]
```

---

## 2. Daftar Library Python Terbaik yang Dikunci

| Library | Fungsi & Kenapa Dipilih (Bahasa Sederhana) |
| :--- | :--- |
| **`httpx`** | HTTP client modern untuk memanggil API INAPROC dengan dukungan timeout & header yang rapi. |
| **`pydantic` (>=2)** | Penjaga kualitas data: memastikan struktur JSON respons API (termasuk `meta.cursor`, `meta.has_more`, dan `error.request_id`) valid sebelum masuk database. |
| **`python-dotenv`** | Membaca file `.env` secara aman di dalam script Python. |
| **`tenacity`** | Library *retry* standar industri: menangani percobaan ulang otomatis dengan *exponential backoff + jitter* saat kena `429` atau `5xx`. |
| **`rich`** | Membuat tampilan progress bar, tabel status, dan pesan di terminal jadi rapi dan mudah dibaca pemula. |
| **`duckdb`** | Mesin analitik super cepat yang bisa menjalankan query SQL kompleks langsung ke `inaproc.sqlite` maupun file CSV. |
| **`pandas`** | Library standar dunia untuk olah data tabel, pivot, perbandingan RUP vs Realisasi, dan sanitasi export CSV. |
| **`matplotlib`** | Membuat grafik batang/donat/tren pengadaan dan menyimpannya ke `output/*.png` untuk bahan paparan. |
| **`pytest` + `respx`** | Framework testing otomatis + mock HTTP khusus `httpx` untuk menguji cursor pagination, `401`, dan `429`. |
| **`ruff`** | Linter & formatter Python super cepat agar kode tetap bersih. |

### Isi File `requirements.txt` (Dibuat AI di Tahap 1)
```text
httpx>=0.27.0
pydantic>=2.7.0
python-dotenv>=1.0.1
tenacity>=8.3.0
rich>=13.7.0
duckdb>=1.0.0
pandas>=2.2.0
matplotlib>=3.9.0
pytest>=8.2.0
respx>=0.21.1
ruff>=0.5.0
```

---

## 3. Rancangan Struktur Folder Proyek

```text
inaproc-sync-ai-blueprint/
├── AGENTS.md                         # Aturan main wajib untuk AI (termasuk larangan baca .env)
├── README.md                         # Panduan utama repository
├── .env                              # Brankas token lokal (TIDAK masuk Git, AI dilarang baca)
├── .env.example                      # Contoh konfigurasi aman (masuk Git)
├── .gitignore                        # Melindungi .env, data/, logs/, output/
├── requirements.txt                  # Daftar library Python resmi
├── docs/                             # Paket blueprint .md (00 s.d. 08)
├── fixtures/                         # Data simulasi format resmi INAPROC (Mode Mock)
│   ├── rup_paket_penyedia_p1.json
│   ├── rup_paket_penyedia_p2.json
│   ├── tender_pengumuman_p1.json
│   └── ekatalog_paket_p1.json
├── src/inaproc/
│   ├── __init__.py
│   ├── config.py                     # Loader .env + fungsi log masking token
│   ├── endpoints.py                  # Registry 75 endpoint resmi /api/v1/...
│   ├── client.py                     # InaprocApiClient (Bearer/API Key, Cursor Loop, Rate Limit)
│   ├── storage.py                    # SQLite Upsert + Export CSV aman + Generator CATALOG.md
│   └── cli.py                        # Perintah: sync, status, endpoints, analyze-check
├── data/                             # Hasil sync lokal (di-.gitignore)
│   ├── inaproc.sqlite
│   ├── csv/
│   └── CATALOG.md
├── output/                           # Hasil grafik (.png) & laporan (.md/.html)
├── logs/                             # Log aktivitas sync (token tersensor [REDACTED])
└── tests/
    ├── test_client_pagination.py
    ├── test_storage_upsert.py
    └── test_security_masking.py
```
