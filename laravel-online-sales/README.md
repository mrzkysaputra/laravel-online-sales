# Ruang Belanja

Aplikasi penjualan online berbasis Laravel untuk praktikum. Ada dua peran:
**Admin** (kelola kategori, produk, stok, ekspedisi, dan transaksi) dan
**Pelanggan** (cari produk, keranjang, checkout, riwayat pesanan).

## Teknologi

- Laravel 13
- PHP 8.3
- MySQL (Laragon)
- Blade, CSS dan JavaScript sederhana (`public/css/store.css`, `public/js/store.js`)

## Fitur

**Pelanggan**
- Registrasi dan login (role otomatis `customer`)
- Katalog produk dengan filter kata kunci, kategori, rentang harga, stok tersedia, dan urutan
- Detail produk berdasarkan slug
- Keranjang belanja berbasis session
- Checkout dengan pilihan ekspedisi dan alamat pengiriman
- Riwayat dan detail pesanan

**Admin**
- Dashboard ringkasan (jumlah produk, stok menipis, pesanan pending, penjualan hari ini)
- CRUD kategori dan produk (dengan unggah gambar)
- Pencatatan barang masuk dan histori stok
- Pengelolaan layanan ekspedisi
- Validasi, pengubahan status, dan pembatalan pesanan

## Instalasi

1. Pastikan PHP 8.3, Composer, dan MySQL sudah terpasang (Laragon sudah cukup).
2. Salin proyek ke folder kerja, lalu masuk ke foldernya.
3. Pasang dependensi: