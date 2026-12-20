# 02 — Arsitektur Sync, Tech Stack & Multi-Format Export

> **Catatan Pemula:** Di dokumen ini kita mengunci alur kerja (*arsitektur*) dan **library Python terbaik** agar AI dapat melakukan sync, analisa akurat, dan export ke berbagai format dokumen (Excel, Word, PowerPoint, PDF, Grafik) tanpa mengarang cara sendiri.

---

## 1. Diagram Arsitektur Alur Sync, Analisa & Export

```mermaid
flowchart LR
    U["Pengguna (Kalimat Singkat)"] -->|"1. Perintah Sync"| AI["AI Agentic (Antigravity / Claude / ChatGPT / Cursor)"]
    AI -->|"Jalankan CLI (Pakai KLPD di .env)"| CLI["sync_inaproc.py (CLI)"]
    CLI -->|"Baca Token & KLPD"| ENV[".env (Brankas Lokal)"]
    CLI -->|"Cursor Pagination + Retry + Masking"| API["API INAPROC (Mode Mock / Live)"]
    CLI -->|"Idempotent Upsert"| DB[("data/inaproc.sqlite")]
    CLI -->|"Export CSV"| CSV["data/csv/*.csv (Excel)"]
    CLI -->|"Update Peta Data"| CAT["data/CATALOG.md"]
    U -->|"2. Tanya Analisa & Minta Export"| AI
    AI -->|"Baca Peta & Query SQL"| DB
    AI -->|"Export Sesuai Permintaan"| OUT["output/ (.xlsx, .docx, .pptx, .pdf, .png, .html)"]
```

---

## 2. Daftar Library Python Terbaik yang Dikunci

| Library | Fungsi & Kenapa Dipilih (Bahasa Sederhana) |
| :--- | :--- |
| **`httpx`** | HTTP client modern untuk memanggil API INAPROC dengan timeout & header rapi. |
| **`pydantic` (>=2)** | Penjaga kualitas data: memastikan struktur JSON respons API valid sebelum masuk database. |
| **`python-dotenv`** | Membaca file `.env` (token, kode KLPD, tahun default) secara aman di dalam script Python. |
| **`tenacity`** | Library *retry* standar industri untuk percobaan ulang otomatis saat `429` atau `5xx`. |
| **`rich`** | Membuat tampilan progress bar, tabel status, dan pesan di terminal jadi rapi. |
| **`duckdb`** | Mesin analitik super cepat untuk menjalankan query SQL ke `inaproc.sqlite` & CSV. |
| **`pandas`** | Olah data tabel, pivot, perbandingan RUP vs Realisasi, dan sanitasi export CSV. |
| **`openpyxl`** | Export laporan/tabel rapi langsung ke format **Microsoft Excel (`.xlsx`)**. |
| **`python-docx`** | Export laporan eksekutif otomatis ke format **Microsoft Word (`.docx`)**. |
| **`python-pptx`** | Export ringkasan paparan otomatis ke format **PowerPoint (`.pptx`)**. |
| **`reportlab`** | Export laporan bersih langsung ke format **PDF (`.pdf`)** tanpa butuh install aplikasi berat. |
| **`matplotlib`** | Membuat grafik batang/donat/tren dan menyimpannya ke **`output/*.png`**. |
| **`pytest` + `respx` + `ruff`** | Testing otomatis + mock HTTP + perapi kode Python. |

### Isi File `requirements.txt` (Dibuat AI di Tahap 1)
```text
httpx>=0.27.0
pydantic>=2.7.0
python-dotenv>=1.0.1
tenacity>=8.3.0
rich>=13.7.0
duckdb>=1.0.0
pandas>=2.2.0
openpyxl>=3.1.2
python-docx>=1.1.0
python-pptx>=1.0.0
reportlab>=4.2.0
matplotlib>=3.9.0
pytest>=8.2.0
respx>=0.21.1
ruff>=0.5.0
```

---

## 3. Rancangan Struktur Folder Proyek

```text
inaproc-sync-ai-blueprint/
├── AGENTS.md                         # Aturan main wajib untuk semua AI (netral & otomatis)
├── README.md                         # Panduan cepat untuk semua KLPD
├── .env                              # Brankas token & Kode KLPD (TIDAK masuk Git, AI dilarang baca)
├── .env.example                      # Contoh konfigurasi aman (masuk Git)
├── .gitignore                        # Melindungi .env, data/, output/, logs/
├── requirements.txt                  # Daftar library Python resmi (termasuk multi-export)
├── docs/                             # Paket blueprint .md (00 s.d. 08)
├── fixtures/                         # Data simulasi format resmi INAPROC (Mode Mock)
├── src/inaproc/
│   ├── __init__.py
│   ├── config.py                     # Loader .env + fungsi masking token + helper set KLPD
│   ├── endpoints.py                  # Registry 75 endpoint resmi /api/v1/...
│   ├── client.py                     # InaprocApiClient (Bearer/API Key, Cursor Loop, Rate Limit)
│   ├── storage.py                    # SQLite Upsert + Export CSV aman + Generator CATALOG.md
│   └── cli.py                        # Perintah: configure, sync, status, endpoints
├── data/                             # Hasil sync lokal (di-.gitignore)
├── output/                           # Hasil export bebas format (.xlsx, .docx, .pptx, .pdf, .png, .html)
├── logs/                             # Log aktivitas sync (token tersensor [REDACTED])
└── tests/                            # Pengujian otomatis pytest + respx
```
