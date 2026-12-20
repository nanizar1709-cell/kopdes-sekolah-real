# KOPDES: Koperasi Dekene Sekolah

Aplikasi web sederhana untuk mengelola koperasi sekolah: stok barang, kasir pembelian, pemindahan stok, dan laporan keuangan. Dibuat sebagai tugas mata kuliah **[aplikasi komputer manajemen]** dengan bantuan AI.

- **Pengembang:** [Muhammad Nazzar] ([2530109045])
- **Dosen pengampu:** [Kukuh Rokhman Hidayat, M.Pd]
- **Demo online:** [isi alamat GitHub Pages, contoh: https://namaakun.github.io/nama-repository/]

> Semua data dalam aplikasi adalah data fiktif untuk keperluan tugas.

## Fitur

| Fitur | Keterangan |
|---|---|
| Login dan pendaftaran | Masuk dengan ID dan password (ada tombol lihat password). Akun baru harus diverifikasi admin dulu |
| Beranda | Kasir melihat omzet dan barang keluar hari ini. Admin melihat omzet, profit, dan transaksi terbaru |
| Daftar barang | Kartu barang dengan pencarian dan peringatan stok menipis. Admin dapat mengubah dan menghapus produk |
| Pembelian (kasir) | Pilih barang, atur jumlah, hitung total, uang diterima, dan kembalian |
| Kode barang | Kode unik dan barcode untuk tiap barang, serta input kode untuk menambah ke daftar pembelian |
| Tambah stok (admin) | Menambah stok barang lama atau barang baru beserta harga beli dan harga jual |
| Pemindahan stok (admin) | Mengurangi stok dengan alasan (acara, rusak, kedaluwarsa) dan riwayatnya |
| Laporan keuangan (admin) | Omzet dan profit per bulan dan per tahun, grafik omzet bulanan, catatan admin |
| Profil | Ubah nama, bio, dan foto, serta verifikasi akun baru oleh admin |
| Tampilan | Responsif di HP dan layar lebar, mode terang dan gelap |

## Peran

| Peran | Yang dapat dilakukan |
|---|---|
| Admin | Lihat semua transaksi dan laporan, tambah dan pindahkan stok, verifikasi akun |
| Kasir | Melayani pembelian, melihat barang, dan melihat penjualannya sendiri hari ini |

## Akun untuk mencoba

| ID | Password | Peran |
|---|---|---|
| `admin` | `admin123` | Admin (Bu Rina) |
| `kasir` | `kasir123` | Kasir (Sari) |
| `budi` | `budi123` | Kasir (belum diverifikasi, tidak bisa login sampai disetujui admin) |

## Cara menjalankan

1. Buka alamat demo online di atas, atau
2. Unduh repository ini, lalu buka file `index.html` di browser. Tidak perlu instalasi.

## Teknologi

HTML, CSS, dan JavaScript dalam satu file (`index.html`). Data disimpan di `localStorage` browser. Dibuat dengan bantuan AI.

## Batasan versi ini

- Data tersimpan di browser perangkat yang dipakai, jadi tidak sama di perangkat lain dan bisa hilang kalau data situs dihapus.
- Password belum dienkripsi, sehingga belum aman untuk dipakai sungguhan.
- Scan kode barang masih berupa input kode manual, belum memakai kamera.

## Rencana pengembangan

- Database online dan login yang aman.
- Scan barcode memakai kamera.
- Cetak struk dan ekspor laporan.
