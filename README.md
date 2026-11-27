# 📸 Gallery Md — Panduan Aplikasi Galeri Foto

Panduan lengkap langkah demi langkah untuk membangun aplikasi **galeri foto momen** berbasis **Cloudinary**, tampil sebagai website statis reaktif dengan **lightbox**, **grid masonry**, dan dukungan **tema** (wedding, jalan-jalan, keluarga, event, dan lain-lain).

Dokumen ini dirancang agar bisa diikuti oleh **AI maupun developer** untuk membangun ulang, memodifikasi, dan men-deploy proyek galeri dengan cepat.

---

## ✨ Fitur Utama

- 🖼️ **Grid masonry** dengan paginasi batch (20 foto per batch)
- 🔍 **Lightbox** dua lapis: thumbnail blur → preview fade-in + spinner
- ⌨️ **Navigasi keyboard** (`←`, `→`, `Esc`) & auto-load batch berikutnya
- 🔁 **Wrap-around** ke foto pertama saat album sudah habis
- ⚡ **Prefetch** foto tetangga & batch berikutnya
- ⬇️ **Tombol download "HD"** (resolusi asli via `fl_attachment`)
- 🎨 **Tema fleksibel**: wedding, travel, keluarga, event
- 🚀 **Deploy** mudah ke Vercel

---

## 🧱 Stack Teknologi

| Lapisan | Pilihan |
| --- | --- |
| Framework UI | Next.js (App Router) + React |
| Bahasa | TypeScript (disarankan) / JavaScript |
| Styling | CSS modular / Tailwind / CSS global |
| Sumber gambar | Cloudinary |
| Database | PostgreSQL (Vercel Postgres / Neon / Supabase) |
| Hosting | Vercel |

> ⚠️ **Keamanan**: Jangan pernah mengirim kredensial Cloudinary (`API Key`/`API Secret`) ke browser. Semua panggilan API dilakukan di server.

---

## 📁 Struktur Proyek

```
app/
  layout.tsx            # font, meta, tema global
  page.tsx              # beranda (hero, story, featured, albums, closing)
  [album]/page.tsx      # halaman album (route dinamis)
  globals.css
components/
  Photo.tsx             # <img> dengan loading lazy
  Lightbox.tsx          # modal preview + navigasi + download + spinner
  PhotoGrid.tsx         # grid masonry per batch
  AlbumCard.tsx
lib/
  albums.ts             # definisi album
  cloudinary.ts         # ambil foto dari Cloudinary (server only)
  manifest.ts           # baca/tulis manifest JSON
scripts/
  sync-cloudinary.ts    # sinkronisasi foto Cloudinary -> manifest/DB
public/
  data/gallery-manifest.json
.env.local              # jangan di-commit
vercel.json
```

---

## 🚀 Mulai Cepat

### 1. Setup Cloudinary

1. Daftar di [cloudinary.com](https://cloudinary.com) → buka **Dashboard**.
2. Catat: **Cloud Name**, **API Key**, **API Secret**.

### 2. Variabel Environment

Buat `.env.local`:

```dotenv
# Kredensial server (JANGAN beri prefix NEXT_PUBLIC_ / VITE_)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Database
DATABASE_URL=postgres://user:pass@host:5432/dbname
```

Tambahkan ke `.gitignore`:

```
.env
.env.local
.vercel
```

### 3. Definisi Album

```ts
// lib/albums.ts
export const albums = [
  { id: 'prewed', path: '/prewedding', title: 'Prewedding', category: 'Sebelum hari bahagia', description: 'Janji yang mulai tumbuh sebelum akad.', folder: 'PREWED' },
  { id: 'akad', path: '/akad', title: 'Akad', category: 'Momen sakral', description: 'Hari ketika dua doa menjadi satu.', folder: 'AKAD' },
  // ...album lain
]
```

### 4. Sinkronisasi Foto

```bash
# Node >= 20 mendukung --env-file
npm run sync:cloudinary
```

Script memanggil **Cloudinary Search API** per folder, lalu menulis manifest `public/data/gallery-manifest.json`.

### 5. Jalankan

```bash
npm install
npm run dev
```

---

## 🖼️ Transformasi Gambar Cloudinary

```js
const thumb   = url.replace('/upload/', '/upload/f_auto,q_auto,w_640,c_limit/')
const preview = url.replace('/upload/', '/upload/f_auto,q_auto,w_1200,c_limit/')
const downloadUrl = url.replace('/upload/', '/upload/fl_attachment/')
```

| Transformasi | Kegunaan |
| --- | --- |
| `w_640,c_limit` | Thumbnail grid |
| `w_1200,c_limit` | Preview lightbox |
| `fl_attachment` | Pemicu unduhan HD |

---

## 🎨 Preset Tema

Pilih tema sesuai jenis foto:

| Preset | Palet | Font Judul |
| --- | --- | --- |
| **Wedding** | paper `#f7f5f0`, ink `#272722`, accent sage `#697a62` | Playfair Display |
| **Travel** | paper `#f4f6f8`, ink `#1f2a33`, accent `#2f7aa3` | Fraunces |
| **Keluarga** | paper `#faf6ef`, ink `#3a3128`, accent `#b07a48` | Lora |
| **Event** | paper `#f5f5f7`, ink `#14151a`, accent `#5b5bd6` | Space Grotesk |

Lihat [gallery.md](./gallery.md) untuk template prompt tema lengkap.

---

## ☁️ Deploy ke Vercel

1. Push repo ke GitHub/GitLab/Bitbucket.
2. Vercel → **Add New → Project → Import**.
3. Framework preset: **Next.js** (auto-detect).
4. Tambahkan Environment Variables (Cloudinary + `DATABASE_URL`).
5. Jalankan `sync:cloudinary` sebelum commit, atau buat cron job di Vercel.
6. Deploy 🚀

---

## ✅ Checklist Sebelum Rilis

- [ ] Secret tidak ada di kode client
- [ ] `.env*` masuk `.gitignore`
- [ ] Lightbox berfungsi (auto-load batch + wrap)
- [ ] Tombol download menyimpan resolusi HD
- [ ] Grid responsif: 3 kolom desktop → 2 kolom mobile
- [ ] Aksesibilitas: `alt`, `aria-label`, `role="dialog"`, keyboard nav

---

## 📖 Dokumentasi Lengkap

Semua detail implementasi (script sync, komponen Lightbox, CSS, template prompt tema) ada di **[gallery.md](./gallery.md)**.

---

<p align="center">Dibuat dengan ❤️ untuk mengabadikan momen</p>
