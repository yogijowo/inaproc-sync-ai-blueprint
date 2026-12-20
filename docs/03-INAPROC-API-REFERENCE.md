# 03 — Referensi Resmi API INAPROC v1 (Sesuai `data.inaproc.id/docs`)

> **Catatan Pemula:** Dokumen ini adalah "buku kamus resmi" dari portal dokumentasi pemerintah (**INAPROC API Gateway** di `https://data.inaproc.id/docs/dokumentasi` dan `https://data.inaproc.id/docs/spesifikasi-api`). AI **WAJIB** menggunakan alamat endpoint, parameter, dan cara pagination di dokumen ini agar tidak salah tebak.

---

## 1. Base URL & Alur Mendapatkan Token Resmi

| Lingkungan | Base URL | Keterangan |
| :--- | :--- | :--- |
| **Production** | `https://data.inaproc.id` | Server data resmi instansi pemerintah (prefix endpoint `/api/v1/...`). |
| **Staging** | `https://data.eproc.dev` | Server uji coba resmi (jika tersedia akses staging). |
| **Mock (Sesi Ngulik Bareng)** | Lokal (`database/fixtures/`) | Simulasi offline di laptop agar peserta bisa praktik aman tanpa token asli. |

### Cara Resmi Mendapatkan Token (`https://data.inaproc.id/portal`)
1. Akun terdaftar & terverifikasi di Manajemen Akun Terpusat SPSE / Inaproc (`https://akun.inaproc.id`).
2. Instansi (KLPD) mengajukan peran **API Integrator** ke **LKPP**.
3. Login ke Developer Portal di `https://data.inaproc.id/portal` → buka menu **Token** → buat token dengan mengisi deskripsi, spesifikasi teknis, dan **daftar IP Publik server** yang diizinkan (*IP Whitelisting*).

---

## 2. Autentikasi Header

Setiap request ke server API INAPROC wajib menyertakan header berikut:
- **Metode Bearer Token (Default / JWT / Opaque Token):**
  ```http
  Authorization: Bearer <INAPROC_API_TOKEN>
  Accept: application/json
  Content-Type: application/json
  ```
- **Metode API Key (untuk endpoint yang mendukung API Key):**
  ```http
  X-API-Key: <INAPROC_API_TOKEN>
  Accept: application/json
  ```

---

## 3. Parameter Wajib & *Cursor-Based Pagination*

### A. Parameter Query Wajib
Sebagian besar endpoint data INAPROC mengelola ratusan entitas KLPD di Indonesia, sehingga request wajib menyertakan:
- `kode_klpd` (**WAJIB**) — Kode unik instansi KLPD (contoh: `D123`).
- `tahun` (**WAJIB**) — Tahun anggaran format `YYYY` (contoh: `2026`).
*(Request tanpa parameter wajib akan ditolak dengan `400 Bad Request`.)*

### B. *Cursor-Based Pagination* (BUKAN `page=1, 2, 3`!)
INAPROC API Gateway menggunakan **Cursor Pagination** agar data tetap konsisten saat ribuan baris ditarik:
- Query parameter: `limit` (default `10`, **maksimal `100`** per request) dan `cursor` (dikosongkan pada request pertama).
- Contoh request pertama:
  ```http
  GET /api/v1/rup/paket-penyedia-terumumkan?kode_klpd=D123&tahun=2026&limit=50
  ```
- Struktur Response Standar:
  ```json
  {
    "success": true,
    "message": "OK",
    "data": [ ... ],
    "meta": {
      "cursor": "eyJpZCI6InBrZy0yMDI2LTA1MCJ9",
      "has_more": true,
      "limit": 50
    }
  }
  ```
- **Aturan Loop Sync:** Selama `meta.has_more === true` dan `meta.cursor` tidak kosong, lakukan request berikutnya dengan menambahkan `&cursor=<meta.cursor>` hingga `meta.has_more === false`.

---

## 4. Rate Limit Headers & Format Error Resmi

### Header Rate Limit yang Wajib Dipantau
- `X-RateLimit-Limit` — Kuota maksimal request per jendela waktu.
- `X-RateLimit-Remaining` — Sisa kuota request yang masih tersedia.
- `X-RateLimit-Reset` — Waktu reset kuota (Unix timestamp).
- `Retry-After` — Jumlah detik harus menunggu saat terkena `429 Too Many Requests`.

### Format Error Response Resmi
```json
{
  "error": {
    "code": "TOKEN_EXPIRED",
    "message": "JWT token has expired. Please obtain a new token.",
    "details": {},
    "request_id": "req_abc123",
    "timestamp": "2026-12-20T10:30:00Z"
  }
}
```
- **400 (`VALIDATION_ERROR` / `INVALID_REQUEST`)**: Periksa parameter `kode_klpd`, `tahun`, atau `limit` (jangan di-retry).
- **401 (`UNAUTHORIZED` / `TOKEN_EXPIRED` / `TOKEN_INVALID`)**: Token tidak valid atau kedaluwarsa (hentikan sync segera, jangan retry, wajib sensor token di log, simpan `request_id`).
- **403 (`FORBIDDEN` / `INSUFFICIENT_PERMISSIONS`)**: IP server belum di-whitelist atau peran tidak punya izin (hentikan sync).
- **429 (`RATE_LIMIT_EXCEEDED`)**: Tunggu sesuai header `Retry-After` lalu lanjutkan dengan *exponential backoff + jitter*.
- **500 / 502 / 503 / 504**: Gangguan sementara server upstream → lakukan *retry* dengan *exponential backoff*.

---

## 5. Daftar Lengkap 75 Endpoint Resmi `/api/v1/...`

Seluruh endpoint di bawah ini dipetakan ke dalam **Endpoint Registry (`src/inaproc/endpoints.py`)** agar script sync siap menarik modul mana pun dengan rapi dan aman.

### Modul 1: Master Data (1 Endpoint)
| Key Registry | Method | Path Resmi | Keterangan |
| :--- | :---: | :--- | :--- |
| `master.program` | `GET` | `/api/v1/master/program` | Daftar master program pengadaan |

### Modul 2: RUP — Rencana Umum Pengadaan (10 Endpoint)
| Key Registry | Method | Path Resmi | Keterangan |
| :--- | :---: | :--- | :--- |
| `rup.paket_penyedia_terumumkan` | `GET` | `/api/v1/rup/paket-penyedia-terumumkan` | Paket penyedia yang sudah terumumkan *(Default Latihan)* |
| `rup.paket_swakelola_terumumkan` | `GET` | `/api/v1/rup/paket-swakelola-terumumkan` | Paket swakelola yang sudah terumumkan |
| `rup.paket_penyedia` | `GET` | `/api/v1/rup/paket-penyedia` | Seluruh paket penyedia RUP |
| `rup.paket_swakelola` | `GET` | `/api/v1/rup/paket-swakelola` | Seluruh paket swakelola RUP |
| `rup.paket_anggaran_penyedia` | `GET` | `/api/v1/rup/paket-anggaran-penyedia` | Rincian anggaran paket penyedia |
| `rup.paket_anggaran_swakelola` | `GET` | `/api/v1/rup/paket-anggaran-swakelola` | Rincian anggaran paket swakelola |
| `rup.program` | `GET` | `/api/v1/rup/program` | Data program RUP |
| `rup.program_master` | `GET` | `/api/v1/rup/program-master` | Data referensi program RUP |
| `rup.master_satker` | `GET` | `/api/v1/rup/master-satker` | Master Satuan Kerja (Satker) |
| `rup.history_kaji_ulang` | `GET` | `/api/v1/rup/history-kaji-ulang` | Riwayat kaji ulang RUP |

### Modul 3: Tender & Non-Tender (16 Endpoint)
| Key Registry | Method | Path Resmi |
| :--- | :---: | :--- |
| `tender.pengumuman` | `GET` | `/api/v1/tender/pengumuman` |
| `tender.jadwal_tahapan_tender` | `GET` | `/api/v1/tender/jadwal-tahapan-tender` |
| `tender.peserta_tender` | `GET` | `/api/v1/tender/peserta-tender` |
| `tender.tender_selesai` | `GET` | `/api/v1/tender/tender-selesai` |
| `tender.tender_selesai_nilai` | `GET` | `/api/v1/tender/tender-selesai-nilai` |
| `tender.tender_ekontrak` | `GET` | `/api/v1/tender/tender-ekontrak` |
| `tender.tender_ekontrak_kontrak` | `GET` | `/api/v1/tender/tender-ekontrak-kontrak` |
| `tender.non_tender_pengumuman` | `GET` | `/api/v1/tender/non-tender-pengumuman` |
| `tender.jadwal_tahapan_non_tender` | `GET` | `/api/v1/tender/jadwal-tahapan-non-tender` |
| `tender.non_tender_selesai` | `GET` | `/api/v1/tender/non-tender-selesai` |
| `tender.non_tender_ekontrak` | `GET` | `/api/v1/tender/non-tender-ekontrak` |
| `tender.non_tender_ekontrak_kontrak` | `GET` | `/api/v1/tender/non-tender-ekontrak-kontrak` |
| `tender.pencatatan_non_tender` | `GET` | `/api/v1/tender/pencatatan-non-tender` |
| `tender.pencatatan_non_tender_realisasi` | `GET` | `/api/v1/tender/pencatatan-non-tender-realisasi` |
| `tender.pencatatan_swakelola` | `GET` | `/api/v1/tender/pencatatan-swakelola` |
| `tender.pencatatan_swakelola_realisasi` | `GET` | `/api/v1/tender/pencatatan-swakelola-realisasi` |

### Modul 4: E-Katalog V6 (5 Endpoint)
| Key Registry | Method | Path Resmi |
| :--- | :---: | :--- |
| `ekatalog.paket_e_purchasing` | `GET` | `/api/v1/ekatalog/paket-e-purchasing` |
| `ekatalog.e_purchasing_by_produk` | `GET` | `/api/v1/ekatalog/e-purchasing-by-produk` |
| `ekatalog.list_kategori_produk` | `GET` | `/api/v1/ekatalog/list-kategori-produk` |
| `ekatalog.list_produk_penyedia` | `GET` | `/api/v1/ekatalog/list-produk-penyedia` |
| `ekatalog.penyedia_detail` | `GET` | `/api/v1/ekatalog/penyedia-detail` |

### Modul 5: E-Katalog Archive V5 (5 Endpoint)
| Key Registry | Method | Path Resmi |
| :--- | :---: | :--- |
| `ekatalog_archive.paket_e_purchasing` | `GET` | `/api/v1/ekatalog-archive/paket-e-purchasing` |
| `ekatalog_archive.instansi_satker` | `GET` | `/api/v1/ekatalog-archive/instansi-satker` |
| `ekatalog_archive.komoditas_detail` | `GET` | `/api/v1/ekatalog-archive/komoditas-detail` |
| `ekatalog_archive.penyedia_detail` | `GET` | `/api/v1/ekatalog-archive/penyedia-detail` |
| `ekatalog_archive.penyedia_distributor_detail` | `GET` | `/api/v1/ekatalog-archive/penyedia-distributor-detail` |

### Modul 6: Dashboard & Analytics (38 Endpoint)
| Sub-Modul | Daftar Path Resmi (`GET`) |
| :--- | :--- |
| **Afirmasi (2)** | `/api/v1/dashboard/afirmasi/summary`, `/api/v1/dashboard/afirmasi/table` |
| **Filter (4)** | `/api/v1/dashboard/filter/eselon`, `/api/v1/dashboard/filter/jenis`, `/api/v1/dashboard/filter/klpd`, `/api/v1/dashboard/filter/satker` |
| **ITKP (2)** | `/api/v1/dashboard/itkp/summary`, `/api/v1/dashboard/itkp/table` |
| **Last Update (1)** | `/api/v1/dashboard/last-update` |
| **Profil (3)** | `/api/v1/dashboard/profil/precomputed`, `/api/v1/dashboard/profil/summary`, `/api/v1/dashboard/profil/table` |
| **Realisasi RUP (8)** | `/api/v1/dashboard/realisasi-rup/filters/atensi`, `/api/v1/dashboard/realisasi-rup/filters/metode-pengadaan`, `/api/v1/dashboard/realisasi-rup/filters/status-rup`, `/api/v1/dashboard/realisasi-rup/filters/sumber-dana`, `/api/v1/dashboard/realisasi-rup/filters/tahapan-pengadaan`, `/api/v1/dashboard/realisasi-rup/search`, `/api/v1/dashboard/realisasi-rup/summary`, `/api/v1/dashboard/realisasi-rup/table` |
| **Realisasi (11)** | `/api/v1/dashboard/realisasi/detail/ekatalog`, `/api/v1/dashboard/realisasi/detail/jadwal`, `/api/v1/dashboard/realisasi/detail/paket`, `/api/v1/dashboard/realisasi/filters/metode-pengadaan`, `/api/v1/dashboard/realisasi/filters/status-paket`, `/api/v1/dashboard/realisasi/filters/sumber-dana`, `/api/v1/dashboard/realisasi/filters/sumber-transaksi`, `/api/v1/dashboard/realisasi/geo/penyedia`, `/api/v1/dashboard/realisasi/penyedia/per-sumber`, `/api/v1/dashboard/realisasi/summary`, `/api/v1/dashboard/realisasi/table` |
| **RUP Dashboard (7)** | `/api/v1/dashboard/rup/detail`, `/api/v1/dashboard/rup/filters/cara-pengadaan`, `/api/v1/dashboard/rup/filters/sumber-dana`, `/api/v1/dashboard/rup/kegiatan/summary`, `/api/v1/dashboard/rup/kegiatan/table`, `/api/v1/dashboard/rup/summary`, `/api/v1/dashboard/rup/table` |
