# Arsitektur Todo v2

Satu API NestJS melayani web (Rilis 1) dan mobile (Rilis 2): data lewat REST, kabar perubahan lewat Socket.IO (realtime, Rilis 2).

```
Web (Next.js)  ──┐  REST + Socket.IO
                 ├───────────────────▶ API (NestJS) ──▶ PostgreSQL
Mobile (Rilis 2) ┘                       │    │
                                         │    └──▶ Foto: folder lokal (Rilis 2)
                                         ▼
                                       Redis ──▶ Worker ──▶ Email (Mailpit)

Login Google (Rilis 2): web/mobile ambil ID token dari Google, API memverifikasinya
```

Rincian ada di tab ERD, API, Auth, Realtime, CDN, Deeplink, dan DevOps. Urutan membuat ada di tab Rencana Sesi.

## Stack

| Bagian | Pilihan |
| --- | --- |
| BE | NestJS, TypeScript, Prisma |
| Database | PostgreSQL |
| Auth | JWT (web: cookie httpOnly; mobile: header Authorization), password di-hash dengan bcrypt |
| Realtime (Rilis 2) | Socket.IO |
| Web | Next.js, TypeScript |
| Mobile (Rilis 2) | React Native (Expo), TypeScript |
| File | Folder lokal, dibuka lewat /uploads (Rilis 2) |
| Deeplink | Skema apptodov2://, Expo Router (Rilis 2) |
| Worker | BullMQ dan Redis, email lewat SMTP ke Mailpit |
| Login sosial | Google (OpenID Connect) (Rilis 2) |
| Ambil data di web dan mobile | TanStack Query; event realtime memicu ambil ulang daftar |
| Styling | Web: Tailwind CSS; mobile: StyleSheet bawaan |
| Repo | Satu repo dengan npm workspaces |

## Struktur folder

```
app-todo-v2/
  CLAUDE.md            aturan singkat untuk sesi coding
  PROGRESS.md          sudah sampai mana
  docs/                salinan dokumen ini
  package.json         daftar workspaces
  docker-compose.yml
  .env.example
  .nvmrc               versi Node
  .github/             GitHub Actions
  apps/
    api/               NestJS (port 3000) dan worker, Dockerfile
    web/               Next.js (port 3001), Dockerfile
    mobile/            Expo (dibuat di Rilis 2, sesi 7)
  packages/
    shared/            dipakai web dan mobile
```

## Isi tiap aplikasi

| Bagian | Dibagi menjadi |
| --- | --- |
| `apps/api` | Modul `auth`, `users`, `tasks`, `mail`, `realtime`, `storage` |
| `apps/web` | Folder per fitur: `auth`, `tasks`; hanya tampilan, routing, dan penyimpanan token (cookie httpOnly) |
| `apps/mobile` | Folder per fitur: `auth`, `tasks`; hanya tampilan, navigasi, dan penyimpanan token (`expo-secure-store`) |
| `packages/shared` | Skema validasi Zod, tipe data, teks `id.json` dan `en.json`, warna, klien API (penyimpanan token disuntikkan oleh web atau mobile), hook TanStack Query per fitur, hook realtime, dan logika form |

- Yang dipakai web dan mobile ditaruh di `packages/shared`, jangan disalin. Logika (ambil data, refresh token, realtime, validasi form) ditulis sekali di `packages/shared` saat mengerjakan web (realtime: saat sesi 6); sesi mobile hanya membuat tampilan dan memakai ulang hook yang sudah ada.
- `packages/shared` tidak boleh mengimpor `next`, `react-native`, atau `expo`. Hal yang beda antar platform (penyimpanan token, alamat socket) diberikan dari luar.
- BE tetap memvalidasi sendiri lewat DTO.
- `npm install` dijalankan sekali di folder utama.
