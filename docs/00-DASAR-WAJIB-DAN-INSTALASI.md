# 00 — Dasar Wajib & Panduan Instalasi (Ramah Pemula / Non-IT)

Sebelum menyuruh AI menarik dan menganalisa data INAPROC, Anda **tidak harus bisa coding**, tetapi Anda **wajib paham 5 konsep dasar** di bawah ini agar tahu apa yang dikerjakan AI dan bagaimana menjaga keamanan data instansi.

---

## Bagian A: 5 Dasar Wajib Sebelum Mengajak AI Sync & Analisa Data

### 1. API & JSON (Pelayan Pengantar Paket Data)
- Daripada mengklik website Inaproc satu per satu lalu menyalin ke Excel, sistem resmi menyediakan **API** (*Application Programming Interface*) — ibarat pelayan khusus yang mengantar data langsung ke script kita dalam format teks terstruktur bernama **JSON**.

### 2. Token & `.env` (Kartu Akses VIP & Brankas Rahasia)
- Untuk mengambil data resmi instansi di `data.inaproc.id`, kita butuh **Token** (seperti kartu akses VIP).
- Token ini disimpan di file **`.env`** (*brankas rahasia* di laptop Anda).
- **Aturan Emas:** **AI sendiri dilarang mengintip file `.env`**, dan file `.env` dilarang keras di-upload ke GitHub. Hanya script sinkronisasi Python yang boleh membaca `.env` saat Anda memerintahkan sync.

### 3. SQLite & CSV (Buku Kas Digital + File Excel)
- Untuk proyek ini, Anda **tidak perlu repot install server database berat** (seperti MySQL/XAMPP).
- Data hasil sync cukup disimpan dalam **1 file SQLite (`data/inaproc.sqlite`)** yang ringan, sekaligus otomatis diekspor ke **file CSV (`data/csv/*.csv`)** supaya bisa langsung Anda buka di **Microsoft Excel**.

### 4. Kenapa AI Butuh Query SQL / Python? (Anti-Halusinasi Angka!)
- AI seperti Gemini/ChatGPT sangat pintar membaca teks, **tetapi lemah jika disuruh menghitung manual ribuan baris angka dari teks JSON** (sering salah jumlah atau halusinasi angka!).
- Dengan menyimpan data ke **SQLite**, saat Anda bertanya *"Berapa total pagu per OPD?"*, AI tidak menebak — AI menjalankan **query SQL / script Python** ke `inaproc.sqlite`. Hasil hitungannya **100% akurat**.

### 5. Git & `.gitignore` (Mesin Waktu & Daftar File Terlarang)
- **Git** adalah tombol *Undo* super untuk kode program.
- **`.gitignore`** adalah daftar file rahasia (`.env` dan folder `data/`) agar tidak pernah ikut ter-upload ke GitHub publik.

---

## Bagian B: Daftar Alat yang Wajib Terinstall (Sangat Ringan!)

Cukup **2 alat utama** di komputer Anda:

| Alat | Fungsi Sederhana | Syarat Minimum |
| :--- | :--- | :--- |
| **Python** | Mesin utama untuk menjalankan script sync & analisa data | Versi **3.10** atau lebih baru (termasuk `pip`) |
| **Git** | Alat untuk `clone` blueprint ini & menjaga riwayat kode | Versi 2.x |

### Cara Cek Cepat di Terminal
AI Agentic (Antigravity) akan mengecek otomatis, atau Anda bisa cek sendiri:
```bash
python3 --version   # (di Windows kadang cukup: python --version)
pip --version
git --version
```

---

## Bagian C: Panduan Instalasi Ramah Pemula

### Untuk Pengguna Windows
1. **Install Python 3.10+ (misal Python 3.12):**
   - Unduh dari situs resmi `python.org/downloads`.
   - **PENTING:** Saat membuka installer, **WAJIB centang kotak `"Add python.exe to PATH"`** di bagian paling bawah sebelum klik *Install Now*!
2. **Install Git:**
   - Unduh dari `git-scm.com/download/win`, lalu klik *Next → Next → Install* (pakai pengaturan standar).
3. Tutup lalu buka kembali terminal / Aplikasi AI Desktop Anda, lalu cek ulang dengan `python --version` dan `git --version`.

### Untuk Pengguna macOS
1. **Install Python & Git lewat Homebrew (atau installer resmi):**
   ```bash
   # Cek apakah Homebrew sudah ada; jika belum pasang dari brew.sh
   brew install python git
   ```
   *(Alternatif tanpa Homebrew: unduh installer `.pkg` langsung dari `python.org/downloads/macos`.)*
2. Cek ulang di Terminal:
   ```bash
   python3 --version
   git --version
   ```

---

## Bagian D: Di Mana Token INAPROC Disimpan & Cara Mengisinya?
- Token INAPROC **disimpan di file `.env`** di folder utama proyek (sejajar `README.md`).
- Saat latihan awal, Anda **belum butuh token** karena mode default-nya `INAPROC_MODE=mock`.
- Jika nanti sudah punya Token Resmi dari `https://data.inaproc.id/portal`:
  1. Buka file `.env` secara manual memakai **Notepad** (Windows) atau **TextEdit** (Mac).
  2. Tempel token di baris `INAPROC_API_TOKEN=`, ubah `INAPROC_MODE=live`, lalu simpan.
  3. **Jangan pernah menempel token di kolom chat AI!**

---

## Bagian E: Membuat Ruang Kerja Terisolasi (`venv`) — Opsional tapi Sangat Disarankan
AI akan otomatis membuatkan **Virtual Environment (`.venv`)** — ibarat "kotak khusus" agar library Python proyek ini tidak bentrok dengan proyek lain di laptop Anda.
