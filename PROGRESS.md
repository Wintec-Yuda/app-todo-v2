# Progress

Sesi berikutnya: **1**

## Rilis 1

- [ ] 1. Setup repo, Docker, Prisma, GitHub Actions, keamanan dasar, /health
- [ ] 2. BE: auth lengkap (register, verifikasi email, Redis, worker, login, token, refresh token, logout, lupa password)
- [ ] 3. BE: CRUD tugas
- [ ] 4. Web: akun dan tugas (logika di packages/shared)
- [ ] 5. Rilis 1 (web): Docker, README, video demo

## Rilis 2

- [ ] 6. Realtime di BE dan web (opsional)
- [ ] 7. Mobile: akun, tugas, dan realtime kalau ada (tampilan saja)
- [ ] 8. Login Google
- [ ] 9. Foto
- [ ] 10. Deeplink
- [ ] 11. Mode gelap dan dua bahasa, lalu Rilis 2

## Tambahan (hanya kalau diminta)

- [ ] 12. Online: VPS, domain, HTTPS, SMTP, CDN, backup, CD, APK, App Links (`docs/online.md`)

## Catatan antar sesi

- Dokumen diisi (sesi Opus, 2026-12-12): data utama tugas (`tasks`), slug `apptodov2` (skema link `apptodov2://`, database test `apptodov2_test`), paket Android `com.yuda.apptodov2`.
- Semua modul opsional dipakai: realtime (sesi 6), foto (sesi 9), deeplink (sesi 10).
- Logo: ikon Lucide `ListChecks` di kotak `primary`, nama "Todo v2".

## Usulan untuk template

- `docs/deeplink.md` menyebut sesi mobile pertama ada di Rilis 1; seharusnya sesi 7 (Rilis 2).
- `docs/rencana-sesi.md` sesi 7 menulis nama paket Android "dipilih di sini", padahal sudah ditetapkan di sesi isi dokumen; diganti jadi "dipakai di sini".
- `docs/rencana-sesi.md` sesi 1 "test lulus di Actions" bertentangan dengan aturan "jangan menunggu GitHub Actions"; diganti jadi test lulus lokal dan workflow sudah ada.
- `docs/devops.md` baris Ngoding: tanda kode salah tempat (`docker compose up -d db` redis mailpit).
- PANDUAN: slug "nama folder" tidak cocok dengan folder `app-[nama]` yang memakai strip; struktur folder di `arsitektur.md` sebaiknya memakai nama folder, bukan slug.
- PANDUAN menyebut ui-ux "diisi per app", tetapi prompt pembuka bilang "jangan ubah docs/ui-ux.md"; perjelas bahwa hanya isian bertanda kurung kurawal ganda dan kurung siku yang diisi, gaya tidak disentuh.
- `docs/api.md`: contoh bentuk data belum memuat `photoUrl` padahal `cdn.md` memakainya.
