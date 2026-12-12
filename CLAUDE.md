# Todo v2

Todo v2 adalah daftar tugas pribadi dengan tenggat, tanda selesai, filter, dan pencarian. Web dan mobile dengan satu backend; Rilis 1 hanya web, mobile menyusul di Rilis 2. Semua keputusan ada di `docs/`.

## Wajib sebelum coding

- Semua sesi coding (1-12) memakai **Sonnet**. Satu-satunya sesi yang memakai **Opus** adalah sesi mengisi dokumen (sebelum sesi 1, lihat `PANDUAN.md`), selain untuk masalah yang macet. Haiku tidak dipakai.
- Plugin **Design**, **Security Guidance**, dan **Engineering** terpasang, tetapi hanya dipanggil di sesi yang tercantum di tabel "Model dan plugin per sesi" di `docs/rencana-sesi.md`.
- Model tidak diganti di tengah sesi. Kalau macet (gagal dua kali di masalah yang sama), catat di `PROGRESS.md`, lalu minta user membuka sesi baru dengan Opus untuk masalah itu saja.

Di awal setiap sesi coding, cek plugin. Kalau ada plugin yang kurang atau tidak bisa dipastikan, berhenti, sebutkan apa yang kurang, dan jangan menulis kode sampai user membereskannya. Sesi yang berjalan di Opus boleh dilanjutkan, tetapi beri tahu user bahwa itu lebih boros kuota.

## Awal setiap sesi

1. Baca `PROGRESS.md`.
2. Buka `docs/rencana-sesi.md`, cari sesi yang diminta.
3. Baca hanya dokumen di kolom Baca sesi itu.

Nama di kolom Baca sama dengan nama file di `docs/` (huruf kecil; UI/UX = `ui-ux.md`).

## Aturan

- Kerjakan sesi yang diminta saja. Jangan mengerjakan target sesi lain.
- Kalau user meminta beberapa sesi berurutan dalam satu percakapan (misalnya "sesi 2 dan 3"), kerjakan satu per satu: selesaikan target, test lulus, perbarui `PROGRESS.md`, dan commit sebelum mulai sesi berikutnya. Panggil plugin yang tercantum untuk masing-masing sesi. Kalau percakapan sudah terasa panjang atau ada masalah yang macet, berhenti setelah commit dan minta user membuka sesi baru.
- Jangan menambah fitur yang tidak ada di `docs/prd.md`.
- Gaya UI/UX sudah terkunci di `docs/ui-ux.md` (tanpa mockup gambar): pakai tokennya, Inter, dan ikon Lucide. Jangan membuat font, warna, atau SVG sendiri. Sesi 4 dan 7 memeriksa screenshot terhadap `ui-ux.md` dengan design-critique sebelum commit.
- Fitur bertanda Rilis 2 (R2) tidak dibuat sebelum sesi 6. Rilis 1 (sesi 1-5) hanya BE dan web tanpa realtime: jangan membuat Socket.IO, `apps/mobile`, deeplink, atau Expo.
- App dibuat lokal. Sesi 12 (online, `docs/online.md`) hanya dikerjakan kalau user memintanya setelah Rilis 2; sebelum itu jangan menyiapkan VPS, domain, R2, atau CD.
- Kalau dokumen kurang jelas atau saling bertentangan, tanya dulu.
- Kalau keputusan berubah, perbarui dokumen di `docs/` pada sesi yang sama.

## Menjalankan app

Kalau user bilang "jalankan app":

1. Kalau kode belum ada, bilang bahwa sesi 1 harus dikerjakan dulu, lalu berhenti.
2. Cek alat di `README.md` (`git --version`, `node -v`, `docker info`).
3. Kalau ada yang kurang, sebutkan apa yang akan dipasang dan caranya. Pasang hanya setelah user mengizinkan. Langkah yang butuh password, persetujuan lisensi, atau klik di layar dikerjakan user.
4. Kalau `.env` belum ada, buat dari `.env.example` dan isi `JWT_SECRET` acak. Jangan menimpa `.env` yang sudah ada, dan jangan menampilkan isinya.
5. Jalankan sesuai `README.md`, lalu pastikan `/health` menjawab dan web terbuka.
6. Laporkan alamat yang bisa dibuka. Kalau gagal, sebutkan errornya; mengubah kode mengikuti aturan "Wajib sebelum coding".

Di sesi 1, coba semua perintah di `README.md` dan betulkan yang salah. Kalau alat atau perintah berubah, perbarui `README.md` di sesi itu juga.

## Usulan untuk template

Kalau saat bekerja ketemu dokumen yang salah, kurang, atau aturan yang tidak cocok, dan itu bisa terjadi juga di app lain, perbaiki di app ini lalu catat satu baris di `PROGRESS.md` bagian "Usulan untuk template". Hal yang khusus app ini tidak dicatat. Jangan mengubah folder `template-app` dari sesi app.

## Akhir setiap sesi

Test bagian yang dikerjakan lulus di komputer sendiri, `PROGRESS.md` diperbarui, lalu commit. Jangan menunggu GitHub Actions.

Setelah sesi 12 (online) selesai: push ke `main` langsung naik ke produksi. Kerja di branch lain, dan jangan push atau merge ke `main` tanpa diminta.
