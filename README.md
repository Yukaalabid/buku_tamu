# Buku Tamu Kampus

## Identitas
- **Nama**: Muhammad Yuka al Abid
- **NIM**: A12.2025.07401
- **Tema**: Buku Tamu Kampus

## Tujuan dan Batas Aplikasi
Aplikasi web sederhana untuk menerima tiga input pengguna (Nama, Email, dan Pesan) melalui metode HTTP POST, memvalidasi kelayakan data di sisi server menggunakan PHP, serta menampilkan kembali respons yang telah di-encode dengan aman. Aplikasi ini belum menyimpan data secara permanen ke database dan belum memiliki layanan pengiriman email nyata.

## Cara Menjalankan
- **Kebutuhan**: XAMPP dengan Apache, PHP 8.x, dan ekstensi `mbstring` aktif.
- **Lokasi Folder**: `C:\xampp\htdocs\buku-tamu`
- **URL Utama**: `http://localhost/buku-tamu/index.php`

## Daftar Berkas dan Aturan Input
- `index.php`: Halaman formulir utama buku tamu.
- `style.css`: Penataan tampilan responsif dan indikator fokus.
- `proses.php`: Pemroses data POST, validasi server, dan penampil respons.
- `latihan.php`: Berkas latihan dasar variabel dan kondisi PHP (Minggu 10).
- `cek-lingkungan.php`: Alat bantu pemeriksa versi PHP dan ekstensi `mbstring`.
- `data-uji.php`: Alat bantu pembuat teks batas karakter (80/81, 120/121, 500/501).

**Aturan Validasi Input (setelah `trim`):**
1. **Nama**: Wajib diisi, teks, maksimal 80 karakter.
2. **Email**: Wajib diisi, format email valid (`FILTER_VALIDATE_EMAIL`), maksimal 120 karakter.
3. **Pesan**: Wajib diisi, teks, maksimal 500 karakter.