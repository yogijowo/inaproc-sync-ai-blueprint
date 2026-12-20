# Inaproc Sync & AI Data Analyst Blueprint

> **Starter Blueprint Sesi Ngulik Bareng: "Ngulik AI Bareng: Sync & Analisa Data INAPROC"**  
> **Narasumber:** Yogi Anggoro (Pranata Komputer Ahli Pertama — LPSE Bagian PBJ Setda Kabupaten Kudus)

Selamat datang! Repository ini adalah **cetak biru (blueprint)** lengkap berisi dokumen `.md` untuk memandu AI Agentic (seperti **Google Aplikasi AI Desktop**, **Claude Code**, **Cursor**, atau **OpenAI Codex**) membangun sistem **Sync & Analisa Data INAPROC Lokal** berbasis **Python + SQLite + CSV**.

Tujuannya sederhana namun sangat berdampak: **Anda cukup memerintahkan AI untuk menyinkronkan data dari `data.inaproc.id`, data tersimpan rapi & aman di komputer lokal, lalu Anda bisa mengajak AI menganalisa data tersebut (rekap pagu, serapan, deteksi anomali, hingga grafik laporan pimpinan) tanpa halusinasi angka!**

---

## Alur Kerja Utama

```text
Perintah Anda ke AI ("Sync data RUP & Tender 2026")
   │
   ▼
Script Python (`sync_inaproc.py`) membaca Token rahasia dari `.env` (AI dilarang baca `.env`)
   │
   ▼
Tarik data resmi API INAPROC (Mode Mock / Live, Cursor Pagination, Anti-Dobel Upsert)
   │
   ▼
Simpan Lokal 3-Lapis yang Ramah AI & Excel:
   1. `data/inaproc.sqlite`  (Database 1 file — untuk query SQL presisi 100% akurat)
   2. `data/csv/*.csv`       (File Excel/CSV — siap dibuka langsung oleh non-IT)
   3. `data/CATALOG.md`      (Peta ringkas — agar AI langsung paham struktur data lokal)
   │
   ▼
Ajak AI Analisa Data ("OPD mana serapan terendah? Buat grafik & ringkasan pimpinan!")
```

---

## Cara Pakai untuk Peserta Sesi

### 1. Clone Repository Ini
```bash
git clone https://github.com/yogijowo/inaproc-sync-ai-blueprint.git
cd inaproc-sync-ai-blueprint
```

### 2. Buka di Aplikasi AI Desktop Pilihan Anda (Google Antigravity, Claude Desktop, ChatGPT Desktop, atau Cursor)
Buka folder `inaproc-sync-ai-blueprint` sebagai workspace proyek.

### 3. Pelajari Dasarnya Dulu!
Luangkan 5–10 menit membaca [docs/00-DASAR-WAJIB-DAN-INSTALASI.md](./docs/00-DASAR-WAJIB-DAN-INSTALASI.md) agar Anda paham konsep API, Token, `.env`, SQLite, CSV, Git, dan kenapa AI butuh query SQL agar tidak salah hitung.

### 4. Copy-Paste "Prompt Pembuka" Ini ke AI
```text
Halo! Tolong baca file AGENTS.md dan seluruh dokumen di folder docs/ (mulai dari 00 sampai 08).

Sebelum menulis kode apa pun:
1. Cek dulu apakah komputer saya sudah terinstall Python >= 3.10, pip, dan Git.
2. Jika ada yang belum terinstall atau versinya kurang, berhenti dulu dan pandu saya cara menginstallnya langkah demi langkah dengan bahasa yang mudah dipahami pemula.
3. Jika semua sudah siap, buatkan rencana kerja Tahap 0 dan Tahap 1 sesuai docs/08-ROADMAP-PRAKTIK.md untuk saya setujui.
```

---

## Peta Dokumen Blueprint (Urutan Baca)

| Urutan | File | Fungsi Utama |
| :---: | :--- | :--- |
| **Aturan** | [`AGENTS.md`](./AGENTS.md) | Konstitusi wajib bagi AI (cek Python/Git, dilarang baca `.env`, wajib query SQL/Python untuk hitung angka) |
| **00** | [`docs/00-DASAR-WAJIB-DAN-INSTALASI.md`](./docs/00-DASAR-WAJIB-DAN-INSTALASI.md) | 5 dasar wajib (analogi sederhana) + cek & panduan instalasi Python 3.10+ & Git di Windows/macOS |
| **01** | [`docs/01-TUJUAN-DAN-SKENARIO-ANALISA.md`](./docs/01-TUJUAN-DAN-SKENARIO-ANALISA.md) | Masalah, tujuan, siapa penggunanya, dan skenario analisa data pengadaan |
| **02** | [`docs/02-ARSITEKTUR-SYNC-DAN-TECH-STACK.md`](./docs/02-ARSITEKTUR-SYNC-DAN-TECH-STACK.md) | Arsitektur sistem & library Python terbaik (`httpx`, `pydantic`, `duckdb`, `pandas`, `matplotlib`, `pytest`) |
| **03** | [`docs/03-INAPROC-API-REFERENCE.md`](./docs/03-INAPROC-API-REFERENCE.md) | Kamus lengkap **75 endpoint resmi `/api/v1/...`** dari `data.inaproc.id/docs`, cursor pagination, & error format |
| **04** | [`docs/04-FORMAT-DATA-LOKAL-AI.md`](./docs/04-FORMAT-DATA-LOKAL-AI.md) | Format penyimpanan 3-lapis (`inaproc.sqlite`, `csv/`, `CATALOG.md`) & spesifikasi Mode Mock |
| **05** | [`docs/05-KEAMANAN-TOKEN-DAN-DATA.md`](./docs/05-KEAMANAN-TOKEN-DAN-DATA.md) | Standar keamanan terbaik: isolasi token `.env`, IP whitelist, log masking, & privasi data instansi |
| **06** | [`docs/06-CONTOH-PROMPT-ANALISA.md`](./docs/06-CONTOH-PROMPT-ANALISA.md) | Kumpulan prompt siap pakai untuk sync data, analisa pagu/serapan, deteksi anomali, & buat grafik |
| **07** | [`docs/07-TESTING-DAN-VALIDASI.md`](./docs/07-TESTING-DAN-VALIDASI.md) | Pengujian otomatis (`pytest` + `respx`) untuk cursor pagination, anti-duplikat, & error `401`/`429` |
| **08** | [`docs/08-ROADMAP-PRAKTIK.md`](./docs/08-ROADMAP-PRAKTIK.md) | Roadmap praktik bertahap (Tahap 0–6) lengkap dengan prompt siap pakai |
