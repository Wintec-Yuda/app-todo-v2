# PRD Todo v2

## 1. Kenapa

**Masalah:** Tugas pribadi tercecer di catatan, chat, dan ingatan, sehingga ada yang lupa dikerjakan atau lewat tenggat tanpa disadari.

**Tujuan:** User bisa mencatat tugas, memberi tenggat, menandai selesai, dan langsung melihat mana yang terlambat atau jatuh tempo hari ini, dengan satu akun di web (Rilis 1) dan HP (Rilis 2).

## 2. Untuk siapa

Perorangan (pelajar, mahasiswa, pekerja) yang mengelola tugas pribadinya sendiri di laptop dan HP. Hanya ada satu role, yaitu user; tidak ada admin dan tidak ada daftar bersama.

## 3. Apa

Satu backend (BE) dipakai oleh web dan mobile.

**Rilis 1** adalah inti dan hanya BE dan web. **Rilis 2** menyusul setelah Rilis 1 jalan dan memuat mobile (semua kolom Mobile di tabel di bawah dikerjakan di Rilis 2) serta fitur bertanda 2.

### Akun

| Fitur | Rilis | BE (API) | Web | Mobile |
| --- | --- | --- | --- | --- |
| Register | 1 | Buat akun | Form daftar | Layar daftar |
| Verifikasi email | 1 | Kirim dan cek kode | Form kode | Layar kode |
| Login | 1 | Cek akun, beri token | Form login | Layar login |
| Lupa password | 1 | Kirim dan cek kode, ganti password | Form email, kode, password baru | Layar email, kode, password baru |
| Logout | 1 | Cabut refresh token | Tombol logout, hapus cookie | Tombol logout, hapus token |
| Login dengan Google | 2 | Verifikasi token Google | Tombol Google | Tombol Google |

### Tugas

| Fitur | Rilis | BE (API) | Web | Mobile |
| --- | --- | --- | --- | --- |
| Lihat daftar | 1 | Kirim data milik user | Halaman daftar | Layar daftar |
| Detail | 1 | Kirim satu data | Halaman detail | Layar detail |
| Tambah | 1 | Validasi dan simpan | Form tambah | Layar tambah |
| Ubah | 1 | Perbarui data | Tombol ubah | Layar ubah |
| Hapus | 1 | Hapus data | Tombol hapus | Tombol hapus |
| Tandai selesai | 1 | Isi atau kosongkan `completed_at` | Kotak centang di daftar dan detail | Kotak centang di daftar dan detail |
| Tenggat | 1 | Simpan tanggal tenggat (boleh kosong) | Pilih tanggal; chip "Hari ini", "Terlambat", atau tanggal | Pilih tanggal; chip yang sama |
| Kelompok dan filter | 1 | Kirim daftar dengan urutan tetap | Grup per tenggat; filter Semua, Aktif, Selesai dengan jumlah di sidebar | Grup yang sama; chip filter |
| Cari | 1 | tidak ada (dicari di client) | Kolom cari di bilah atas (judul dan catatan) | Kolom cari di atas daftar |
| Hapus semua yang selesai | 1 | Hapus semua tugas selesai milik user | Tombol di grup Selesai, dengan dialog konfirmasi | Tombol di grup Selesai, dengan dialog konfirmasi |
| Sinkron realtime (opsional) | 2 | Kirim event perubahan | Daftar ikut berubah | Daftar ikut berubah |
| Lampiran foto (opsional) | 2 | Simpan foto di folder lokal | Pilih file | Pilih dari galeri |
| Link ke data (opsional) | 2 | Pakai endpoint detail | Salin link | Buka dari link |

### Tampilan dan bahasa

| Fitur | Rilis | BE (API) | Web | Mobile |
| --- | --- | --- | --- | --- |
| Mode gelap | 2 | tidak ada | Pilihan tema | Pilihan tema |
| Bahasa Indonesia dan Inggris | 2 | Email sesuai bahasa | Pilihan bahasa | Pilihan bahasa |

Warna tema dan teks terjemahan disiapkan sejak Rilis 1 supaya layar tidak perlu dibongkar lagi di Rilis 2.

### Aturan

- Judul tugas wajib, 1 sampai 120 karakter (spasi di ujung dibuang).
- Catatan boleh kosong, maksimal 2000 karakter.
- Tenggat boleh kosong; berupa tanggal saja tanpa jam, boleh di masa lalu. "Hari ini" dan "Terlambat" dihitung dari tanggal di perangkat user.
- Satu user maksimal 500 tugas (selesai atau belum); tugas selesai bisa dibersihkan dengan "Hapus semua yang selesai".
- Tugas yang ditandai selesai bisa dibatalkan kembali menjadi aktif.
- Satu email hanya untuk satu akun.
- Password 8 sampai 72 karakter.
- User hanya bisa melihat dan mengubah datanya sendiri. Tidak ada role lain.
- Akun email harus diverifikasi dengan kode sebelum bisa login.
- Login Google dan email yang sama membuka akun dan data yang sama.
- Login bertahan 7 hari sejak aplikasi terakhir dipakai.

**Tidak dibuat:** subtugas, tugas berulang, jam tenggat, pengingat atau notifikasi push, prioritas, label atau proyek, urutan manual (seret), berbagi daftar dengan user lain, mode offline, dan lampiran selain satu foto.

## 4. Kapan selesai

### Rilis 1

- [ ] User bisa register, login, dan logout di web.
- [ ] Kode verifikasi sampai di email dan user langsung masuk setelah memasukkannya.
- [ ] Password bisa diganti lewat kode email di web.
- [ ] Tambah, ubah, dan hapus tugas berjalan di web.
- [ ] Tugas bisa ditandai selesai dan dibatalkan, diberi atau dihapus tenggatnya, dicari, dan disaring Semua / Aktif / Selesai.
- [ ] Tugas yang lewat tenggat tampil di grup Terlambat, dan "Hapus semua yang selesai" hanya menghapus tugas selesai.
- [ ] User tidak bisa membuka data milik user lain.

### Rilis 2

- [ ] Aplikasi mobile: semua yang ada di Rilis 1 berjalan di HP dan sinkron dengan web.
- [ ] Login Google berhasil di web dan mobile.
- [ ] Foto yang diunggah tampil di web dan mobile.
- [ ] Link apptodov2:// membuka detail tugas di aplikasi Android.
- [ ] Mode gelap bisa dipilih di web dan mobile, dan semua layar tetap terbaca.
- [ ] Aplikasi bisa dipakai dalam bahasa Indonesia dan Inggris, termasuk email kode.
