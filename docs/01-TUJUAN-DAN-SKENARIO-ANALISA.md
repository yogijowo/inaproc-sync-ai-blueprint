# 01 — Tujuan & Skenario Analisa Data INAPROC

> **Catatan Pemula:** Dokumen ini menjelaskan **masalah apa yang mau kita selesaikan** dan **pertanyaan bisnis apa saja yang nanti bisa dijawab AI** setelah data INAPROC tersimpan rapi di komputer lokal.

---

## 1. Latar Belakang Masalah

Setiap instansi pemerintah (KLPD) memiliki data pengadaan di **INAPROC** (Rencana Umum Pengadaan / RUP, Tender, Non-Tender, dan E-Katalog). Di lapangan:
1. Untuk menjawab pertanyaan pimpinan seperti *"OPD mana yang serapan E-Katalognya paling rendah?"* atau *"Berapa total pagu per metode pengadaan?"*, staf harus mengunduh banyak file Excel lalu menggabungkannya dengan `VLOOKUP`/Pivot Table berjam-jam.
2. Jika data JSON mentah langsung ditempel ke chat AI publik:
   - **Data instansi bocor** ke luar,
   - **Konteks AI cepat penuh**, dan
   - **AI sering salah hitung (halusinasi angka)**.

---

## 2. Gol Utama Sistem

Membangun **INAPROC AI Data Sync & Analyst** — sebuah *toolkit* lokal yang memungkinkan pengguna non-IT maupun praktisi TI untuk:
1. **Memerintahkan AI melakukan Sync Data INAPROC** ke komputer lokal kapan pun dibutuhkan (sesuai `kode_klpd`, `tahun`, dan modul endpoint resmi).
2. **Menjaga Token INAPROC 100% aman** di `.env` (AI tidak pernah membaca `.env`, dan token tidak pernah bocor di log).
3. **Menyimpan data dalam format 3-lapis ramah AI & Excel** (`data/inaproc.sqlite`, `data/csv/*.csv`, dan `data/CATALOG.md`).
4. **Mengajak AI berdiskusi & menganalisa data secara presisi** (AI mengeksekusi query SQL/Python ke SQLite, bukan menebak angka), hingga menghasilkan tabel ringkasan, deteksi anomali, dan grafik laporan pimpinan.

---

## 3. Siapa yang Cocok Menggunakan?

- **Pranata Komputer / Admin LPSE:** Otomasi tarik data berkala & audit cepat anomali pengadaan.
- **Pokja Pemilihan / PPK / Staf Bagian PBJ:** Cek progres realisasi RUP vs Tender & E-Katalog tanpa rumus Excel rumit.
- **Pimpinan / Kepala Bagian:** Mendapat ringkasan eksekutif 1 halaman + grafik dalam hitungan menit.
- **Mahasiswa / Peneliti / Pemula:** Belajar integrasi API pemerintah yang aman + praktik nyata *AI Data Analysis*.

---

## 4. Kriteria Keberhasilan Sesi

1. Peserta berhasil menjalankan sync data (Mode `mock` saat latihan) lewat perintah ke AI.
2. Data tersimpan rapi di `data/inaproc.sqlite`, `data/csv/*.csv` (bisa dibuka di Excel), dan `data/CATALOG.md` ter-update otomatis.
3. Menjalankan sync **2 kali berturut-turut** tidak menggandakan baris data (*Idempotent Upsert*).
4. AI mampu menjawab minimal 3 pertanyaan analisa (rekap pagu per OPD, perbandingan RUP vs Realisasi, dan deteksi paket mirip) dengan **angka yang 100% cocok** dengan data di SQLite/CSV.
5. Token di `.env` tidak pernah terbaca/tercetak oleh AI maupun masuk ke Git.
