# 06 — Kumpulan Prompt Siap Pakai (Sync & Analisa Data INAPROC)

> **Catatan Pemula:** Setelah data berhasil di-sync ke `data/`, Anda tinggal "mengobrol" dengan AI menggunakan prompt-prompt di bawah ini. Ingat: AI akan membaca `data/CATALOG.md` lalu menjalankan query SQL/Python ke `data/inaproc.sqlite` supaya angkanya **100% akurat**.

---

## Kategori 1: Perintah Sync Data (Jika Diperintah)

* **Sync 1 modul (RUP Penyedia):**
  > *"Tolong sync data `rup.paket_penyedia_terumumkan` untuk `kode_klpd` D123 tahun 2026 ke lokal."*
* **Sync lengkap (RUP + Tender + E-Katalog) sekaligus:**
  > *"Tolong sync data RUP (`rup.paket_penyedia_terumumkan`), Tender (`tender.pengumuman`), dan E-Katalog (`ekatalog.paket_e_purchasing`) untuk tahun 2026, lalu tunjukkan ringkasan isi `data/CATALOG.md`."*
* **Cek riwayat sync:**
  > *"Cek tabel `sync_logs` di `data/inaproc.sqlite` — kapan terakhir kali sync berhasil dan berapa data yang masuk?"*

---

## Kategori 2: Analisa Ringkasan & Sebaran Pagu

* **Top 5 OPD dengan pagu terbesar:**
  > *"Berdasarkan `data/inaproc.sqlite`, hitung jumlah paket dan total pagu per `satuan_kerja` di tabel RUP. Urutkan dari pagu terbesar, tampilkan Top 5 beserta persentasenya terhadap total pagu."*
* **Rekap per metode pengadaan:**
  > *"Kelompokkan paket RUP berdasarkan `metode_pengadaan` dan `jenis_pengadaan`, hitung jumlah paket dan total pagunya."*

---

## Kategori 3: Perbandingan RUP vs Realisasi (Tender & E-Katalog)

* **Cek serapan per OPD:**
  > *"Bandingkan total pagu RUP dengan total nilai realisasi di tabel `tender_pengumuman` dan `ekatalog_paket` (cocokkan lewat `kode_rup` atau `satuan_kerja`). OPD mana yang persentase serapannya paling tinggi dan paling rendah?"*
* **Paket RUP besar yang belum ada realisasinya:**
  > *"Cari paket RUP dengan pagu di atas 200 juta yang `kode_rup`-nya belum muncul di tabel Tender maupun E-Katalog."*

---

## Kategori 4: Deteksi Anomali & Pengawasan

* **Deteksi potensi pemecahan paket / nama mirip:**
  > *"Periksa tabel `rup_paket_penyedia`, apakah ada paket-paket dengan `satuan_kerja` yang sama, `metode_pengadaan` Pengadaan Langsung, dan nama paket yang mirip atau berulang?"*
* **Cek efisiensi Tender (Pagu vs Nilai Kontrak/HPS):**
  > *"Dari tabel `tender_pengumuman`, hitung selisih antara Pagu, HPS, dan Nilai Kontrak untuk melihat efisiensi anggaran."*

---

## Kategori 5: Buat Grafik & Laporan Pimpinan

* **Buat grafik batang & simpan PNG:**
  > *"Buatkan grafik batang horizontal Top 5 Satuan Kerja dengan pagu terbesar dari `data/inaproc.sqlite` menggunakan `matplotlib`, beri label nilai dalam Miliar Rupiah yang rapi, dan simpan ke `output/grafik_pagu_opd.png`."*
* **Buat ringkasan eksekutif 1 halaman:**
  > *"Susun laporan ringkasan eksekutif pengadaan tahun 2026 dalam file `output/laporan_ringkas_2026.md` berdasarkan hasil query SQL dari `data/inaproc.sqlite` (sertakan tabel rekap, temuan utama, dan saran tindak lanjut)."*
