# apptodov2

Todo v2 adalah daftar tugas pribadi dengan tenggat, tanda selesai, filter, dan pencarian. API (NestJS + Prisma + PostgreSQL), web (Next.js); mobile (Expo) menyusul di Rilis 2. Realtime (Socket.IO) menyusul di Rilis 2.

## Alat yang dibutuhkan

| Alat | Dipakai mulai | Cara pasang |
| --- | --- | --- |
| Git | Sesi 1 | Homebrew atau bawaan Xcode Command Line Tools |
| Node (versi di `.nvmrc`) | Sesi 1 | nvm atau Homebrew |
| Docker Desktop | Sesi 1 | Unduh dari docker.com, buka sekali dan setujui izinnya |
| Expo Go di HP Android | Sesi 7 (Rilis 2) | Play Store |
| Android Studio | Sesi 8 (Rilis 2) | Unduh dari developer.android.com |
| Xcode (opsional, untuk iOS) | Saat rilis | App Store |

PostgreSQL, Redis, dan Mailpit tidak perlu dipasang, karena jalan di dalam Docker.

## Cara menjalankan

Perintah ini baru berlaku setelah sesi 1, dan dicoba serta dibetulkan di sesi itu. Dengan Claude Code, cukup buka folder ini dan bilang **"jalankan app"**.

Pertama kali:

```
cp .env.example .env      # lalu isi nilainya
npm install
```

Semua sekaligus:

```
docker compose up --build
```

| Bagian | Alamat |
| --- | --- |
| Web | http://localhost:3001 |
| Cek API | http://localhost:3000/health |
| Kotak email | http://localhost:8025 |

Saat ngoding (tiap perintah `npm` di terminal sendiri):

```
docker compose up -d db redis mailpit
cd apps/api && npx prisma migrate dev
cd apps/api && npm run start:dev
cd apps/api && npm run start:worker
cd apps/web && npm run dev
```

Mobile (mulai Rilis 2, sesi 7; HP dan Mac di WiFi yang sama; isi `EXPO_PUBLIC_API_URL` dengan IP Mac):

```
cd apps/mobile && npx expo start
```

## Dokumen

- Dokumen: folder `docs/` (mulai dari `docs/prd.md`)
- Urutan mengerjakan: `docs/rencana-sesi.md`
- Sudah sampai mana: `PROGRESS.md`
