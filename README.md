# Adh-Dhiyaa Finance — Fast Transaction Updates & Debit/Credit UI

## Perubahan utama
1. Menambahkan transaksi tidak lagi memanggil `bootstrap` untuk memuat ulang semua sheet. Frontend langsung menambahkan transaksi baru ke state lokal setelah Apps Script mengonfirmasi penyimpanan.
2. Edit transaksi memperbarui baris terkait di state lokal saja.
3. Hapus transaksi menghilangkan baris terkait dari state lokal setelah soft-void berhasil.
4. Ringkasan Dashboard diperbarui melalui endpoint `dashboard` saja, bukan memuat ulang semua data. Ringkasan diperbarui saat perubahan dilakukan dari Dashboard atau saat pengguna membuka Dashboard.
5. Kategori transaksi ditampilkan sebagai judul utama baris transaksi (nama kategori, bukan ID kategori).
6. Kolom/field Keterangan menggunakan dua opsi:
   - Debit = pengeluaran (`direction: OUT`)
   - Kredit = pemasukan (`direction: IN`)
   Pemetaan ini mengikuti istilah mutasi rekening.
7. Menambahkan Catatan tambahan (opsional), disimpan pada kolom `notes` yang sudah ada di sheet Transactions.

## Tidak ada migrasi database baru
- Tidak menambah atau menghapus kolom Google Sheets.
- Menggunakan kolom yang sudah tersedia: `category_id`, `direction`, `description`, `notes`.
- `description` transaksi baru otomatis diisi nama kategori agar tetap memiliki judul deskriptif untuk kompatibilitas laporan dan sistem lama.

## Instalasi
1. Backup repository GitHub dan Code.gs.
2. Ganti frontend dengan `index.html`, `app.js`, `style.css`, dan `config.js` dari ZIP.
3. Pertahankan `config.js` endpoint Apps Script yang sudah benar.
4. Backend Code.gs pada ZIP ini dipertahankan dari paket Receipt Complete Actions sebelumnya; jika backend kamu sudah memakai versi tersebut, tidak perlu menggantinya. Jika ingin menyamakan seluruh paket, gunakan Code.gs yang disertakan.
5. Commit dan push ke GitHub, lalu tunggu Vercel redeploy.
6. Hard refresh browser dengan Ctrl+Shift+R.

## Cara kerja Debit/Kredit
- **Debit** dicatat sebagai pemasukan dan disimpan sebagai `IN`; saldo otomatis bertambah.
- **Kredit** dicatat sebagai pengeluaran dan disimpan sebagai `OUT`; saldo otomatis berkurang.
- Nilai nominal tetap positif di database; perhitungan saldo memakai `IN` untuk menambah dan `OUT` untuk mengurangi.
- Form transaksi baru, form edit, dan label pada tabel menggunakan pemetaan Debit/Kredit yang sama.

## Catatan performa
- Initial page load tetap mengambil bootstrap agar aplikasi memperoleh data awal.
- Setelah tambah/edit/hapus transaksi, frontend tidak memuat ulang kuitansi, pengajuan, kategori, dan seluruh transaksi.
- Jika halaman Dashboard sedang aktif, hanya ringkasan dashboard yang diminta ulang.
- Ketika berpindah ke Dashboard, ringkasan juga disinkronkan melalui endpoint dashboard saja.


## Pemetaan Debit/Kredit (revisi sesuai permintaan)
| Label pada aplikasi | Arah tersimpan | Efek saldo |
|---|---|---|
| Debit | IN | Bertambah |
| Kredit | OUT | Berkurang |

Perubahan ini hanya membalik label Debit/Kredit pada frontend. Logika saldo backend tetap konsisten: `IN` menambah saldo dan `OUT` mengurangi saldo. Karena itu tidak diperlukan migrasi spreadsheet.
