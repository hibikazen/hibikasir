# HibiKasir — Aplikasi Kasir Sederhana

Aplikasi web kasir sederhana (HTML, CSS, dan JavaScript murni — tanpa framework dan tanpa server).
Dibuat sebagai aplikasi yang diuji pada Tugas Terstruktur 2 (PRA UAS): Pengujian Black Box Testing.

## Fitur (4)

1. **Login** — masuk dengan akun demo sebelum memakai aplikasi.
   Akun demo: `admin` / `admin123` (login lokal, bukan otentikasi server).
   Sesi disimpan di `sessionStorage`, jadi menutup tab berarti keluar.
2. **Kelola Produk** — tambah produk (nama, harga, stok), lihat daftar produk, hapus produk.
   Validasi: nama wajib diisi dan unik, harga bilangan bulat &gt; 0, stok bilangan bulat ≥ 0.
3. **Transaksi Penjualan** — pilih produk ke keranjang, atur jumlah, diskon 0–100%,
   hitung subtotal/total, bayar, dan kembalian. Stok berkurang setelah transaksi berhasil.
   Validasi: jumlah tidak boleh melebihi stok, uang dibayar tidak boleh kurang dari total.
4. **Riwayat Transaksi** — daftar transaksi yang sudah selesai beserta detail item,
   total pemasukan, hapus per transaksi, dan hapus semua riwayat.

## Menjalankan secara lokal

Buka file `index.html` langsung di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8000
```

lalu buka http://localhost:8000

Data (produk, keranjang, riwayat) tersimpan di browser via `localStorage`.
Tombol "Reset Data Demo" di bagian bawah mengembalikan data ke kondisi awal
(5 produk contoh: Kopi Hitam, Teh Manis, Mie Goreng, Roti Bakar, Air Mineral).

## Demo online

https://hibikazen.github.io/hibikasir/
