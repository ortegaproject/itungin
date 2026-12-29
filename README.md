# Itungin

Aplikasi pencatat keuangan pribadi (PWA): pemasukan, pengeluaran, grafik, laporan,
target tabungan, hutang piutang, ekspor Excel/PDF, serta cadangan dan pemulihan data.

## Menayangkan lewat GitHub Pages
1. Buat repositori baru di GitHub.
2. Unggah SEMUA berkas folder ini ke bagian utama (root) repositori.
3. Buka Settings > Pages. Pada Source pilih "Deploy from a branch", lalu branch `main`, folder `/ (root)`.
4. Tunggu beberapa menit, lalu buka alamat yang ditampilkan.

## Memasang di HP
- Android (Chrome): menu titik tiga > "Instal aplikasi" atau "Tambahkan ke layar utama".
- iPhone (Safari): tombol Bagikan > "Tambah ke Layar Utama".

Buka sekali saat online agar berkas tersimpan untuk pemakaian offline.

## Membuat APK
Setelah situs tayang, masukkan alamatnya ke https://www.pwabuilder.com lalu pilih paket Android.

## Mencoba di komputer
    python -m http.server 8000
Lalu buka http://localhost:8000

## Data
Data tersimpan di browser perangkat (localStorage), tidak dikirim ke server dan tidak
masuk ke repositori. Unduh cadangan secara rutin.

## Memperbarui
Setelah mengubah berkas, naikkan versi `itungin-v1` di `sw.js` (misalnya `itungin-v2`).
