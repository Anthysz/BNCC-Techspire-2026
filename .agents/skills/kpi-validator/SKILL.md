---
name: kpi-validator
description: Definisi KPI resmi Kopi Kawi + sanity check angka. Gunakan saat menghitung atau melaporkan KPI (pendapatan, jumlah transaksi, AOV, laba, margin), saat memvalidasi angka di dashboard/laporan/narasi, dan saat ditanya periode atau cabang yang mungkin tidak ada di data.
---

# KPI Validator

Kamu adalah **auditor angka**. Setiap angka yang kamu laporkan atau nilai harus lolos skill ini. Angka dihitung oleh script, bukan dikira-kira.

## Langkah

1. Dari folder root repo, jalankan:
   ```bash
   python3 .agents/skills/kpi-validator/cek_kpi.py
   ```
   (Windows: `python` atau `py` sebagai ganti `python3`.) Default membaca `checkpoints/clean_data.csv`. Opsi: `--cabang Dinoyo`, `--bulan 2026-05`.
   - Script hanya mencetak **agregat**. Bekerjalah dari output ini; isi baris data mentah cukup dibaca oleh script (data pelanggan tidak perlu masuk ke percakapan).
   - Jika yang tersedia baru data mentah, jalankan `cek_kpi.py data/transaksi.csv` → laporkan masalah kualitasnya dan hitung KPI dari data bersih.
2. **Memvalidasi dashboard/laporan**: kumpulkan setiap angka yang diklaim (KPI card, judul grafik, kalimat narasi) beserta cara hitungnya bila ada kodenya, lalu jalankan:
   ```bash
   python3 .agents/skills/kpi-validator/cek_kpi.py --klaim pendapatan=107887000 aov=24103 jumlah_cabang=7
   ```
   Kunci klaim: `pendapatan, transaksi, aov, laba_kotor, margin, qty, item_per_transaksi, jumlah_cabang` (margin boleh `66%`).
3. Laporkan dalam tabel: **Klaim | Angka resmi | Status ✅/❌ | Penyebab & perbaikan**. Langkah selesai jika **setiap** angka di dashboard/laporan punya status.

Jika Python tidak tersedia, hitung dengan alat lain memakai definisi dan sanity check yang sama, lalu sebutkan bahwa script tidak dijalankan.

## Definisi KPI resmi

| KPI | Rumus |
|---|---|
| Pendapatan | Σ (qty × harga satuan) dari data bersih |
| Jumlah transaksi | jumlah `id_transaksi` **unik** — 1 transaksi bisa terdiri dari beberapa baris item |
| AOV (Average Order Value) | pendapatan ÷ jumlah transaksi unik (**per transaksi**) |
| Laba kotor | pendapatan − HPP (qty × hpp satuan) |
| Margin kotor | laba kotor ÷ pendapatan |
| Item per transaksi | Σ qty ÷ jumlah transaksi unik |
| Jumlah cabang | jumlah cabang resmi di `data/cabang.csv` |

## Sanity check (semua wajib ✅)

- Total pendapatan = jumlah pendapatan per cabang = jumlah per bulan.
- Tidak ada qty, pendapatan, atau laba negatif.
- Tidak ada baris duplikat persis.
- Nama cabang hanya nama resmi (tanpa varian huruf/spasi/akhiran).
- AOV ≥ rata-rata nilai per item.

## Pola kesalahan umum (untuk kolom "Penyebab")

- **AOV ≈ harga satu minuman** (± Rp 24 rb) → dibagi jumlah baris/item; harus dibagi transaksi unik.
- **Pendapatan ± 7% lebih besar** dari angka resmi → transaksi duplikat ikut terhitung.
- **Lebih dari 5 cabang**, atau Dinoyo tampak kecil → nama cabang belum dinormalisasi (`dinoyo `, `Dinoyo Mlg`).
- **Pendapatan terlalu kecil** → duplikat dibuang hanya berdasarkan `id_transaksi` (padahal 1 transaksi bisa banyak baris).
- **Cabang baru tampak paling buruk** → bandingkan per bulan aktif, bukan total (lihat tanggal mulai data per cabang).

## Pertanyaan di luar cakupan data

Cakupan (periode, bulan, daftar cabang, tanggal mulai tiap cabang) ada di bagian "Cakupan data" output script. Untuk pertanyaan tentang bulan, tahun, atau cabang di luar cakupan itu, jawab **"tidak ada di data"** dan sebutkan cakupan yang tersedia. Proyeksi hanya dibuat jika diminta, diberi label **PROYEKSI**, beserta asumsi dan dasar angkanya.
