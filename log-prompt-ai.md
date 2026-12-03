# Dokumentasi Log Prompt AI — BIZORA

**Proyek:** Landing Page Toko Fashion/UMKM  
**Nama website:** BIZORA  
**Teknologi:** HTML, CSS, JavaScript  
**Tujuan:** Mendokumentasikan proses prompt engineering, evaluasi, dan perbaikan hasil AI.

> Catatan kejujuran dokumentasi: bagian di bawah adalah log prompt dan ringkasan hasil yang disusun sebagai dokumentasi proyek. Sesuaikan tanggal, salin hasil aktual, dan tambahkan tangkapan layar percakapan AI jika guru meminta bukti proses penggunaan AI.

---

## Prompt 1 — Menentukan konsep dan struktur website

**Prompt:**
> Bertindaklah sebagai web designer dan konsultan UMKM. Buat konsep landing page untuk toko fashion bernama BIZORA yang menjual berbagai jenis pakaian dan warna. Target pengunjung adalah orang yang mencari outfit untuk ulang tahun, kelulusan, dan momen spesial. Susun struktur halaman, tujuan setiap bagian, gaya bahasa, dan daftar konten wajib. Gunakan bahasa Indonesia yang komunikatif. Jangan membuat klaim bisnis nyata yang belum terbukti.

**Ringkasan hasil AI:**
- Konsep BIZORA sebagai usaha pakaian dan fashion dan pakaian sehari-hari.
- Bagian: Beranda, Produk, Tentang, Testimoni, Galeri, Kontak, dan Footer.
- Ajakan bertindak diarahkan ke bagian kontak.

**Evaluasi/perbaikan:**
Konsep sesuai tema UMKM. Informasi usaha, harga, lokasi, dan testimoni diberi penanda ilustratif agar tidak dianggap data pelanggan atau bisnis nyata.

## Prompt 2 — Membuat HTML semantik

**Prompt:**
> Buat file index.html untuk landing page BIZORA berdasarkan struktur berikut: hero berisi nama usaha dan slogan, minimal enam jenis pakaian dengan variasi warna beserta harga, keunggulan, profil usaha, minimal tiga testimoni, galeri produk, formulir kontak, dan footer hak cipta. Gunakan elemen HTML semantik seperti header, nav, main, section, article, form, dan footer. Pastikan setiap gambar memiliki alt text, setiap input memiliki label, dan navigasi menggunakan anchor yang sesuai. Hubungkan CSS eksternal di css/style.css dan JavaScript eksternal di js/script.js.

**Ringkasan hasil AI:**
HTML dibagi menjadi bagian-bagian semantik dan setiap section memiliki ID agar dapat dituju oleh navigasi.

**Evaluasi/perbaikan:**
Periksa kecocokan ID dengan href navigasi. Pastikan form mempunyai label, tombol memiliki tipe yang benar, dan tidak ada elemen utama yang hanya berupa div tanpa alasan.

## Prompt 3 — Mendesain CSS responsif

**Prompt:**
> Buat CSS eksternal untuk website BIZORA dengan gaya modern, minimalis, hangat, dan profesional. Gunakan warna hijau gelap, krem, putih, dan aksen emas lembut. Gunakan kombinasi font sans-serif untuk teks dan serif untuk judul. Buat hierarki visual yang jelas, ruang kosong seimbang, kartu produk, galeri, dan formulir. Terapkan pendekatan mobile-first atau media query agar layout nyaman di desktop dan ponsel. Sertakan focus state yang terlihat dan dukungan prefers-reduced-motion.

**Ringkasan hasil AI:**
CSS menggunakan variabel warna, grid untuk layout, tipografi konsisten, hover sederhana, serta media query untuk layar kecil.

**Evaluasi/perbaikan:**
Uji pada lebar layar kecil. Jika kolom terlalu sempit, ubah grid menjadi satu kolom dan sesuaikan ukuran gambar serta jarak antarbagian.

## Prompt 4 — Menambahkan JavaScript

**Prompt:**
> Buat JavaScript sederhana untuk website BIZORA. Tambahkan fungsi menu navigasi mobile yang dapat dibuka dan ditutup, memperbarui aria-expanded, menutup menu setelah tautan dipilih, memperbarui tahun copyright otomatis, dan memvalidasi formulir kontak di browser. Setelah validasi berhasil, tampilkan pesan status yang jelas. Jangan mengirim data ke server dan jangan berpura-pura bahwa pesan benar-benar terkirim.

**Ringkasan hasil AI:**
JavaScript mengatur menu mobile, tahun footer, validasi formulir, dan pesan status setelah formulir valid.

**Evaluasi/perbaikan:**
Pesan sukses harus menjelaskan bahwa ini masih formulir demo. Untuk penggunaan nyata diperlukan backend atau layanan formulir.

## Prompt 5 — Audit dan pengujian akhir

**Prompt:**
> Audit kode HTML, CSS, dan JavaScript landing page BIZORA berdasarkan kriteria: desain/UI-UX, responsivitas, navigasi, kelengkapan konten UMKM, fungsi tombol dan formulir, aksesibilitas, kerapian struktur folder, serta kesiapan GitHub Pages. Berikan daftar masalah yang mungkin muncul dan langkah perbaikannya. Jangan menyatakan website sudah diuji pada browser atau sudah dipublikasikan jika hal tersebut belum dilakukan.

**Ringkasan hasil AI:**
Daftar pemeriksaan mencakup link anchor, menu mobile, validasi form, alt gambar, label input, kontras, tampilan ponsel, dan pengaturan GitHub Pages.

**Evaluasi/perbaikan:**
Pemeriksaan kode tidak menggantikan uji manual. Website perlu dibuka di beberapa ukuran layar dan minimal dua browser. Setelah upload, periksa URL publik secara langsung.

---

## Refleksi penggunaan AI

AI membantu menyusun ide, kerangka HTML, gaya CSS, dan interaksi JavaScript. Hasil AI tetap perlu diperiksa: tautan harus diuji, informasi ilustratif harus diberi keterangan, formulir demo tidak boleh diklaim mengirim pesan, dan tampilan perlu diuji pada perangkat nyata. Perbaikan akhir dilakukan dengan menyesuaikan struktur, konten, aksesibilitas, serta kesiapan publikasi.


## Catatan revisi katalog
Katalog diperbarui dari produk hampers menjadi enam kategori pakaian: kaos, kemeja, hoodie, blouse, celana jeans, dan jaket. Ditambahkan filter kategori dan penanda warna. Harga serta warna tetap contoh dan perlu disesuaikan dengan katalog/stok asli.
