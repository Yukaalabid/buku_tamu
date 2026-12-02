# Lembar Kerja & Jawaban Checkpoint Dosen (Minggu 9 - 12)

Berkas ini berisi catatan lembar kerja mingguan serta jawaban pertanyaan checkpoint dosen untuk mempermudah demonstrasi saat praktikum.

---

## Minggu 9: Membangun Form Buku Tamu
- **Berkas yang diubah**: `index.php`, `style.css`, `README.md`
- **Tujuan perubahan**: Membuat tiga kolom form berlabel (`nama`, `email`, `pesan`) dengan tujuan `action="proses.php"` dan `method="post"` serta tampilan responsif.
- **Jawaban Checkpoint**:
  1. **Mengapa `name` diperlukan meskipun kotak input sudah terlihat?**
     Tampilan kotak input hanya menampilkan elemen visual di browser, sedangkan atribut `name` menentukan kunci pengiriman data ke server (`$_POST`). Tanpa `name`, nilai input tidak akan dikirim saat tombol Kirim ditekan.
  2. **Mengapa `for` pada label harus cocok dengan `id` pada input?**
     Agar saat pengguna mengklik teks label, fokus kursor otomatis berpindah ke kotak input yang bersangkutan dan membantu aksesibilitas layar.

---

## Minggu 10: Menjalankan PHP dan Penerima
- **Berkas yang diubah**: `latihan.php`, `proses.php`, `cek-lingkungan.php`, `README.md`
- **Tujuan perubahan**: Membuktikan server Apache menjalankan PHP (`latihan.php`), memeriksa ketersediaan ekstensi `mbstring`, dan menyediakan halaman tujuan `proses.php`.
- **Jawaban Checkpoint**:
  1. **Siapa yang menjalankan PHP dan mengapa menaruh file di `htdocs` saja belum cukup?**
     Kode PHP dijalankan oleh server (Apache + PHP di XAMPP). Menaruh file di `htdocs` belum cukup jika Apache belum aktif atau jika file dibuka lewat `file:///` (File Explorer), karena PHP hanya diproses jika diminta melalui protokol HTTP (`http://localhost/...`).
  2. **Apa perbedaan kode di editor dengan View Page Source di browser?**
     Kode di editor memuat sintaks PHP (`<?php ... ?>`), sedangkan di View Page Source browser hanya terlihat hasil keluaran berupa HTML murni setelah dieksekusi oleh server.
  3. **Mengapa `proses.php` sementara belum menampilkan isian pengguna?**
     Karena pada Minggu 10 `proses.php` baru berisi HTML statis untuk membuktikan alamat tujuan form dapat dibuka, belum berisi kode pembacaan `$_POST`.

---

## Minggu 11: Membaca dan Menampilkan Kiriman POST
- **Berkas yang diubah**: `proses.php`, `README.md`
- **Tujuan perubahan**: Membaca tiga input dari `$_POST`, memeriksa metode POST dan tipe data string, merapikan spasi tepi (`trim`), dan menampilkan output dengan `htmlspecialchars`.
- **Jawaban Checkpoint**:
  1. **Mengapa `id` bukan kunci kiriman?**
     `id` hanya digunakan di sisi klien (browser) untuk label, CSS, dan DOM, sedangkan protokol HTTP menggunakan atribut `name` sebagai kunci data formulir.
  2. **Apa fungsi `?? ""` jika kolom tidak dikirim?**
     Memberikan nilai default berupa string kosong `""` jika kunci tidak ditemukan di dalam `$_POST`, sehingga tidak menimbulkan warning *Undefined array key*.
  3. **Apa perbedaan `trim` dan `htmlspecialchars`, dan mengapa `trim` tidak menggantikan encoding?**
     `trim` hanya membuang spasi di awal dan akhir teks, sedangkan `htmlspecialchars` mengubah karakter khusus HTML (`<`, `>`, `"`, `'`, `&`) menjadi entitas teks aman agar tag seperti `<b>Halo</b>` tampil sebagai teks biasa dan tidak dieksekusi sebagai kode HTML/script oleh browser.

---

## Minggu 12: Validasi Server, Uji Batas, dan Demonstrasi
- **Berkas yang diubah**: `proses.php`, `data-uji.php`, `README.md`
- **Tujuan perubahan**: Menambahkan aturan validasi wajib isi, batas panjang karakter (`mb_strlen`), dan format email (`filter_var`) di sisi server, serta membagi tampilan menjadi cabang gagal (HTTP 422) dan sukses (HTTP 200).
- **Jawaban Checkpoint**:
  1. **Jelaskan keputusan server ketika menerima nama berisi 3 spasi!**
     Saat input `"   "` diterima, fungsi `$nama = trim($nama);` menghapus seluruh spasi tepi sehingga `$nama` menjadi `""` (string kosong). Pemeriksaan `if ($nama === "" || ...)` bernilai `true`, sehingga pesan kesalahan ditambahkan ke `$errors`, status respons diubah menjadi `422`, dan halaman menampilkan daftar kesalahan.
  2. **Mengapa pengujian server memerlukan `novalidate` sementara pada form?**
     Karena atribut HTML `required` dan `type="email"` menahan data yang salah di sisi browser sebelum dikirim ke server. `novalidate` dipasang sementara agar data tidak valid dapat dikirim ke `proses.php` untuk membuktikan bahwa validasi PHP di server benar-benar berfungsi.
