# Panduan Membangun Aplikasi Galeri Foto (untuk AI)

Dokumen ini adalah panduan langkah demi langkah untuk AI agar bisa membangun ulang (dan memodifikasi) aplikasi galeri foto seperti proyek ini: galeri momen berbasis foto Cloudinary, tampil sebagai website statis reaktif dengan lightbox, grid masonry, dan dukungan tema (wedding, jalan-jalan, dsb).

Ikuti urutan ini: **pilih stack → siapkan Cloudinary → sinkronkan manifest → bangun UI → deploy → sesuaikan tema**.

---

## 1. Teknologi yang Dipilih

| Lapisan | Pilihan | Alasan |
| --- | --- | --- |
| Framework UI | **Next.js (App Router) + React** | Routing berbasis file, SSR/SSG, deploy mulus ke Vercel. (Proyek asli memakai Vite+React; Next.js adalah target rekomendasi.) |
| Bahasa | TypeScript (disarankan) atau JavaScript | Type safety untuk data foto/album. |
| Styling | CSS modular / Tailwind / CSS global ter-minify | Isi/tema visual bebas, struktur kelas mengikuti gaya nyata (lihat §5). |
| Sumber gambar | **Cloudinary** | Transformasi on-the-fly (`w_`, `q_auto`, `f_auto`), CDN, gratis untuk skala kecil. |
| Database | **PostgreSQL** (mis. Vercel Postgres / Neon / Supabase) | Menyimpan metadata album, urutan foto, alt text, tema. |
| Hosting | **Vercel** | Deploy otomatis dari Git, serverless function, env management, CDN. |

> Catatan penting: JANGAN mengirim kredensial Cloudinary ke browser. Semua panggilan API Cloudinary (`api_key`/`api_secret`) hanya di server (API route / server action / script build). URL CDN hasil transformasi boleh publik.

---

## 2. Struktur Proyek yang Direkomendasikan (Next.js)

```
app/
  layout.tsx            # font, meta, tema global
  page.tsx              # beranda (hero, story, featured, albums, closing)
  [album]/page.tsx      # halaman album (route dinamis per album.path)
  api/
    albums/route.ts     # (opsional) baca album dari Postgres
    photos/route.ts     # (opsional) paginasi foto dari Postgres/manifest
  globals.css
components/
  Photo.tsx             # <img> dengan loading lazy
  Lightbox.tsx          # modal preview + navigasi + download + spinner
  PhotoGrid.tsx         # grid masonry per batch 20
  AlbumCard.tsx
lib/
  cloudinary.ts         # ambil foto dari Cloudinary (server only)
  db.ts                 # koneksi Postgres
  manifest.ts           # baca/tulis manifest JSON (opsional)
scripts/
  sync-cloudinary.ts    # sinkronisasi foto Cloudinary -> manifest/DB
public/
  data/gallery-manifest.json
.env.local              # jangan di-commit
vercel.json
```

---

## 3. Setup Cloudinary (dari Environment Variables)

### 3.1 Buat akun & kredensial
1. Daftar di <https://cloudinary.com>, buka **Dashboard**.
2. Catat: **Cloud Name**, **API Key**, **API Secret**.

### 3.2 Variabel environment
Buat `.env.local` (lokal) dan set yang sama di **Vercel → Project → Settings → Environment Variables**.

```dotenv
# Kredensial server. JANGAN beri prefix NEXT_PUBLIC_ / VITE_.
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Database
DATABASE_URL=postgres://user:pass@host:5432/dbname
```

Aturan:
- Variabel tanpa prefix (mis. `CLOUDINARY_API_SECRET`) hanya terbaca di server. Untuk Next.js, variabel yang perlu dipakai di komponen client WAJIB prefix `NEXT_PUBLIC_` (mis. `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` — cloud name boleh publik).
- Secret TIDAK boleh prefix `NEXT_PUBLIC_`.
- Tambahkan ke `.gitignore`: `.env`, `.env.local`, `.vercel`.

### 3.3 Struktur folder di Cloudinary
Organisasi foto per album memakai **folder** pada Media Library, contoh:

```
PREWED/
AKAD/
Wanita - Arakan/
Wanita - Couple/
Wanita - Keluarga x Tamu/
Pria - Arakan/
Pria - Couple/
Pria - Keluarga x Tamu/
```

Nama folder bebas — cukup konsisten dengan daftar album di kode (§4.1).

### 3.4 Transformasi URL (thumb & preview)
Gunakan pola berikut saat membangun URL turunan dari `secure_url`:

```js
const thumb   = url.replace('/upload/', '/upload/f_auto,q_auto,w_640,c_limit/')
const preview = url.replace('/upload/', '/upload/f_auto,q_auto,w_1200,c_limit/')
const hd      = url // src asli untuk tombol download
```

- `f_auto` → format otomatis (WebP/AVIF).
- `q_auto` → kualitas otomatis.
- `w_640,c_limit` → thumbnail grid.
- `w_1200,c_limit` → preview lightbox (jangan terlalu besar agar cepat; container lightbox maksimal ±1250px).
- Tombol download memakai `src` asli dan tambahkan `fl_attachment` agar memicu unduhan:
  ```js
  const downloadUrl = url.replace('/upload/', '/upload/fl_attachment/')
  ```

---

## 4. Sinkronisasi Foto → Manifest / Database

### 4.1 Daftar album (dipakai UI + script sync)
Simpan definisi album di satu tempat (mis. `lib/albums.ts`):

```ts
export const albums = [
  { id: 'prewed', path: '/prewedding', title: 'Prewedding', category: 'Sebelum hari bahagia', description: 'Janji yang mulai tumbuh sebelum akad.', folder: 'PREWED' },
  { id: 'akad', path: '/akad', title: 'Akad', category: 'Momen sakral', description: 'Hari ketika dua doa menjadi satu.', folder: 'AKAD' },
  // ...album lain
]
```

### 4.2 Script sync (server, memakai env)
Script memanggil **Cloudinary Search API** per folder, memetakan hasil ke objek foto, lalu menulis manifest JSON dan/atau meng-upsert ke Postgres.

```ts
// scripts/sync-cloudinary.ts
const cloudName = process.env.CLOUDINARY_CLOUD_NAME
const apiKey = process.env.CLOUDINARY_API_KEY
const apiSecret = process.env.CLOUDINARY_API_SECRET
const auth = 'Basic ' + Buffer.from(`${apiKey}:${apiSecret}`).toString('base64')

async function getAlbumPhotos(album) {
  const photos = []
  let nextCursor = null
  do {
    const body = new URLSearchParams({
      expression: `folder="${album.folder}" AND resource_type:image`,
      max_results: '500',
    })
    if (nextCursor) body.set('next_cursor', nextCursor)

    const res = await fetch(`https://api.cloudinary.com/v1_1/${cloudName}/resources/search`, {
      method: 'POST',
      headers: { Authorization: auth, 'Content-Type': 'application/x-www-form-urlencoded' },
      body,
    })
    const result = await res.json()
    if (!res.ok) throw new Error(`Album "${album.folder}": ${result.error?.message}`)

    photos.push(...(result.resources || []).map((r) => ({
      id: r.public_id,
      src: r.secure_url,
      thumb: r.secure_url.replace('/upload/', '/upload/f_auto,q_auto,w_640,c_limit/'),
      preview: r.secure_url.replace('/upload/', '/upload/f_auto,q_auto,w_1200,c_limit/'),
      alt: r.context?.custom?.alt || r.public_id.split('/').at(-1).replace(/[-_]/g, ' '),
    })))
    nextCursor = result.next_cursor || null
  } while (nextCursor)
  photos.sort((a, b) => a.id.localeCompare(b.id, undefined, { sensitivity: 'base', numeric: true }))
  return photos
}
```

Output: `public/data/gallery-manifest.json` dengan bentuk:

```json
{
  "generatedAt": "2026-11-27T04:25:27.324Z",
  "albums": {
    "akad": [
      {
        "id": "AXL_6380",
        "src": "https://res.cloudinary.com/<cloud>/image/upload/v1795149160/AXL_6380.jpg",
        "thumb": ".../upload/f_auto,q_auto,w_640,c_limit/v1795149160/AXL_6380.jpg",
        "preview": ".../upload/f_auto,q_auto,w_1200,c_limit/v1795149160/AXL_6380.jpg",
        "alt": "AXL 6380"
      }
    ]
  }
}
```

Alternatif database: alih-alih JSON, upsert ke tabel Postgres:

```sql
CREATE TABLE albums (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL, category TEXT, description TEXT,
  folder TEXT NOT NULL, cover TEXT, path TEXT
);
CREATE TABLE photos (
  id TEXT PRIMARY KEY,           -- public_id Cloudinary
  album_id TEXT REFERENCES albums(id) ON DELETE CASCADE,
  src TEXT NOT NULL, thumb TEXT NOT NULL, preview TEXT NOT NULL,
  alt TEXT, position INT DEFAULT 0, created_at TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX photos_album_position_idx ON photos (album_id, position);
```

Manfaatkan **manifest JSON** untuk galeri publik statis (cepat, cache CDN), dan **Postgres** untuk data dinamis (urutan manual, alt, tema, komentar, dsb.). Pilih salah satu — atau manifest untuk render + DB untuk metadata tambahan.

### 4.3 Menjalankan sync
```bash
# Node >= 20 mendukung --env-file
npm run sync:cloudinary   # node --env-file=.env.local scripts/sync-cloudinary.ts
```
Jalankan setiap kali ada foto baru di Cloudinary, lalu commit `gallery-manifest.json`, atau picu job/route cron di Vercel.

---

## 5. Struktur Tampilan (samakan dengan proyek ini)

### 5.1 Beranda (`/`)
Urutan section:
1. **Topbar** — brand monogram (`R & H`), nav (Beranda, Cerita kami, Album foto), CTA, mobile menu.
2. **Hero** — judul serif besar dengan ampersand italic, subtitle italic, rule, tanggal, tombol bulat "Jelajahi kenangan", frame foto besar (`w_1800`, `loading="eager"`), indeks foto, caption, stamp monogram.
3. **Intro / Cerita kami** — label bernomor, heading serif dengan `em` berwarna hijau sage, paragraf, signature, monogram besar.
4. **Featured** — 6 foto pilihan (`getFeaturedPhotos`, ambil 6 acak dari tiap album), grid asimetris 3 kolom × 2 baris dengan tinggi bervariasi per item (`.featured-photo-1..6`).
5. **Albums** — daftar kartu album (indeks, thumbnail, kategori, judul, tombol panah).
6. **Closing** — foto latar penuh + overlay teks syukur + monogram.
7. **Footer**.

### 5.2 Halaman Album (`/[album]`)
- Topline: tombol "Semua album" + kategori.
- Heading: eyebrow, judul album, deskripsi.
- **Grid masonry** `columns:3` (2 kolom di mobile), tiap tile: thumbnail `w_640`, nomor foto.
- Paginasi: **20 foto per batch** (`PHOTO_BATCH_SIZE = 20`). Tombol "Muat foto lainnya" memuat batch berikutnya via cursor.
- Status: spinner "Memuat foto…", empty-state bila kosong/error.

### 5.3 Lightbox (modal preview) — detail penting
Perilaku yang harus dipertahankan:
- Klik tile → buka modal dengan `selectedPhoto`.
- **Dua lapis gambar**: thumbnail `w_640` di belakang (blur) + preview `w_1200` di atas yang fade-in saat `onLoad`. Spinner tampil selama preview belum termuat.
- **Navigasi**: tombol panah kiri/kanan + keyboard (`ArrowLeft`, `ArrowRight`, `Escape` untuk tutup). Tombol download + teks **"HD"** di kanan icon.
- **Auto-load lintas batch**: saat di foto terakhir yang sudah termuat dan masih ada `nextCursor`, klik "next" otomatis memuat batch berikutnya lalu lompat ke foto ke-21 (dst.). Bila album sudah habis (mis. foto ke-421), next **wrap ke foto ke-1**.
- **Prefetch**: preload foto tetangga (prev/next) dan foto aktif; prefetch batch berikutnya saat posisi mendekati 3 foto terakhir. Preload pada `onMouseEnter`/`onPointerDown` tile.
- **Download**: tautan memakai `src` asli + `fl_attachment`, atribut `download`, `aria-label="Unduh foto resolusi tinggi (HD)"`.

Contoh komponen gambar lightbox berpola dua lapis:

```tsx
function LightboxImage({ photo, onClick }) {
  const [loaded, setLoaded] = useState(false)
  const preview = photo.preview || photo.src
  useEffect(() => setLoaded(false), [preview])
  return (
    <div className="lightbox-stage" onClick={onClick}>
      <img className="lightbox-thumb" src={photo.thumb || preview} alt="" aria-hidden decoding="async" />
      <img
        key={preview}
        className={loaded ? 'lightbox-preview lightbox-preview-loaded' : 'lightbox-preview'}
        src={preview} alt={photo.alt} decoding="async" fetchpriority="high"
        onLoad={() => setLoaded(true)} onError={() => setLoaded(true)}
      />
      {!loaded && <span className="lightbox-spinner" role="status" aria-label="Memuat foto" />}
    </div>
  )
}
```

CSS kunci (boleh disesuaikan ke Tailwind, tapi perilaku sama):
```css
.lightbox{position:fixed;inset:0;z-index:20;background:rgba(19,20,17,.96);display:flex;align-items:center;justify-content:center;padding:60px 88px}
.lightbox-stage{position:relative;display:flex;align-items:center;justify-content:center;max-width:100%;max-height:calc(100vh - 120px)}
.lightbox-stage>img{max-width:min(100%,1250px);max-height:calc(100vh - 120px);object-fit:contain}
.lightbox-thumb{filter:blur(14px);transform:scale(1.04)}
.lightbox-preview{position:absolute;opacity:0;transition:opacity .25s ease}
.lightbox-preview-loaded{opacity:1}
.lightbox-spinner{position:absolute;width:34px;height:34px;border-radius:50%;border:2px solid rgba(255,255,255,.35);border-top-color:#fff;animation:spin .8s linear infinite;pointer-events:none}
.lightbox-download{color:#fff;cursor:pointer;display:inline-flex;align-items:center;gap:4px}
.lightbox-download span{font-size:9px;letter-spacing:.5px;font-weight:600}
@keyframes spin{to{transform:rotate(360deg)}}
```

### 5.4 Helper gambar dasar
```tsx
function Photo({ src, alt, className = '', loading = 'lazy' }) {
  return <img className={className} src={src} alt={alt} loading={loading} />
}
```
Gunakan `loading="lazy"` untuk grid/kartu, `loading="eager"` untuk hero.

### 5.5 Preloading citra
```ts
const preloaded = new Set<string>()
function preloadImage(src?: string) {
  if (!src || preloaded.has(src)) return
  preloaded.add(src)
  const img = new Image(); img.decoding = 'async'; img.src = src
}
```

---

## 6. Deploy ke Vercel

1. Push repo ke GitHub/GitLab/Bitbucket.
2. Di Vercel: **Add New → Project → Import** repo.
3. Framework preset: **Next.js** (auto-detect). Build command `next build`, output otomatis.
4. **Environment Variables**: tambahkan `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `DATABASE_URL` (dan `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` bila perlu di client). Set untuk Production/Preview/Development sesuai kebutuhan.
5. **Database**: gunakan Vercel Postgres / Neon / Supabase; salin connection string ke `DATABASE_URL`. Untuk connection pooling serverless, gunakan pooled URL bila tersedia.
6. **Sync manifest**: jalankan `sync:cloudinary` secara lokal sebelum commit, atau buat Route Handler/cron di Vercel yang menjalankan sync berkala (pakai `CRON_SECRET` untuk proteksi).
7. **Cache manifest** (`vercel.json`):
   ```json
   {
     "headers": [
       { "source": "/data/gallery-manifest.json",
         "headers": [{ "key": "Cache-Control", "value": "public, max-age=0, s-maxage=86400, stale-while-revalidate=604800" }] }
     ]
   }
   ```
8. Deploy. Setiap push ke branch utama → auto-deploy.

Checklist keamanan:
- Secret tidak pernah ada di kode client atau prefix publik.
- `.env*` masuk `.gitignore`.
- API route yang menulis DB/sync diproteksi (auth/secret).

---

## 7. Prompt Tema: Menyesuaikan Galeri dengan Jenis Foto

Berikut **template prompt** yang bisa dipakai (dan dimasukkan ke AI) agar tampilan + konten menyesuaikan tema. Ganti bagian dalam `{ }`.

### 7.1 Prompt utama (salin & isi)

```
Bangun sebuah aplikasi galeri foto bertema "{TEMA}" memakai Next.js (App Router) + Cloudinary + PostgreSQL, deploy ke Vercel.

Konteks tema:
- Nama/judul: {JUDUL}
- Subjudul: {SUBJUDUL}
- Tanggal/periode: {TANGGAL}
- Lokasi: {LOKASI}
- Deskripsi singkat: {DESKRIPSI}

Daftar album (folder Cloudinary → judul):
{ALBUM_LIST}

Palet warna:
- Latar kertas: {WARNA_BG}
- Tinta teks: {WARNA_TEKS}
- Aksen: {WARNA_AKSEN}
- Jenis font judul: {FONT_JUDUL}
- Jenis font teks: {FONT_TEKS}

Aturan tampilan (wajib sama perilakunya dengan panduan gallery.md):
- Beranda: hero besar dengan judul serif + foto utama, section "cerita", grid "featured" 6 foto asimetris, daftar album, section penutup + footer.
- Halaman album: grid masonry, 20 foto per batch, tombol "Muat foto lainnya".
- Lightbox: thumbnail blur lalu preview fade-in + spinner, navigasi panah/keyboard, auto-load batch berikutnya saat menekan next di foto terakhir, wrap ke foto 1 saat album habis, preload tetangga, tombol download "HD".
- Transformasi Cloudinary: thumb w_640, preview w_1200, download fl_attachment.

Tulis kode lengkap, terstruktur per file, dan jelaskan variabel env yang dibutuhkan.
```

### 7.2 Preset tema siap pakai

**A. Wedding**
```
TEMA: wedding elegan & hangat
JUDUL: "{NamaPria} & {NamaWanita}"
SUBJUDUL: "Galeri pernikahan"
TANGGAL: "{tgl akad} — {tgl resepsi}"
LOKASI: {kota/negara}
ALBUM_LIST:
- PREWED → Prewedding
- AKAD → Akad
- Wanita - Arakan → Arakan mempelai wanita
- Wanita - Couple → Couple mempelai wanita
- Wanita - Keluarga x Tamu → Keluarga & tamu (wanita)
- Pria - Arakan → Arakan mempelai pria
- Pria - Couple → Couple mempelai pria
- Pria - Keluarga x Tamu → Keluarga & tamu (pria)
PALET: paper #f7f5f0, ink #272722, accent sage #697a62, font judul Playfair Display, font teks DM Sans
GAYA: tipografi serif italic pada aksen ampersand, banyak whitespace, tone foto sedikit desaturasi.
```

**B. Travel / Jalan-jalan**
```
TEMA: travel journal
JUDUL: "{Destinasi} — {tahun}"
SUBJUDUL: "Catatan perjalanan"
PERIODE: {tanggal berangkat} — {tanggal pulang}
LOKASI: {kota/negara}
ALBUM_LIST:
- Hari 1 - Kedatangan → Hari 1 — Kedatangan
- Hari 2 - {Aktivitas} → Hari 2 — {Aktivitas}
- Kuliner → Kuliner
- Pemandangan → Pemandangan
- Orang & Jalanan → Orang & Jalanan
PALET: paper #f4f6f8, ink #1f2a33, accent #2f7aa3 (biru laut), font judul "Fraunces", font teks "Inter"
GAYA: bersih & cerah, kartu album lebih padat, tone foto natural, tambiy peta kecil/koordinat di hero.
```

**C. Keluarga / Anniversary**
```
TEMA: kenangan keluarga
JUDUL: "Keluarga {Nama} — {tahun}"
SUBJUDUL: "Album kenangan"
ALBUM_LIST:
- Perayaan → Perayaan
- Berkumpul → Berkumpul
- Liburan → Liburan
- Potret → Potret
PALET: paper #faf6ef, ink #3a3128, accent #b07a48 (cokelat hangat), font judul "Lora", font teks "Nunito Sans"
GAYA: hangat, sudut membulat, tone foto sedikit warm.
```

**D. Event / Kuliah / Komunitas**
```
TEMA: dokumentasi acara
JUDUL: "{Nama Acara} {tahun}"
SUBJUDUL: "Dokumentasi"
TANGGAL: {tanggal}
LOKASI: {venue}
ALBUM_LIST:
- Opening → Pembukaan
- Sesi Utama → Sesi Utama
- Penampilan → Penampilan
- Behind the Scene → Di Balik Layar
PALET: paper #f5f5f7, ink #14151a, accent #5b5bd6, font judul "Space Grotesk", font teks "Inter"
GAYA: modern minimalis, kontras tinggi, grid rapat.
```

### 7.3 Variabel yang mudah diubah tanpa sentuh logika
- **Judul/subjudul/tanggal/lokasi** → teks hero & footer.
- **Album list** → mapping folder Cloudinary ↔ judul (ubah di satu file `lib/albums`).
- **Palet & font** → CSS variables / `layout.tsx` (mis. `--paper`, `--ink`, `--green`, `--serif`).
- **Gaya tone foto** → filter CSS pada gambar (`filter: saturate(.7)` dsb.) atau transform Cloudinary tambahan (mis. `e_saturation:-10`).
- **Featured count / batch size** → konstanta (`FEATURED_COUNT`, `PHOTO_BATCH_SIZE`).

### 7.4 Checklist prompt agar hasil konsisten
Saat menyusun prompt ke AI, sebutkan eksplisit:
1. Stack: Next.js App Router + Cloudinary + Postgres + Vercel.
2. Env vars yang dipakai (dan tegas: secret hanya server).
3. Nama folder Cloudinary = daftar album.
4. Wajib pertahankan perilaku lightbox (fade-in + spinner, auto-load batch, wrap, prefetch, tombol HD).
5. Ukuran transformasi: thumb 640, preview 1200, download asli.
6. Responsif: grid 3 kolom desktop → 2 kolom mobile.
7. Aksesibilitas: `alt`, `aria-label`, dukungan keyboard, `role="dialog"`.

---

## 8. Ringkasan Alur Kerja AI (TL;DR)
1. Baca §1–§2, scaffold Next.js + struktur folder.
2. Isi `.env.local` dengan kredensial Cloudinary (§3.2) dan `DATABASE_URL`.
3. Definisikan album (§4.1) dan jalankan script sync (§4.2–4.3) → manifest/DB terisi.
4. Bangun komponen sesuai §5 (Photo, PhotoGrid, Lightbox, AlbumCard) dengan perilaku identik.
5. Terapkan tema pakai prompt §7 (pilih preset A–D atau isi template 7.1).
6. Deploy ke Vercel (§6), set env, verifikasi cache manifest.
7. Uji: buka album, scroll paginasi 20, lightbox next di ujung (auto-load + wrap), tombol download menyimpan HD.
