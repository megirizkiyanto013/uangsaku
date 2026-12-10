# UangSaku

Aplikasi web pencatat keuangan untuk mahasiswa. Dibuat untuk tugas mata kuliah Cloud Computing.

## Fitur
- Catat cepat lewat kalimat (contoh: "makan siang 20rb kantin")
- Pencatatan pemasukan dan pengeluaran per kategori
- Grafik pengeluaran 7 hari terakhir dan ringkasan otomatis
- Anggaran per kategori dengan peringatan
- Target tabungan
- Riwayat dengan pencarian dan filter, ekspor CSV
- Mode terang dan gelap

## Teknologi
HTML, CSS, dan JavaScript (satu file `index.html`), Supabase (Auth dan PostgreSQL), Vercel, GitHub. Login dan database cloud memakai Supabase (PostgreSQL) dengan Row Level Security.

## Deployment
Di-deploy ke Vercel dari repositori GitHub ini. Setiap push ke branch `main` memicu deploy ulang otomatis.

## Pengembangan lanjutan
Pengenalan transaksi memakai AI lewat backend serverless, laporan bulanan, dan notifikasi.
