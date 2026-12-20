# 01 — Tujuan & Skenario Analisa Data INAPROC (Universal Semua KLPD)

> **Catatan Pemula:** Dokumen ini menjelaskan **masalah apa yang mau kita selesaikan** dan **pertanyaan serta export apa saja yang bisa langsung dikerjakan AI** untuk instansi/KLPD mana pun di Indonesia.

---

## 1. Latar Belakang Masalah

Setiap instansi pemerintah (**KLPD** — Kementerian, Lembaga, maupun Pemerintah Daerah) memiliki data pengadaan di **INAPROC** (RUP, Tender, Non-Tender, dan E-Katalog). Di lapangan:
1. Untuk menjawab pertanyaan pimpinan seperti *"OPD mana yang serapan E-Katalognya paling rendah?"*, staf harus mengunduh banyak file lalu menggabungkannya manual di Excel berjam-jam.
2. Jika data JSON mentah langsung ditempel ke chat AI publik: **data instansi bocor**, konteks AI cepat penuh, dan **AI sering salah hitung (halusinasi angka)**.

---

## 2. Gol Utama Sistem

Membangun **INAPROC AI Data Sync & Analyst** yang **universal untuk semua KLPD** dan sangat mudah dipakai:
1. **Setup Identitas KLPD Cukup 1x:** Kode KLPD disimpan di `.env` saat awal setup — selanjutnya user cukup berkata *"sync data 2026"* tanpa mengulang kode KLPD.
2. **Tanpa Prompt Rumit:** User cukup bertanya dengan bahasa sehari-hari yang singkat (tidak perlu menyebut nama file `.md` atau istilah teknis).
3. **Token 100% Aman di `.env`:** AI tidak pernah membaca `.env`, dan token tidak pernah bocor di log.
4. **Hitung Presisi 100%:** AI menganalisa data lewat query SQL/Python ke `data/inaproc.sqlite` (nol halusinasi angka).
5. **Bisa Export Berupa Apa Pun:** Hasil analisa maupun data mentah dapat langsung diekspor ke **Excel (`.xlsx`), CSV (`.csv`), Word (`.docx`), PowerPoint (`.pptx`), PDF (`.pdf`), Grafik (`.png`), HTML (`.html`), Markdown (`.md`), atau JSON (`.json`)** ke folder `output/`.

---

## 3. Kriteria Keberhasilan

1. User dari KLPD mana pun cukup menyebutkan Nama Instansi & Kode KLPD **1 kali saat setup awal**.
2. Perintah sync singkat (*"Sync data RUP dan Tender 2026"*) berjalan mulus dan anti-duplikat (*Idempotent Upsert*).
3. AI mampu menjawab pertanyaan analisa dengan angka 100% akurat dan mengekspornya ke format pilihan user (Excel/Word/PDF/PPT/Grafik).
4. Token di `.env` tidak pernah terbaca/tercetak oleh AI maupun masuk ke Git.
