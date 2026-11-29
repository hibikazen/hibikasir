# DESIGN.md: HibiKasir

Arah desain aplikasi kasir sederhana untuk tugas black box testing. Dokumen ini ditulis oleh pengembang sebagai arahan tertulis untuk aplikasi ini.

## Identitas

HibiKasir adalah alat kasir warung: mencatat produk, melayani penjualan, dan menyimpan riwayat. Bahasa visualnya buku kas warung: kertas, tinta, dan satu aksen hijau seperti struk belanja.

## Palet

- Kertas #faf8f2 (latar), tinta #1c1a17 (teks dan tombol utama), abu hangat #5f5a52 (teks sekunder), garis #d8d2c4.
- Satu aksen: hijau tua #1e6b3a, dipakai hanya untuk uang (total bayar, kembalian, pemasukan, tombol Bayar).
- Merah #b3261e hanya untuk pesan salah dan aksi hapus.
- Alasan: dua warna inti ditambah satu aksen. Hijau dipakai di momen uang saja supaya tetap jadi aksen, bukan warna di mana-mana.

## Tipografi

- System stack, tanpa font unduhan (satu file, tanpa request pihak ketiga).
- Angka uang memakai monospace tabular supaya sejajar seperti struk cetak.
- Alasan: keterbacaan dan satu file yang ringan. Monospace di sini punya fungsi, bukan gaya terminal.

## Dial

ENERGY 1 / RHYTHM 1 / MOTION 1. Alat kasir harus tenang dan bisa ditebak: bagian-bagian seragam, gerak hanya hover. Alasan: pekerjaan pengguna adalah transaksi, bukan tampilannya.

## Motif

Struk adalah motif identitas: garis putus-putus dan monospace, seperti struk cetak. Alasan: struk adalah keluaran produknya, jadi tampilannya mengikuti isi.

## Keputusan lain, satu baris alasannya

- Tanpa gradien, bayangan, dan glow: tidak ada yang perlu ditonjolkan selain total dan tombol bayar.
- Radius 6px seragam: sudut yang konsisten, bukan pil di mana-mana.
- Header dibatasi garis tinta 2px: satu garis tegas sebagai pembatas, bukan hiasan.
- Tabel dibungkus agar bisa digeser di layar kecil: kasir dipakai dari HP juga.
- Semua tombol bekerja, tidak ada tombol hiasan. Setiap kolom input punya label yang terlihat.
- Data contoh adalah lima produk warung (kopi, teh, mie, roti, air mineral) dan jelas berlabel data demo yang bisa direset.
- Layar login mengikuti arah yang sama: satu kartu kertas dengan form vertikal, tanpa hiasan tambahan. Akun demo (admin / admin123) ditulis jujur di layar login, bukan disembunyikan: login ini hanya peragaan di sisi browser, bukan otentikasi server. Sesi disimpan di sessionStorage, jadi menutup tab berarti keluar.
