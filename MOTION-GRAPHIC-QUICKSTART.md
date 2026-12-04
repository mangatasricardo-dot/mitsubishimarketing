# Quick Start — Motion Graphic Mitsubishi DIPO Siantar

Panduan menyiapkan proyek Remotion lokal melalui Codex.

## Prasyarat
- Node.js versi LTS dan Git sudah terpasang.
- Clone repository ini ke komputer.
- Buka folder repository hasil clone di Codex.

## Buat proyek Remotion
Buka terminal Codex dari root repository:

```bash
npx create-video@latest --yes --blank video-motion-graphic
cd video-motion-graphic
npx remotion skills add
npm run dev
```

Biarkan Remotion Studio berjalan. Buka URL lokal yang muncul di terminal.

## Minta Codex membuat demo pertama
Di Codex, buka folder `video-motion-graphic` sebagai workspace dan berikan prompt:

```text
Baca skill motion graphic di ../.agents/skills/motion-graphic-video/SKILL.md dan gunakan Remotion Agent Skills.

Buat demo motion graphic promosi Mitsubishi DIPO Siantar berdurasi 30 detik, vertikal 1080x1920, 30 fps. Gunakan palet merah, putih, hitam, animasi teks dan shape modern, transisi yang rapi, serta safe area Reels. Jangan membuat logo atau foto mobil palsu. Sediakan placeholder untuk foto kendaraan asli, logo resmi, data promo, dealer, dan CTA. Jika memakai angka contoh, tandai DEMO dengan jelas. Semua animasi harus deterministik berbasis frame. Buka preview di Remotion Studio dan jangan render final sebelum saya menyetujui preview.
```

## Render setelah preview disetujui
Dari folder proyek:

```bash
npx remotion render
```

Ikuti pilihan composition dan output path yang ditampilkan CLI. Simpan hasil ke folder `out`.

Catatan: Remotion menghasilkan video dari kode. Render lokal tidak memakai tarif per detik dari model video AI, tetapi penggunaan Codex tetap mengikuti batas pemakaian akun dan komputer memakai sumber daya untuk render.
