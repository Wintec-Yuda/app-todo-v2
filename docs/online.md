# Online (sesi 12, tambahan)

Semua app dibuat **lokal** dulu dan sudah lengkap sebagai portfolio. Dokumen ini dipakai **hanya** kalau user meminta app dibuat online, setelah Rilis 2 selesai. Sesi 12 mengubah yang lokal jadi online tanpa mengubah fitur; dokumen lain (arsitektur, devops, auth, keamanan, rilis, cdn, deeplink, prd) diperbarui di sesi itu mengikuti isi di bawah.

Isi `{{DOMAIN}}` (domain induk, misalnya contoh.com) di sini dan di dokumen yang diperbarui sebelum mulai.

## Yang berubah

| Bagian | Lokal (sekarang) | Online (sesi 12) |
| --- | --- | --- |
| Jalan di | Docker Compose di Mac | Satu VPS dengan Docker Compose, file terpisah `docker-compose.prod.yml` |
| Alamat | localhost | `app.{{DOMAIN}}` (web) dan `api.{{DOMAIN}}` (API), HTTPS lewat Caddy |
| Email | Mailpit | Layanan SMTP; domain pengirim diverifikasi; Mailpit tidak dijalankan |
| Foto | Folder lokal, dibuka lewat `/uploads` | Cloudflare R2 dengan CDN (`STORAGE_DRIVER=r2`, `CDN_URL`); modul storage sudah disiapkan untuk ini |
| Backup | Tidak ada | Database dicadangkan tiap hari ke bucket R2 privat yang terpisah dari bucket foto; cara memulihkan dicoba sekali |
| Deploy | Manual di Mac | Otomatis (CD): push ke `main` dan test lulus, lalu GitHub Actions masuk ke VPS lewat SSH: cadangkan database, `git pull`, `docker compose -f docker-compose.prod.yml up -d --build`, cek `GET /health` |
| Android | Expo Go / development build | APK dari EAS Build di GitHub Releases, halaman `/download` di web (tombol unduh, nomor versi, cara pasang) |
| iOS | Video dari simulator | Tetap video, ditaruh di halaman download |
| Deeplink | Skema `apptodov2://` | Satu link `https://app.{{DOMAIN}}/tasks/<id>` (Android App Links: `/.well-known/assetlinks.json` berisi nama paket dan sidik jari SHA-256 kunci APK); web terbuka kalau aplikasi tidak terpasang |
| Login Google | Origin `localhost` | Domain web dan SHA-1 kunci APK terdaftar di Google Cloud Console |

## Keamanan tambahan

- Hanya Caddy yang terbuka ke internet; database dan Redis tidak dibuka, Redis memakai password.
- Web dan API di domain induk yang sama agar cookie terkirim; cookie diberi atribut Secure.
- Trust proxy hanya untuk Caddy, supaya batas percobaan membaca IP asli user.
- `.env` produksi memakai password dan `JWT_SECRET` baru; log Docker dibatasi ukurannya; semua service `restart: unless-stopped`.
- SSH key dan user server khusus deploy, disimpan di GitHub Secrets; deploy hanya dari branch `main`.
- Kunci tanda tangan APK disimpan baik; tanpa kunci yang sama aplikasi lama tidak bisa diperbarui. Nama paket `com.yuda.apptodov2` tidak diganti.

## Daftar cek online

- [ ] `WEB_ORIGIN`, `NEXT_PUBLIC_API_URL`, dan `EXPO_PUBLIC_API_URL` memakai alamat HTTPS produksi.
- [ ] Database dicadangkan sebelum migrasi; backup harian aktif dan pemulihannya sudah dicoba.
- [ ] Secrets GitHub untuk deploy sudah diisi, dan deploy otomatis sudah dicoba sekali.
- [ ] Layanan SMTP aktif dan domain pengirim terverifikasi.
- [ ] Foto tampil lewat CDN; hanya bucket foto yang terhubung ke CDN.
- [ ] `assetlinks.json` bisa diakses dan link `tasks` membuka aplikasi Android.
- [ ] Register, login, dan tambah tugas berhasil di web produksi; APK bisa diunduh, dipasang, dan sinkron dengan web.

## Setelah sesi 12

Push ke `main` langsung naik ke produksi. Kerja di branch lain, dan jangan push atau merge ke `main` tanpa diminta.
