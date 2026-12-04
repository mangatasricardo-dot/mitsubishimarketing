# Quick Start — Motion Graphic Mitsubishi DIPO Siantar

Panduan ini menyiapkan proyek Remotion lokal untuk dikerjakan melalui Codex. Skill brand berada di `.agents/skills/motion-graphic-video/SKILL.md`.

## 1. Prasyarat
- Instal Node.js versi LTS.
- Instal aplikasi Codex atau gunakan Codex CLI.
- Pastikan repository ini sudah di-clone ke komputer.
- Buka folder repository hasil clone di Codex.

## 2. Buat proyek Remotion
Buka terminal di dalam Codex, dari root repository, lalu jalankan:

```bash
npx create-video@latest --yes --blank video-motion-graphic
cd video-motion-graphic
npx remotion skills add
npm run dev
```

Perintah ini membuat proyek baru di folder `video-motion-graphic`, menambahkan Remotion Agent Skills, lalu menjalankan Remotion Studio untuk preview. Jika wizard atau versi CLI menampilkan pilihan berbeda, ikuti dokumentasi resmi Remotion yang berlaku.

## 3. Minta Codex membuat video pertama
Setelah Remotion Studio berjalan, buka sesi Codex pada folder proyek yang sama dan berikan instruksi:

```text
Baca skill repository di ../.agents/skills/motion-graphic-video/SKILL.md dan gunakan Remotion Agent Skills yang sudah terpasang.

Buat demo motion graphic promosi Mitsubishi berdurasi 30 detik, vertikal 1080x1920, 30 fps. Buat animasi teks, shape, garis, panel informasi, dan transisi yang modern dengan palet merah, putih, hitam. Jangan membuat foto mobil atau logo palsu. Sediakan area placeholder untuk foto kendaraan, logo resmi, data promo, dealer, dan CTA. Gunakan data contoh yang diberi label DEMO, bukan harga atau promo nyata. Pastikan semua animasi deterministik berbasis frame. Jalankan pemeriksaan dan buka preview di Remotion Studio. Jangan render final sebelum saya menyetujui preview.
```

## 4. Render setelah preview disetujui
Dari folder `video-motion-graphic`, gunakan:

```bash
npx remotion render
```

Pilih composition yang sesuai, atau gunakan composition ID dan path output yang ditampilkan proyek. Simpan hasil akhir ke folder `out`.

## 5. Catatan
- Remotion merender video dari kode; Codex membantu menulis dan mengubah kode.
- Render lokal tidak dihitung sebagai token video AI per detik. Biaya utama adalah penggunaan Codex/AI dan sumber daya komputer.
- Jangan gunakan harga, spesifikasi, promo, atau nomor kontak nyata sebelum diverifikasi.
- Gunakan foto mobil dan logo resmi yang memang boleh dipakai.
