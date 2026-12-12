> Opsional. Hapus file ini kalau app tidak perlu link ke aplikasi.

# Deeplink

Link `apptodov2://tasks/<id>` membuka detail tugas di aplikasi Android.

Fitur ini dikerjakan di **Rilis 2**. Nama paket Android `com.yuda.apptodov2` sudah dipakai sejak sesi mobile pertama (sesi 7, Rilis 2), dan tidak diganti.

## Perilaku

| Kondisi | Hasil |
| --- | --- |
| Android, aplikasi terpasang | Aplikasi membuka detail tugas |
| Link web localhost:3001/tasks/\<id> di Mac | Web membuka detail tugas |
| Belum login | Login dulu, lalu kembali ke tugas itu |
| Tugas milik user lain atau sudah dihapus | "Tugas tidak ditemukan" |
| Tombol kembali setelah dibuka dari link | Menuju Daftar tugas, bukan keluar aplikasi |

## Cara kerja

| Bagian | Yang disiapkan |
| --- | --- |
| Mobile | Expo Router; skema `apptodov2://` lewat intent filter |
| iOS | Hanya skema `apptodov2://` di simulator |

Deeplink dites dengan development build, bukan Expo Go, memakai `npx uri-scheme open apptodov2://tasks/<id> --android`.

- Setelah login, user hanya boleh diarahkan kembali ke alamat di dalam aplikasi sendiri (`/tasks/...`), tidak pernah ke situs lain.
- Tombol Salin link menyalin apptodov2://tasks/\<id>. Aplikasi chat bisa saja tidak membuatnya bisa diketuk; ini batas versi lokal.
