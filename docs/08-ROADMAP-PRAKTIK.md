# 08 — Roadmap Praktik (Alur Simpel untuk Semua KLPD)

> **Catatan Pemula:** Anda cukup mengetik **kalimat singkat** di bawah ini ke Aplikasi AI Desktop Anda (Google Antigravity, Claude Desktop, ChatGPT Desktop, atau Cursor). Anda **tidak perlu** menyebut nama file `.md` atau menulis ulang Kode KLPD berkali-kali.

---

## Tahap 0 & 1 — Cek Laptop, Pasang Library & Setel Instansi (Cukup 1x!)
* **Ketik ke AI:**
  > *"Halo, bantu saya cek apakah Python dan Git di laptop ini sudah siap. Kalau sudah siap, pasang semua kebutuhan proyeknya. Instansi saya [Nama Instansi Anda] dengan kode KLPD [Kode KLPD, misal D123]."*
* **Yang Dikerjakan AI Otomatis:**
  - Mengecek Python `>= 3.10`, `pip`, dan `Git` (memandu install dulu jika belum ada).
  - Membuat `.venv`, menginstall `requirements.txt`, menyalin `.env.example` menjadi `.env`, dan menyimpan **Nama Instansi + Kode KLPD** Anda ke `.env` (sekali ini saja — seterusnya tidak akan ditanya lagi!).

---

## Tahap 2 & 3 — Bangun Mesin Sync & Penyimpanan Lokal
* **Ketik ke AI:**
  > *"Sekarang siapkan mesin sync INAPROC dan penyimpanan lokalnya sesuai standar proyek ini."*
* **Yang Dikerjakan AI Otomatis:**
  - Membuat katalog 75 endpoint resmi `/api/v1/...`, data simulasi (`mock`), mesin sync (`client.py` dengan cursor pagination, retry, & sensor token `[REDACTED]`), penyimpanan 3-lapis (`inaproc.sqlite`, `csv/`, `CATALOG.md`), serta CLI.

---

## Tahap 4 — Uji Otomatis (`pytest`)
* **Ketik ke AI:**
  > *"Buatkan dan jalankan tes otomatis untuk memastikan sync tidak dobel dan token tetap aman."*
* **Cek Hasil:** AI menjalankan `pytest` dan memastikan semua tes lulus.

---

## Tahap 5 — Sync Data (Mode Simulasi / Mode Asli)
* **Untuk Latihan (Mode Simulasi / Mock):**
  > *"Tolong sync data RUP, Tender, dan E-Katalog tahun 2026."*
  *(Perhatikan: Anda tidak perlu menyebut Kode KLPD lagi!)*
* **Jika Mau Pakai Data Asli Instansi (Mode Live):**
  1. Buka file **`.env`** di folder utama proyek pakai **Notepad** (Windows) atau **TextEdit** (Mac).
  2. Tempel Token Resmi dari `https://data.inaproc.id/portal` di baris `INAPROC_API_TOKEN=`.
  3. Ubah `INAPROC_MODE=mock` menjadi `INAPROC_MODE=live`, lalu simpan (`Ctrl+S` / `Cmd+S`).
  4. *(Jangan tempel token di chat AI!)* Baru ketik ke AI: *"Tolong sync data RUP tahun 2026."*

---

## Tahap 6 — Analisa Data & Export ke Format Apa Pun
* **Ketik ke AI (bebas pilih sesuai kebutuhan):**
  > *"Hitung Top 5 OPD pagu terbesar dan cek OPD mana yang serapannya paling rendah."*
  > *"Export hasil analisa tadi beserta grafiknya ke file Excel dan Word."* (bisa juga minta **PDF**, **PowerPoint**, **PNG**, **HTML**, atau **CSV** — semua otomatis tersimpan di folder `output/`).
