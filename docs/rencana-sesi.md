# Rencana Sesi

Semua app dibuat **lokal** dulu (jalan di komputer sendiri, tanpa layanan berbayar). **Rilis 1 hanya web dan BE, tanpa realtime.** Realtime (sesi 6) dan semua yang berhubungan dengan mobile (aplikasi Expo, Android, deeplink) dikerjakan di Rilis 2, mulai sesi 6. Kalau nanti mau online, tambahkan sesi 12 setelah Rilis 2; tidak ada pilihan lokal atau online di awal.

Satu sesi untuk satu target yang hasilnya bisa dites. Sesi yang berurutan dan kecil boleh dikerjakan dalam satu percakapan (lihat "Sesi berurutan"), supaya konteks tidak dimuat ulang.

## Sebelum mulai

Semua sesi coding memakai **Sonnet**, supaya kuota hemat. Opus hanya dipakai untuk sesi mengisi dokumen (sebelum sesi 1) dan kalau macet. Di awal sesi, AI mengecek plugin sesuai tabel di bawah. Kalau ada yang kurang, AI berhenti dan memberi tahu, tanpa menulis kode.

- Model tidak diganti di tengah sesi. Kalau macet (gagal dua kali di masalah yang sama), catat di `PROGRESS.md`, lalu buka sesi baru dengan Opus untuk masalah itu saja, lalu kembali ke Sonnet.
- Ketiga plugin tetap terpasang, tetapi hanya dipanggil di sesi yang tercantum di tabel. Tanda `-` berarti tidak ada plugin: cukup ikuti dokumen di kolom Baca. Engineering juga boleh dipanggil kapan saja untuk debug atau code review kalau user meminta.

| Plugin | Dipakai untuk |
| --- | --- |
| Design | Design-critique (hierarki, konsistensi dengan gaya di `ui-ux.md`) dan aksesibilitas tampilan |
| Security Guidance | Memeriksa keamanan kode |
| Engineering | Keputusan arsitektur, strategi testing, code review, dan debug |

## Model dan plugin per sesi

Sesi mengisi dokumen (sebelum sesi 1) memakai **Opus** dengan plugin Design dan Engineering; tidak ada kode ditulis di sesi ini. Di sesi ini gaya tidak dicari lagi dan tidak ada mockup: cukup mengikuti `docs/ui-ux.md`.

| Sesi | Model | Plugin |
| --- | --- | --- |
| 1 | Sonnet | Security Guidance, Engineering |
| 2 | Sonnet | Security Guidance |
| 3 | Sonnet | - |
| 4 | Sonnet | Design |
| 5 | Sonnet | Engineering |
| 6 | Sonnet | - |
| 7 | Sonnet | Design |
| 8 | Sonnet | Security Guidance |
| 9 | Sonnet | Security Guidance |
| 10 | Sonnet | - |
| 11 | Sonnet | Design, Engineering |
| 12 (online, nanti) | Sonnet | Security Guidance, Engineering |

## Aturan tampilan (sesi 4 dan 7)

- Tidak ada mockup. Sebelum menulis layar, baca `docs/ui-ux.md` (Gaya, Komponen, Layar web yang lebar, Cara merancang layar). Pakai token, Inter, ikon Lucide, dan komponen di sana; jangan membuat SVG, warna, atau font sendiri.
- Sebelum commit: ambil screenshot tiap layar (web 1280 px dan 390 px; mobile di simulator atau HP untuk sesi 7), periksa satu per satu terhadap aturan di `ui-ux.md` (jarak, ukuran huruf, token warna, ikon Lucide, keadaan kosong, dialog, toast, hover, pressed, fokus, dan animasi di "Interaksi dan animasi"), lalu perbaiki yang menyimpang.
- Panggil plugin Design: **design-critique** (hierarki, kepadatan, konsistensi dengan gaya terkunci, web lebar tidak kosong) selain **accessibility-review** (kontras, target sentuh 44 px, fokus keyboard, label). Catat hasilnya satu-dua baris di `PROGRESS.md`.

## Cara menentukan target

1. Ambil fitur dari PRD.
2. Urutkan menurut ketergantungan: auth sebelum data, API sebelum web dan mobile.
3. Pecah sampai tiap target punya satu hasil yang bisa dicek.
4. Kalau target menyentuh lebih dari satu aplikasi atau lebih dari satu fitur, pertimbangkan dipecah lagi.

## Daftar target

Sesi dengan implementasi yang sama digabung jadi satu (misalnya Login Google di BE, web, dan mobile), supaya konteks tidak dimuat ulang.

### Rilis 1

| Sesi | Target | Selesai kalau | Baca |
| --- | --- | --- | --- |
| 1 | Setup repo, Docker, Prisma, GitHub Actions, keamanan dasar, dan /health | Semua service jalan, test lulus lokal, dan workflow GitHub Actions sudah ada (tidak perlu ditunggu) | Arsitektur, DevOps, ERD, Keamanan |
| 2 | BE: auth lengkap (register, verifikasi email, Redis, worker, login, token, refresh token, logout, lupa password) | Test auth lulus, kode masuk di Mailpit | Auth, API, Keamanan, Testing |
| 3 | BE: CRUD tugas, tandai selesai, tenggat, urutan daftar, batas 500 tugas, dan hapus semua yang selesai | Test tugas, validasi, urutan, batas, dan hak akses lulus | ERD, API, Keamanan, Testing |
| 4 | Web: akun dan tugas (kelompok tenggat, filter, cari, centang selesai, hapus semua yang selesai); logika (klien API, hook data, form, pengelompokan dan filter) ditaruh di `packages/shared`; warna tema dan teks terjemahan disiapkan | Bisa daftar sampai masuk, ganti password, dan kelola tugas; test komponen dan E2E web lulus; screenshot web (lebar 1280 dan 390 px) sudah diperiksa terhadap `ui-ux.md` dan design-critique, dan yang menyimpang diperbaiki | UI/UX, Auth, API, Testing |
| 5 | Rilis 1: jalankan semua di Docker, README, dan video demo web | Daftar cek Rilis 1 di tab Rilis terpenuhi | Rilis, DevOps, Testing |

### Rilis 2

Rilis 2 dimulai dengan realtime (sesi 6, opsional) dan mobile (sesi 7), lalu fitur tambahan yang menyentuh web dan mobile sekaligus.

| Sesi | Target | Selesai kalau | Baca |
| --- | --- | --- | --- |
| 6 | Realtime: gateway di BE dan event di web (opsional) | Test event lulus, dua tab sinkron | Realtime, API, Testing |
| 7 | Mobile: akun, tugas, dan realtime (kalau sesi 6 dikerjakan); hanya tampilan, memakai ulang logika di `packages/shared`; nama paket Android `com.yuda.apptodov2` (sudah ditetapkan, jangan diganti) dipakai di sini; warna tema dan teks terjemahan disiapkan | Bisa daftar sampai masuk dan kelola tugas di HP, sinkron dengan web; test mobile lulus; screenshot simulator atau HP sudah diperiksa terhadap `ui-ux.md` dan design-critique, dan yang menyimpang diperbaiki | UI/UX, Auth, API, Realtime, Testing |
| 8 | Login Google: BE, web, mobile | Test login Google lulus di ketiganya | Auth, API, UI/UX, Testing |
| 9 | Foto: BE, web, mobile (opsional) | Test upload lulus, foto tampil di web dan mobile | CDN, API, UI/UX, Keamanan, Testing |
| 10 | Deeplink: detail di web dan mobile (opsional) | Link apptodov2:// membuka data yang benar | Deeplink, UI/UX, Testing |
| 11 | Mode gelap dan dua bahasa: web, mobile, dan email; lalu Rilis 2: cek ulang, README, dan video demo baru | Semua layar benar di kedua tema dan kedua bahasa, dan daftar cek Rilis 2 di tab Rilis terpenuhi | UI/UX, Auth, Rilis, DevOps, Testing |
| 12 | Online (tambahan, hanya kalau mau): VPS, domain, HTTPS, SMTP, foto ke CDN, backup, CD, APK, halaman download, dan App Links | Daftar cek online di tab Rilis terpenuhi | Online, Rilis, DevOps, Keamanan, CDN, Deeplink, Auth, Testing |

## Kalimat pembuka sesi

Salin, lalu ganti angkanya:

```
Kerjakan sesi 1 di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca.
```

## Sesi berurutan

Beberapa sesi boleh dikerjakan dalam satu percakapan kalau semuanya terpenuhi:

- Sesinya berurutan dan saling bergantung, dan semuanya berlabel Sonnet.
- Tiap sesi tetap selesai penuh sebelum yang berikutnya: test lulus, `PROGRESS.md` diperbarui, lalu commit.
- Berhenti dan buka sesi baru kalau percakapan sudah panjang, atau ada masalah yang macet.

Pasangan yang cocok: 2 dan 3 (BE), 8 sampai 10 (Rilis 2 yang opsional). Sesi 1, 7, 11, dan 12 dikerjakan sendiri-sendiri karena besar atau berisiko.

Kalimat pembuka:

```
Kerjakan sesi 2 dan 3 berurutan di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca tiap sesi.
```

## Di setiap sesi

- Awal: baca PROGRESS.md dan dokumen yang terkait target.
- Akhir: test bagian yang dikerjakan lulus di komputer sendiri, PROGRESS.md diperbarui, lalu commit. Tidak perlu menunggu GitHub Actions di tiap sesi.
