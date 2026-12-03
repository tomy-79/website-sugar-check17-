# Sugar Check! v32 — Folder Project Web Lengkap

Aplikasi web **Sugar Check!** berbasis `web-tahap revisi.zip` (UI/UX v13 web & HP dipertahankan, serta logika Scanner & Kamera Live 100% utuh) dengan seluruh pembaruan final:

1. **Dataset 200 Produk Tervalidasi × 34 Variabel:** Variasi kemasan Saset, Kaleng, Kardus, Botol Kaca, Botol Plastik, Kotak UHT, dan Pouch; audit nol `NaN`/nilai tidak valid; pembedaan eksplisit `0g` tawar alami vs `0g` pemanis buatan; peringatan takaran saji & saset; ilustrasi SVG bentuk kemasan bawaan (plus slot foto opsional `imageUrl`); serta filter cepat **Semua / Siap Minum / Saset**.
2. **Rekomendasi AI Scan & Gulu AI:** Rekomendasi dari kategori yang sama dengan gula di bawah produk yang di-scan (dan penjelasan aman tanpa memaksa ganti bila produk sudah ≤ 5g), filter kualitas foto (*Computer Vision* blur/kecerahan/rasio kemasan), anti-`0g` palsu untuk data kosong Open Food Facts, 4 skill utama Gulu AI, serta link rujukan resmi (Kemenkes RI / WHO / BPOM) khusus pada pertanyaan topik umum.
3. **Catatan Gula, Kalender & Profil:** Form Daftar Baru (Nama, Username, Email, Password, Tanggal/Bulan/Tahun Lahir + deteksi usia otomatis + Sign In Google), Form Login ringkas (Username, Password + Sign In Google), kategori usia **Remaja (13–20)**, **Dewasa (21–49 / 30–40)**, **Lansia (50+)**, dan **Kalender Riwayat Gula Harian** interaktif.
4. **Katalog Sumber Valid, Notifikasi & Logo Baru:** Daftar sumber resmi aktif, keterangan risiko penyakit akibat kelebihan gula pada banner & modal overlimit, melodi alarm Web Audio API berulang yang berhenti saat klik **"Saya Sudah Minum Air Putih (Hentikan Alarm)"**, serta logo SVG Sugar Check! dan avatar SVG Gulu AI terbaru.

## Cara Menjalankan & Deploy ke Link Web HTTPS
1. **Lokal (VS Code):** Ekstrak `sugar-check-vscode-v32.zip`, buka folder `sugar-check-vscode-v32`, lalu jalankan **Live Server** (`http://localhost:5500/index.html`).
2. **GitHub Pages (HTTPS untuk Laptop & HP):** Upload seluruh isi di dalam folder `sugar-check-vscode-v32` (`index.html`, `style.css`, `data.js`, `app.js`, `README.md`, dan folder `assets/`) langsung ke *root* branch `main` repository GitHub Pages, lalu aktifkan **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)**.


## Pembaruan v32 (Live-First Open Food Facts & Informasi Produk Lengkap)
- Prioritas **Live-First** ke Open Food Facts saat online dengan perhitungan presisi 1 desimal dari data per 100 ml, dan *fallback* otomatis ke katalog lokal 200 produk saat offline.
- Kartu **Informasi Produk** lengkap di Gulu AI: Merek & Varian, Ukuran & Kemasan, Produsen, Komposisi, Informasi Gizi per 100 ml, serta tautan aktif ke Open Food Facts.
- 4 bagian analisis terstruktur (Status, Dampak Harian, Bedah Komposisi & Takaran Saji dengan deteksi posisi gula, serta 5 Rekomendasi Lebih Rendah Gula).
- Sinkronisasi `manufacturer` dan `ingredients` pada 200 produk lokal di `data.js`.


## Pembaruan v32 (Kontrol & Analisis Takaran Gula Harian)
- Blok **1. Kelompok Usia** menampilkan badge aktif yang mewakili pengguna + tombol *Ubah* serta deskripsi anjuran gula dasar sesuai usia.
- Blok **2. Aktivitas Harian** dan **3. Tujuan Kontrol Gula** menggunakan kontrol *Filter* interaktif dengan deskripsi analisis yang saling berkaitan (1 → 2 → 3) hingga **Ringkasan Keterkaitan**.
- Tombol **Filter** pada **2. Aktivitas Harian** dan **3. Tujuan Kontrol Gula** kini dapat diklik untuk membuka/menutup pilihan filter interaktif dan memperbarui analisis serta target gula harian secara langsung.
- Perbaikan definisi fungsi `selectQuizOption` agar pilihan pada **2. Aktivitas Harian** dan **3. Tujuan Kontrol Gula** dapat diklik/diubah dan langsung memperbarui target gula harian, meteran, serta ringkasan analisis.


## Pembaruan v32 (Komparasi Nutrisi Interaktif & Catatan Hari Ini)
- Tombol **Edit Pilihan** pada panel **Komparasi Nutrisi** untuk menambah, menghapus, atau menukar produk yang sedang dibandingkan langsung dari dalam panel.
- Tombol **Bandingkan Catatan Hari Ini** (di panel Komparasi Nutrisi, sidebar Produk, dan halaman Catatan Gula) untuk langsung membandingkan minuman yang tercatat pada **Catatan Gula — Hari Ini** beserta total akumulasi dan selisih gulanya.
