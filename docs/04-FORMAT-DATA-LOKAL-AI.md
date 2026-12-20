# 04 — Format Data Lokal 3-Lapis yang Ramah AI & Excel

> **Catatan Pemula:** Agar AI **tidak pernah salah hitung angka** dan peserta non-IT **tetap bisa membuka data di Excel**, setiap kali script sync selesai menarik data dari INAPROC, hasilnya otomatis disimpan dalam **3 format sekaligus** di folder `data/`.

---

## 1. Lapis 1 — Database 1 File (`data/inaproc.sqlite`)

SQLite adalah database ringan dalam 1 file tunggal (tidak perlu install XAMPP/MySQL). AI Agentic dapat menjalankan query SQL langsung ke file ini untuk menghitung total pagu, serapan, atau mencari anomali dengan **akurasi 100%**.

### Tabel Utama di `inaproc.sqlite`
1. **`rup_paket_penyedia`** (data dari `rup.paket_penyedia_terumumkan` / `rup.paket_penyedia`):
   - `endpoint_key`, `external_id`, `kode_klpd`, `tahun_anggaran`, `kode_rup`, `nama_paket`, `satuan_kerja`, `pagu` (INTEGER), `metode_pengadaan`, `jenis_pengadaan`, `status_paket`, `raw_json`, `raw_hash` (SHA-256), `synced_at`.
   - **Kunci Anti-Duplikat:** `UNIQUE(endpoint_key, external_id)`.
2. **`tender_pengumuman`** (data dari `tender.pengumuman` / `tender.tender_selesai`):
   - `endpoint_key`, `external_id`, `kode_klpd`, `tahun_anggaran`, `kode_tender`, `kode_rup`, `nama_paket`, `satuan_kerja`, `pagu` (INTEGER), `hps` (INTEGER), `nilai_kontrak` (INTEGER NULL), `status_tender`, `raw_json`, `raw_hash`, `synced_at`.
   - **Kunci Anti-Duplikat:** `UNIQUE(endpoint_key, external_id)`.
3. **`ekatalog_paket`** (data dari `ekatalog.paket_e_purchasing`):
   - `endpoint_key`, `external_id`, `kode_klpd`, `tahun_anggaran`, `no_paket`, `kode_rup`, `nama_paket`, `satuan_kerja`, `total_harga` (INTEGER), `status_paket`, `raw_json`, `raw_hash`, `synced_at`.
   - **Kunci Anti-Duplikat:** `UNIQUE(endpoint_key, external_id)`.
4. **`inaproc_records`** (tabel generik untuk 70+ endpoint lainnya):
   - `endpoint_key`, `external_id`, `kode_klpd`, `tahun`, `raw_json`, `raw_hash`, `synced_at` (`UNIQUE(endpoint_key, external_id)`).
5. **`sync_logs`** (riwayat sinkronisasi):
   - `id`, `endpoint_key`, `kode_klpd`, `tahun`, `mode`, `status`, `pages_fetched`, `total_fetched`, `total_inserted`, `total_updated`, `rate_limit_remaining`, `request_id`, `error_summary`, `started_at`, `finished_at`.

### Mekanisme *Idempotent Upsert*
- Setiap baris dihitung sidik jari `raw_hash = sha256(json_canonical)`.
- Jika `UNIQUE(endpoint_key, external_id)` belum ada → `INSERT`.
- Jika sudah ada dan `raw_hash` berbeda → `UPDATE`.
- Jika `raw_hash` sama → dilewati. Sync 10 kali pun data tidak pernah dobel!

---

## 2. Lapis 2 — File CSV Bersih (`data/csv/`)

Setiap kali sync selesai, script otomatis mengekspor tabel terkait ke:
`data/csv/<endpoint_key>_<kode_klpd>_<tahun>.csv`
- Menggunakan encoding `utf-8-sig` (agar langsung terbaca rapi di **Microsoft Excel** Windows/Mac tanpa huruf berantakan).
- **Wajib Sanitasi Anti *CSV Formula Injection***: nilai teks yang diawali `=`, `+`, `-`, `@`, `\t`, atau `\r` otomatis diawali tanda kutip tunggal `'`.

---

## 3. Lapis 3 — Peta Data Khusus AI (`data/CATALOG.md`)

Setiap selesai sync, script otomatis menulis ulang file `data/CATALOG.md` agar AI cukup membaca 1 file kecil ini untuk langsung paham isi seluruh data lokal:

```markdown
# Katalog Data Lokal INAPROC (Otomatis Diperbarui)
- Terakhir Di-sync: 2026-12-20 12:30:00 WIB
- Kode KLPD: D123 | Tahun: 2026 | Mode: mock

## Daftar Tabel Tersedia (`data/inaproc.sqlite`)
1. `rup_paket_penyedia` (15 baris) — Total Pagu: Rp 14.500.000.000
2. `tender_pengumuman` (6 baris) — Total Pagu: Rp 8.200.000.000
3. `ekatalog_paket` (6 baris) — Total Transaksi: Rp 3.150.000.000

## Contoh Query Cepat untuk AI
- Rekap per OPD: SELECT satuan_kerja, COUNT(*) AS jml, SUM(pagu) AS total_pagu FROM rup_paket_penyedia GROUP BY satuan_kerja;
```

---

## 4. Spesifikasi Mode Mock (`fixtures/`)

Agar sesi berjalan mulus tanpa token asli, folder `fixtures/` menyediakan data simulasi dengan format JSON resmi INAPROC (`{success, data, meta: {cursor, has_more, limit}}`) untuk 3 modul sekaligus:
1. **RUP Paket Penyedia (`rup_paket_penyedia_p1.json` & `_p2.json`)** — 15 paket di 4 OPD (dibagi 2 halaman cursor untuk menguji loop pagination!).
2. **Tender Pengumuman (`tender_pengumuman_p1.json`)** — 6 paket tender yang sebagian `kode_rup`-nya terhubung ke tabel RUP.
3. **E-Katalog E-Purchasing (`ekatalog_paket_p1.json`)** — 6 transaksi e-purchasing yang juga terhubung ke `kode_rup` sehingga peserta bisa langsung mendemokan **analisa perbandingan RUP vs Realisasi**!
