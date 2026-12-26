# Kebijakan Privasi — Kasir & Billing Billiard

Berlaku sejak: 26 Desember 2026

Kebijakan ini menjelaskan data yang dipakai aplikasi **Kasir & Billing Billiard** ("Kasir Billiard") buatan **TenggaraDev**, Mataram, Indonesia.

## Ringkasnya

- Data usaha Anda disimpan di perangkat Anda sendiri.
- Data hanya dikirim ke internet bila Anda memakai fitur **Laporan Web**. Fitur ini opsional dan tidak aktif dengan sendirinya.
- Kami tidak menjual data Anda, tidak menampilkan iklan, dan tidak memakai pelacak.

## Data yang disimpan di perangkat

Transaksi, meja, produk, pelanggan, user kasir, stok, pembelian, catatan keuangan, dan pengaturan usaha disimpan di dalam aplikasi pada perangkat Anda. Sandi user kasir disimpan dalam bentuk teracak (hash), bukan sandi aslinya.

File backup disimpan di folder Download perangkat dan **tidak dienkripsi**. Simpan file itu di tempat yang aman.

## Data yang dikirim bila Laporan Web aktif

Laporan Web dipakai untuk melihat penjualan dari jauh lewat browser. Sesudah admin menghubungkannya, aplikasi mengirim:

- nama dan alamat usaha;
- penjualan sejak fitur aktif: nomor, waktu, meja, barang, jumlah, harga, diskon, total, dan cara bayar;
- nama user kasir yang menyimpan atau menghapus penjualan;
- penjualan yang dihapus beserta waktu penghapusannya;
- ID perangkat, versi aplikasi, dan zona waktu;
- email dan sandi akun Laporan Web, hanya untuk masuk. Aplikasi tidak menyimpan sandinya.

Yang **tidak** dikirim: nama pelanggan, nomor kartu, nama bank, kode voucher, nomor referensi pembayaran, stok, pembelian, dan catatan keuangan.

Data itu dipakai hanya untuk menampilkan laporan Anda dan memastikan hanya perangkat terdaftar yang bisa mengirim penjualan.

## Tempat penyimpanan dan pihak yang memproses

- Data Laporan Web disimpan di proyek **Google Firebase** yang dibuat dengan akun Google milik usaha Anda. Google memprosesnya sebagai penyedia layanan, termasuk alamat IP untuk keamanan login. Lihat [Privasi dan Keamanan di Firebase](https://firebase.google.com/support/privacy).
- TenggaraDev menyiapkan proyek itu, sehingga bisa mengaksesnya untuk pemasangan dan bantuan teknis.
- Pembayaran langganan diproses **Google Play**. Kami tidak menerima nomor kartu atau rekening Anda.
- Data dikirim dari aplikasi ke Firebase dengan koneksi terenkripsi (HTTPS).

Kami tidak membagikan data Anda kepada pihak lain.

## Izin aplikasi

- **Bluetooth**: mencetak struk ke printer.
- **Lokasi** (hanya Android 11 ke bawah): syarat Android untuk mencari printer Bluetooth. Lokasi Anda tidak dibaca atau disimpan.
- **Penyimpanan** (Android lama): menyimpan file backup dan laporan.
- **Internet dan jaringan**: mengatur lampu meja di jaringan Anda, langganan Google Play, dan Laporan Web.
- **Notifikasi**: menampilkan waktu sewa meja yang sedang berjalan.

## Lama penyimpanan

- Data di perangkat tersimpan sampai Anda menghapusnya atau mencopot aplikasi. File backup di folder Download harus dihapus sendiri.
- Data Laporan Web tersimpan sampai Anda meminta penghapusannya. Menekan **Putuskan** di aplikasi menghentikan pengiriman, tetapi tidak menghapus data yang sudah terkirim.

## Menghapus data

Untuk menghapus data dan akun Laporan Web aplikasi Kasir & Billing Billiard:

1. Kirim email ke **tenggaradev@gmail.com** dengan judul "Hapus data Laporan Web".
2. Tulis nama usaha dan ID perangkat (tampil di aplikasi: Informasi Usaha → Laporan Web).
3. Kami memastikan permintaan itu dari pemilik usaha, lalu menghapus akun dan datanya paling lama 30 hari.

Karena proyek Firebase memakai akun Google Anda, Anda juga bisa menghapusnya sendiri kapan saja di Firebase Console.

## Anak-anak

Aplikasi ini ditujukan untuk pelaku usaha, bukan untuk anak di bawah 13 tahun.

## Perubahan dan kontak

Perubahan kebijakan ini diumumkan di halaman ini dengan tanggal berlaku yang baru.

Pertanyaan: **tenggaradev@gmail.com** — TenggaraDev, Mataram, Indonesia.
