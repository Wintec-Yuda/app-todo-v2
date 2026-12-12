# API

REST API yang dipakai web (Rilis 1) dan mobile (Rilis 2). Bagian yang menyebut mobile baru dipakai di sesi 7.

Semua endpoint REST diawali `/v1`, misalnya `/v1/auth/login`. Perubahan yang merusak aplikasi lama dibuat di `/v2`, karena aplikasi lama di HP bisa masih dipakai. Pengecualian: GET /health untuk cek kesehatan server, tanpa awalan.

## Endpoint

| Method | Endpoint | Body | Perlu token |
| --- | --- | --- | --- |
| POST | /auth/register | email, password | Tidak |
| POST | /auth/login | email, password | Tidak |
| POST | /auth/logout | tidak ada | Tidak |
| GET | /tasks | tidak ada | Ya |
| POST | /tasks | title, notes?, dueDate? | Ya |
| PATCH | /tasks/:id | title?, notes?, dueDate?, completed? (minimal satu) | Ya |
| DELETE | /tasks/completed | tidak ada | Ya |
| DELETE | /tasks/:id | tidak ada | Ya |
| GET | /tasks/:id | tidak ada | Ya |
| PUT | /tasks/:id/photo (Rilis 2) | photo (multipart) | Ya |
| DELETE | /tasks/:id/photo (Rilis 2) | tidak ada | Ya |
| POST | /auth/verify-email | email, code, password | Tidak |
| POST | /auth/resend-code | email | Tidak |
| POST | /auth/google (Rilis 2) | idToken | Tidak |
| POST | /auth/refresh | mobile: refreshToken | Refresh token |
| POST | /auth/forgot-password | email | Tidak |
| POST | /auth/verify-reset-code | email, code | Tidak |
| POST | /auth/reset-password | resetToken, newPassword | Tidak |

Login web menyimpan token di cookie httpOnly. Mobile mengirim header `X-Client: mobile` dan menerima kedua token di body. Logout mencabut refresh token (mobile mengirimnya di body) dan menghapus cookie web.

## Aturan input

- `title`: teks, spasi di ujung dibuang, lalu 1 sampai 120 karakter.
- `notes`: teks, boleh `null`, maksimal 2000 karakter; teks kosong disimpan sebagai `null`.
- `dueDate`: `null` atau tanggal valid berformat `YYYY-MM-DD`, antara 2000-01-01 dan 2100-12-31. Di PATCH, `null` menghapus tenggat.
- `completed`: boolean, hanya di PATCH. `true` mengisi `completed_at` dengan waktu server (kalau belum selesai), `false` mengosongkannya.
- Satu user maksimal 500 tugas; POST ke-501 ditolak dengan `TASK_LIMIT_REACHED`.
- `DELETE /tasks/completed` didaftarkan sebelum `DELETE /tasks/:id`, dan `:id` harus berupa UUID.
- `email`: spasi di ujung dibuang dan dijadikan huruf kecil.
- `password`: 8 sampai 72 karakter (rinciannya di Auth).
- Tanpa pagination: data dibatasi 500 tugas per user, jadi `GET /tasks` mengirim semuanya sekaligus. Filter, pencarian, dan pengelompokan dikerjakan di client.

## Response sukses

| Endpoint | Status | Isi |
| --- | --- | --- |
| POST /auth/register | 201 | `{ id, email }` |
| POST /auth/login (web) | 200 | `{ user: { id, email } }` dan cookie |
| POST /auth/login (mobile) | 200 | `{ accessToken, refreshToken, user: { id, email } }` |
| POST /auth/logout | 204 | kosong |
| GET /tasks | 200 | daftar tugas: belum selesai dulu (tenggat terdekat dulu, tanpa tenggat di akhir, lalu yang terbaru dibuat), kemudian yang selesai (paling baru diselesaikan dulu) |
| DELETE /tasks/completed | 200 | `{ deleted }` (jumlah yang dihapus) |
| POST /tasks | 201 | satu tugas |
| PATCH /tasks/:id | 200 | satu tugas |
| DELETE /tasks/:id | 204 | kosong |
| GET /tasks/:id | 200 | satu tugas |
| PUT /tasks/:id/photo | 200 | satu tugas |
| DELETE /tasks/:id/photo | 200 | satu tugas |
| POST /auth/verify-email | 200 | sama seperti login, web atau mobile |
| POST /auth/resend-code | 204 | kosong, juga untuk email yang tidak terdaftar |
| POST /auth/google | 200 | sama seperti login, web atau mobile |
| POST /auth/refresh | 200 | mobile: { accessToken, refreshToken }; web: cookie baru |
| POST /auth/forgot-password | 204 | kosong |
| POST /auth/verify-reset-code | 200 | { resetToken } |
| POST /auth/reset-password | 204 | kosong |

Bentuk satu tugas (tanggal dalam format ISO 8601; `dueDate` hanya tanggal; `photoUrl` mulai Rilis 2, sebelumnya selalu `null`):

```json
{
  "id": "uuid",
  "title": "Kumpulkan laporan",
  "notes": null,
  "dueDate": "2026-01-15",
  "completed": false,
  "completedAt": null,
  "photoUrl": null,
  "createdAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z"
}
```

## Format error

Semua error memakai bentuk bawaan NestJS ditambah code, yang diterjemahkan oleh client. `message` berupa teks, atau daftar teks untuk error validasi.

```json
{ "statusCode": 409, "code": "EMAIL_TAKEN", "message": "Email already registered", "error": "Conflict" }
```

| Kode | Status | Dipakai saat |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | Input tidak valid |
| `INVALID_CODE` | 400 | Kode atau `resetToken` salah atau kedaluwarsa |
| `INVALID_FILE` | 400 | File foto tidak diterima (Rilis 2) |
| `INVALID_CREDENTIALS` | 401 | Email atau password salah |
| `UNAUTHORIZED` | 401 | Token tidak ada atau habis |
| `EMAIL_NOT_VERIFIED` | 403 | Login dengan email yang belum diverifikasi |
| `TASK_NOT_FOUND` | 404 | Tugas tidak ada atau milik user lain |
| `EMAIL_TAKEN` | 409 | Register dengan email yang sudah terverifikasi |
| `TASK_LIMIT_REACHED` | 409 | Menambah tugas saat sudah ada 500 tugas |
| `TOO_MANY_REQUESTS` | 429 | Melewati batas request |
| `INTERNAL_ERROR` | 500 | Error server; detail tidak dikirim ke client |
