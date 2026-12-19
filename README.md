# SIMSARPRAS: Sistem Informasi Inventaris Sarana dan Prasarana Sekolah

Aplikasi web sederhana untuk mencatat dan memantau barang inventaris sekolah. Dibuat sebagai tugas mata kuliah **[Aplikasi Komputer Manajemen]** dengan bantuan AI, mengikuti panduan prompt dari dosen (peran, konteks, tugas, data dan aturan, format keluaran, batasan) dan dikerjakan secara bertahap.

- **Pengembang:** [Izzul Hayati Mustavidah] ([2530109048])
- **Dosen pengampu:** [Kukuh Rokhman Hidayat, M.Pd]
- **Demo online:** [(https://mustavidahvida06-debug.github.io/simsarpras-inventaris-sekolah/)]

> Seluruh data dalam aplikasi adalah **data fiktif**. Nama sekolah (Harapan Bangsa High School), nama guru, dan nama kepala sekolah tidak merujuk pada pihak sebenarnya. Tidak ada data pribadi.

## Tujuan

Membantu staf sarana dan prasarana (sarpras) sekolah mencatat barang, memantau kondisinya, mengelola peminjaman, dan mempertanggungjawabkan setiap perubahan data.

## Fitur

| Fitur | Keterangan |
|---|---|
| Login | Nama akun dan kata sandi, ada tombol lihat/sembunyikan kata sandi |
| Dashboard | Ringkasan jumlah barang, kondisi, grafik per kategori dan kondisi, barang terbaru, peringatan rusak berat dan peminjaman terlambat |
| Input barang | Formulir dengan validasi (wajib diisi, jumlah lebih dari 0, kode tidak boleh kembar), kode barang terisi otomatis |
| Daftar barang | Pencarian, filter, pengurutan, detail barang, edit, hapus dengan konfirmasi, ekspor CSV |
| Peminjaman | Guru mengajukan, admin menyetujui atau menolak (dengan alasan), validasi stok, penanda terlambat |
| Perawatan | Riwayat pemeriksaan, perbaikan, dan penggantian per barang |
| Log aktivitas | Mencatat siapa melakukan apa dan kapan, termasuk percobaan masuk yang gagal |
| Kelola akun | Admin menambah, mengubah, mereset kata sandi, menonaktifkan, dan menghapus akun |
| Pemantauan login | Status sesi, waktu terakhir masuk, riwayat login, kunci akun 5 menit setelah 5 kali gagal |
| Batasan admin | Batas jumlah admin dan pengaturan siapa yang boleh mengelola admin lain (admin utama) |
| Profil dan kata sandi | Setiap pengguna dapat mengganti nama akun, nama tampilan, dan kata sandi |
| Bantuan | Panduan singkat sesuai peran |
| Tampilan | Biru muda, responsif di HP, mode terang dan gelap, menu navigasi di bawah |

## Peran dan hak akses

| Peran | Yang dapat diakses |
|---|---|
| Admin sarpras | Semua menu: input, edit, hapus, peminjaman, perawatan, log, pengaturan, dan kelola akun |
| Guru | Dashboard, daftar barang (lihat saja), mengajukan peminjaman, dan melihat pengajuannya sendiri |
| Kepala sekolah | Dashboard, daftar barang, peminjaman, perawatan, dan log (lihat saja) |

Akun awal untuk mencoba (kata sandi dapat diganti di menu Atur):

| Nama akun | Kata sandi awal | Peran |
|---|---|---|
| `vida` | `vida2026` | Admin sarpras (admin utama) |
| `guru` | `guru2026` | Guru |
| `kepsek` | `kepsek2026` | Kepala sekolah |

## Cara menjalankan

1. Buka alamat demo online di atas, atau
2. Unduh repository ini, lalu buka file `index.html` di browser. Tidak perlu instalasi.

## Teknologi

HTML, CSS, dan JavaScript dalam satu file (`index.html`). Data disimpan di `localStorage` browser. Dibuat dengan bantuan AI.

## Batasan versi ini

- Data tersimpan **di browser** perangkat yang dipakai, sehingga tidak dibagi antarperangkat dan hilang jika data situs dihapus (tersedia fitur cadangan dan pemulihan di menu Atur).
- Kata sandi masih tersimpan tanpa enkripsi dan pembatasan hak akses hanya di tampilan, jadi belum aman untuk dipakai sungguhan.
- Pemantauan login hanya mencatat masuk di browser yang sama.

## Rencana pengembangan

- Database online dan login yang aman (misalnya Supabase) agar data dibagi antarperangkat dan hak akses dicek di server.
- Login dengan akun Google yang dibatasi untuk email sekolah.
- Laporan bulanan untuk kepala sekolah, foto barang, dan notifikasi status pengajuan.

## Dokumentasi pengerjaan

Prompt tiap tahap dan catatan pengujian disimpan di folder `docs/` (isi sendiri).
