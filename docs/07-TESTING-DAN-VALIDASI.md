# 07 — Pengujian Otomatis & Validasi (`pytest` + `respx`)

> **Catatan Pemula:** Testing otomatis memastikan script sync kita bekerja benar (tidak menggandakan data, tidak membocorkan token saat error, dan patuh aturan pagination INAPROC) hanya dengan 1 perintah: `pytest`.

---

## Skenario Uji Wajib (Minimum 6 Test)

### 1. `tests/test_client_pagination.py`
- **Cursor-Based Pagination 2 Halaman:** Memastikan `respx` mensimulasikan halaman 1 (`meta.has_more=true`, `meta.cursor="c2"`) dan halaman 2 (`meta.has_more=false`), serta memverifikasi client mengirim query `kode_klpd`, `tahun`, `limit`, dan `cursor=c2`.
- **Validasi Parameter Wajib:** Memastikan client menolak jika `kode_klpd` atau `tahun` kosong sebelum mengirim request HTTP.
- **Penanganan `429 RATE_LIMIT_EXCEEDED`:** Simulasi HTTP `429` dengan header `Retry-After` lalu `200` pada percobaan berikutnya.

### 2. `tests/test_storage_upsert.py`
- **Anti-Duplikat (*Idempotent Upsert*):** Menjalankan penyimpanan 2 kali untuk data yang sama → jumlah baris di `inaproc.sqlite` tetap sama; jika `pagu` berubah → baris ter-update.
- **Regenerasi `CATALOG.md` & Sanitasi CSV:** Memastikan `data/CATALOG.md` terbentuk dan nilai CSV diawali `=`, `+`, `-`, `@` diberi prefix `'`.

### 3. `tests/test_security_masking.py`
- **Penanganan `401 TOKEN_EXPIRED` & *Log Masking*:** Simulasi HTTP `401` dengan payload error resmi INAPROC (`error.code="TOKEN_EXPIRED"`, `error.request_id="req_test_401"`). Memastikan sync berhenti tanpa retry, `request_id` tercatat, dan nilai token **tidak muncul** di pesan error maupun file log.

---

## Cara Menjalankan Pengujian & Cek Kerapian Kode

```bash
pytest -v
ruff check src tests
```
