# 🗺 Roadmap Next.js: Membangun Perpustakaan Digital Full-Stack

## Filosofi Roadmap Ini

> **"Server adalah default, klien adalah pilihan."** — Next.js membalik kebiasaan SPA. Komponen dirender di server secara default, dan Anda secara sadar memilih bagian mana yang perlu interaktivitas di browser. Memahami batas server dan klien adalah kunci hampir semua keputusan di Next.js.

### Prinsip Desain

- **Satu Aplikasi, Tumbuh Bersama**: Sistem **Perpustakaan Digital Full-Stack** dibangun dari halaman katalog statis (Level 1) → routing dinamis dan streaming (Level 2) → data dari PostgreSQL dengan strategi rendering dan caching (Level 3) → mutasi lewat Server Actions, autentikasi, dan otorisasi (Level 4) → SEO, testing, performa, dan keamanan (Level 5) → deploy dan CI/CD (Level 6).
- **React Dulu, Next Kemudian**: Diasumsikan Anda sudah menguasai React (komponen, hooks, state, dan konsep routing) serta JavaScript dan TypeScript. Setiap materi Next.js dikaitkan ke konsep React atau JavaScript yang mendasarinya, misalnya Server Component sebagai fungsi async yang mengembalikan JSX.
- **Apa yang Next Gantikan**: Setiap materi menyebutkan "Padanan tanpa Next.js", yaitu cara melakukan hal yang sama dengan React + Express atau React + Vite secara manual.
- **Konvensi di atas Konfigurasi**: Ikuti file conventions (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `route.ts`) dan struktur `app/`. Jangan melawan konvensi, misalnya mengambil data di Client Component padahal Server Component bisa melakukannya.
- **Security dari Hari Pertama**: Secret hanya ada di server sejak Level 1. Server Action dan Route Handler dianggap endpoint publik sehingga wajib memvalidasi input dan mengecek otorisasi (Level 4). Middleware bukan satu-satunya pertahanan. Audit keamanan dilakukan di Level 5.
- **Benang Merah Eksplisit**: Setiap langkah terhubung ke langkah sebelum dan sesudahnya.

### Prasyarat Sebelum Memulai

Sebelum roadmap Next.js ini, pastikan sudah:  
├── Menyelesaikan [[Roadmap React]] — minimal Level 1–5 (komponen, hooks, state, Context, form, dan konsep routing)  
├── Menyelesaikan [[Roadmap Node.js]] — minimal Level 4 (HTTP, fetch) dan Level 5 (hashing dan error handling)  
├── Menguasai TypeScript dasar, async/await, dan HTML/CSS (Flexbox, Grid)  
├── Memahami HTTP secara mendalam: method, status code, header, dan cookie  
├── Menyelesaikan [[Roadmap NestJS]] (disarankan) atau memahami model data Prisma dan konsep JWT/session  
└── Terpasang Node.js 22 LTS, npm, Git, dan Docker (Docker dipakai mulai Level 6)

### Spesifikasi Aplikasi

|Aspek|Keterangan|
|---|---|
|Nama Aplikasi|Perpustakaan Digital Full-Stack dengan Next.js|
|Deskripsi|Aplikasi web full-stack. Katalog publik ramah SEO dan dirender sebagian statis, detail buku dengan metadata dinamis, peminjaman lewat Server Actions, login berbasis session cookie, dashboard admin, serta Route Handler untuk integrasi eksternal.|
|Fitur Utama|Katalog publik dengan pencarian dan pagination via URL, halaman detail buku (SSG + ISR), metadata dan sitemap, register/login/logout, peminjaman dan riwayat, dashboard admin CRUD, API route JSON, halaman error dan 404 kustom, optimasi gambar dan font, streaming dengan loading UI.|
|Tech Stack|Next.js 15 (App Router) + React 19 + TypeScript 5 + Prisma 6 + PostgreSQL 16 + Zod + CSS Modules + Vitest + React Testing Library + Playwright + Docker|
|Target Akhir|Aplikasi terdeploy (Vercel atau container Node dengan output `standalone`), dengan pipeline CI/CD di GitHub Actions.|

---

## 📋 Gambaran Besar — Apa yang Akan Dibangun

text

```
Level 1: Fondasi — filosofi, setup, App Router, Server & Client Component, layout
    ↓
Level 2: + Routing lanjutan — dynamic route, search params, streaming, error & not-found
    ↓
Level 3: + Data — Prisma, data fetching di server, strategi rendering, caching & revalidation
    ↓
Level 4: + Interaksi — Server Actions, Route Handlers, autentikasi, middleware, otorisasi
    ↓
Level 5: + Kualitas — SEO & metadata, performa aset, keamanan, observability, testing
    ↓
Level 6: + Build, deployment, CI/CD, pola desain & ekosistem
```

### 📌 Pemetaan Kurikulum Inti Framework (20 Poin)

|No|Materi Framework|Dibahas di|Catatan Adaptasi|
|---|---|---|---|
|1|Filosofi & Pola Arsitektur|Materi 1, 5, 30|Hybrid rendering, server-first, trade-off SSR/SSG/CSR|
|2|Instalasi & Setup Project|Materi 2|`create-next-app` dengan App Router dan TypeScript|
|3|Struktur Direktori & Konvensi|Materi 3, 6|`app/`, route group, private folder, colocation|
|4|Konfigurasi & Environment|Materi 4|`.env.local`, prefix `NEXT_PUBLIC_`, `next.config.ts`|
|5|Routing|Materi 3, 7, 8|File-based routing|
|6|Controller / Handler / Component|Materi 5, 15, 17|Server Component, Server Action, Route Handler|
|7|View / Rendering / Komponen UI|Materi 5, 9, 13|Rendering di server dan klien, streaming|
|8|Model & ORM|Materi 11|Prisma dengan Data Access Layer|
|9|Validasi Input|Materi 15|Zod di Server Action dan Route Handler|
|10|Request Lifecycle & Middleware|Materi 9, 19|Urutan middleware → route → rendering → cache|
|11|Autentikasi|Materi 18|Session cookie httpOnly, token hash di database|
|12|Otorisasi|Materi 20|Role admin, verifikasi di data layer|
|13|State / Service Layer|Materi 11, 12|Data Access Layer sebagai service layer|
|14|Komunikasi API|Materi 12, 17|Route Handler (REST) dan `fetch` di server|
|15|Penanganan Error & Logging|Materi 10, 25|`error.tsx`, `not-found.tsx`, `instrumentation.ts`|
|16|Keamanan|Materi 18, 24|Secret server-only, CSP, header keamanan|
|17|Testing|Materi 26|Vitest, RTL, Playwright|
|18|Caching & Performa|Materi 13, 14, 22, 23|Data cache, Full Route Cache, ISR, optimasi aset|
|19|Build & Deployment|Materi 27, 28, 29|`next build`, `standalone`, Vercel atau Docker, CI/CD|
|20|Design Pattern & Ekosistem|Materi 11, 30|DAL, komposisi, ekosistem auth dan UI|

### 📌 Pemetaan Fitur Khas Next.js

|Fitur Khas|Dibahas di|
|---|---|
|File-based routing|Materi 3, 7, 8|
|SSR, SSG, ISR, CSR|Materi 5, 13|
|Data fetching (padanan `getServerSideProps`, `getStaticProps`, `useFetch`)|Materi 12, 13 (Pages Router sebagai pembanding di Materi 1)|
|API routes (Route Handlers)|Materi 17|
|Image & performance optimization|Materi 22, 23|
|Server Actions|Materi 15, 16|

---

## 🟢 LEVEL 1: FONDASI (Minggu 1-2)

> **Tema**: _Memahami Next.js sebagai framework full-stack di atas React dan membedakan kode server dari kode klien_  
> **Benang Merah**: SPA Vite → rendering hybrid → App Router → layout → Server Component → Client Component  
> **Output**: Halaman katalog statis yang tersusun dari layout bersama, Server Component untuk daftar buku, dan satu Client Component untuk tombol favorit  
> **Fitur Framework yang Dipelajari**: `create-next-app`, App Router, `layout.tsx`, `page.tsx`, `Link`, `next/navigation`, `'use client'`, `'server-only'`, `.env.local`

---

### A. Filosofi & Setup

> 💡 **Mengapa dimulai di sini?** Sebelum menulis kode, Anda perlu memahami apa yang Next.js tambahkan di atas React. Tanpa itu, konsep Server Component akan terlihat seperti kebingungan, bukan kemajuan.

1. `[[1. Filosofi Next.js — Dari SPA ke Rendering Hybrid]]`
    
    - Di SPA (roadmap React), browser mengunduh JavaScript kosong lalu merender seluruh UI. Akibatnya, halaman pertama lambat dan mesin pencari sulit membaca konten.
    - Next.js merender HTML di server, lalu React di browser melanjutkan (hydration). Ada empat mode: statis (SSG), dinamis (SSR), inkremental (ISR), dan klien (CSR).
    - Next.js juga menyediakan routing, bundling, API di sisi server, dan optimasi aset. Anda tidak perlu menyusun semuanya sendiri.
    - Pembanding: Pages Router (sebelum App Router) memakai `getServerSideProps` dan `getStaticProps`. Roadmap ini memakai App Router, yang menjadi standar saat ini.
    - Trade-off: kode server dan kode klien tercampur dalam satu proyek. Ini memberi kekuatan, tetapi menuntut disiplin batas yang jelas.
    - **Padanan tanpa Next.js**: React SPA + server Express terpisah + `renderToString` manual untuk SSR, lalu hydration dikonfigurasi sendiri.
    - **Bahasa dulu**: Server-side rendering pada dasarnya adalah fungsi yang menerima request dan mengembalikan string HTML. Next.js mengotomatiskan proses ini.
    - _Langkah konkret_: Buka halaman SPA dari roadmap React dan lihat HTML awalnya dengan "View Source" (kosong). Bandingkan dengan HTML awal halaman Next.js nanti.
2. `[[2. Instalasi, Setup & Scripts]]`
    
    - Buat project dengan `npx create-next-app@latest perpustakaan-next --typescript --app --eslint`.
    - Pahami isi project: `app/` (routing dan UI), `public/` (aset statis), `next.config.ts`, `tsconfig.json`, dan `package.json`.
    - Script utama: `npm run dev` (development server), `npm run build` (build produksi), `npm run start` (menjalankan hasil build).
    - Turbopack dapat dipakai untuk development dengan `next dev --turbopack`.
    - **Padanan tanpa Next.js**: Menyusun bundler, konfigurasi TypeScript, server SSR, dan script build secara manual.
    - _Langkah konkret_: Jalankan `npm run build`, lalu amati ringkasan route di terminal. Tandai setiap route dengan simbol statis (○) atau dinamis (ƒ) dan jelaskan artinya.
3. `[[3. App Router & File Conventions]]`
    
    - Folder di dalam `app/` menjadi route. `app/books/page.tsx` menghasilkan URL `/books`.
    - File khusus: `layout.tsx` (dibagikan dan tidak dirender ulang saat navigasi), `page.tsx` (UI route), `loading.tsx`, `error.tsx`, `not-found.tsx`, dan `route.ts` (API).
    - Route group `(katalog)` mengelompokkan route tanpa mengubah URL. Folder berawalan `_` adalah private folder dan tidak menjadi route.
    - Colocation: komponen, test, dan utilitas boleh berada di dekat route yang memakainya, selama tidak ada file `page` atau `route` yang tidak diinginkan.
    - **Padanan tanpa Next.js**: Konfigurasi routing manual di React Router (`createBrowserRouter` dengan array route) yang terpisah dari struktur file.
    - _Langkah konkret_: Buat `app/(katalog)/layout.tsx` dan `app/(katalog)/books/page.tsx`. Pastikan URL `/books` tetap tanpa prefix `(katalog)`.
4. `[[4. Konfigurasi & Environment — .env.local, NEXT_PUBLIC_, next.config.ts]]`
    
    - Variabel di `.env.local` hanya tersedia di server secara default. Variabel berawalan `NEXT_PUBLIC_` ikut masuk ke bundle browser.
    - Nilai `NEXT_PUBLIC_` diganti saat build, sehingga perubahan nilai membutuhkan build ulang.
    - `next.config.ts` mengatur perilaku framework: output, header, dan domain gambar eksternal.
    - Validasi env dengan Zod saat startup (`src/lib/env.ts`). Tambahkan `import 'server-only'` agar modul yang berisi secret tidak bisa diimpor ke Client Component.
    - **Padanan tanpa Next.js**: `process.env` yang diakses di mana-mana dan bocor ke bundle jika salah memakai prefix.
    - _Langkah konkret_: Tambahkan `DATABASE_URL` dan `NEXT_PUBLIC_SITE_URL`. Coba impor `env.ts` dari Client Component dan pastikan build gagal. Lalu cari secret di `.next/static` untuk memastikan tidak ada yang bocor.

### B. Server Component & Client Component

> 💡 **Mengapa dimulai di sini?** Setiap file di App Router adalah Server Component secara default. Jika Anda tidak memahami batas ini, hampir setiap error hooks dan error serialisasi akan membingungkan.

5. `[[5. Server Components vs Client Components]]`
    
    - Server Component berjalan di server, bisa `async`, bisa mengakses database dan secret, tetapi tidak bisa memakai `useState`, `useEffect`, atau event handler.
    - Client Component ditandai `'use client'` di baris pertama file. Ia dirender di server untuk HTML awal lalu di-hydrate di browser.
    - Props dari Server Component ke Client Component harus serializable (string, number, object biasa, bukan fungsi).
    - Aturan praktis: jadikan komponen Server Component secara default. Tambahkan `'use client'` hanya pada komponen yang memerlukan interaktivitas, dan usahakan titiknya sekecil mungkin.
    - **Padanan tanpa Next.js**: Semua komponen dirender di browser, sehingga data diambil lewat `useEffect` dan secret harus diletakkan di server Express terpisah.
    - **Bahasa dulu**: Server Component mirip fungsi yang menerima parameter dan menghasilkan string HTML. Bedanya, hasilnya adalah pohon React yang dikirim ke klien.
    - _Langkah konkret_: Buat `BookList` sebagai Server Component yang membaca data dummy, lalu `FavoriteButton` sebagai Client Component dengan `useState`. Coba tambahkan `useState` di `BookList` dan amati error yang muncul.
6. `[[6. Layout, Template & Navigasi]]`
    
    - `layout.tsx` membungkus halaman anak dan dipertahankan saat navigasi di dalam segmen yang sama, sehingga state dan scroll tidak di-reset.
    - `template.tsx` mirip layout, tetapi dibuat ulang setiap navigasi. Gunakan untuk animasi masuk atau reset state.
    - Navigasi dengan `<Link href="/books">` untuk prefetch dan tanpa reload penuh. `useRouter`, `usePathname`, dan `redirect` dari `next/navigation` dipakai di Client Component.
    - Root layout (`app/layout.tsx`) wajib berisi `<html>` dan `<body>`.
    - **Padanan tanpa Next.js**: Mengulang `<header>` dan `<nav>` di setiap halaman, atau membuat komponen Layout manual dengan `children` di React Router.
    - _Langkah konkret_: Buat root layout dengan `Navbar`. Buka `/books`, lalu pindah ke `/books/1`. Pastikan `Navbar` tidak dirender ulang (tambahkan `console.log` sementara untuk membuktikannya).

Benang Merah Bagian A–B: Filosofi → Setup → File conventions → Environment → Batas server dan klien → Layout dan navigasi

---

### 🏗 Checkpoint Level 1

✅ Checklist sebelum lanjut ke Level 2:

PEMAHAMAN:  
├── Bisa menjelaskan perbedaan SSR, SSG, ISR, dan CSR dengan bahasa sendiri  
└── Bisa menjelaskan kapan komponen harus menjadi Client Component dan padanannya tanpa Next.js

FITUR:  
├── Katalog statis tampil dari root layout dan layout katalog  
└── `FavoriteButton` berfungsi sebagai Client Component

KUALITAS:  
├── Hanya komponen yang butuh interaktivitas memakai `'use client'`  
├── Secret tidak muncul di `.next/static` atau di HTML yang dikirim ke browser  
└── `npm run build` berhasil tanpa error

Git: `chore: init next.js app router project with server and client components`

---

## 🟢 LEVEL 2: ROUTING LANJUTAN & UI (Minggu 3-4)

> **Tema**: _Membangun halaman dinamis yang bisa dibagikan lewat URL dan tampil bertahap_  
> **Benang Merah**: Route statis → parameter dinamis → search params → loading bertahap → error per segmen  
> **Output**: Halaman detail `/books/[id]`, katalog dengan pencarian dan pagination di URL, serta loading dan error UI yang terisolasi per segmen  
> **Fitur Framework yang Dipelajari**: Dynamic routes, `params` dan `searchParams` sebagai Promise, `notFound()`, `loading.tsx`, `Suspense`, streaming, `error.tsx`, `global-error.tsx`

---

### C. Routing Dinamis

> 💡 **Mengapa dimulai di sini?** Hampir setiap aplikasi nyata punya halaman detail dan filter. Di Next.js 15, parameter route dan query string bersifat asinkron, dan itu memengaruhi cara Anda menulis setiap halaman.

7. `[[7. Dynamic Routes & Params — [id], [...slug], [[...slug]]]]`
    
    - `app/books/[id]/page.tsx` menangkap segmen URL sebagai parameter. Sejak Next.js 15, `params` adalah Promise, sehingga wajib `await params`.
    - Catch-all `[...slug]` menangkap banyak segmen (`/books/a/b/c`). Optional catch-all `[[...slug]]` juga menangkap root.
    - Parameter tidak valid ditangani dengan `notFound()` atau `redirect()`. Validasi format `id` dengan Zod sebelum query ke database.
    - **Padanan tanpa Next.js**: `router.get('/books/:id', ...)` di Express, atau `useParams()` di React Router ditambah parsing manual untuk tipe data.
    - _Langkah konkret_: Buat `app/books/[id]/page.tsx`. Akses `/books/abc` dan `/books/9999`, lalu pastikan yang tidak valid menampilkan 404 dengan `notFound()`.
8. `[[8. Search Params & Navigasi Berbasis URL]]`
    
    - `searchParams` di `page.tsx` juga Promise di Next.js 15. Filter, pencarian, dan halaman disimpan di URL agar bisa dibagikan dan dipulihkan.
    - Untuk Client Component yang mengubah filter, gunakan `useSearchParams` dan `useRouter().push` atau `<Link>` dengan query string.
    - Pola ini menjaga halaman tetap sebagai Server Component: server membaca URL dan mengambil data, klien hanya mengubah URL.
    - **Padanan tanpa Next.js**: Menyimpan filter di `useState` sehingga hilang saat refresh, atau parsing `window.location.search` secara manual.
    - _Langkah konkret_: Buat katalog `/books?q=laskar&page=2&category=sastra`. Ubah filter lewat UI, refresh halaman, dan pastikan hasil tetap sama.

### D. Loading, Streaming & Error

> 💡 **Mengapa dimulai di sini?** Data dari database butuh waktu. Tanpa loading UI yang tepat, pengguna melihat halaman kosong atau seluruh halaman tertahan karena satu query lambat.

9. `[[9. Loading UI, Suspense & Streaming]]`
    
    - `loading.tsx` otomatis dibungkus `Suspense` oleh Next.js untuk segmen tersebut. HTML bagian yang sudah siap dikirim lebih dulu.
    - Untuk bagian halaman yang lebih granular, bungkus komponen async dengan `<Suspense fallback={...}>` secara manual.
    - Streaming memungkinkan server mengirim HTML secara bertahap. Navbar dan judul tampil langsung, daftar buku menyusul.
    - **Padanan tanpa Next.js**: Menunggu semua data selesai baru mengirim HTML (blocking), atau menampilkan spinner manual dengan flag `isLoading`.
    - _Langkah konkret_: Tambahkan `loading.tsx` di `app/books/`. Buat satu komponen dengan `await new Promise(r => setTimeout(r, 2000))` dan bungkus dengan `Suspense`. Pastikan bagian lain halaman tampil lebih dulu.
10. `[[10. Error Handling, not-found & Error Boundary per Segmen]]`
    
    - `error.tsx` wajib Client Component (`'use client'`) dan menerima `error` serta `reset`. Ia menangkap error di segmen dan turunannya, sementara layout di atasnya tetap berfungsi.
    - `not-found.tsx` menampilkan halaman 404 kustom saat `notFound()` dipanggil.
    - `global-error.tsx` menangkap error di root layout. Ia harus mendefinisikan `<html>` dan `<body>` sendiri.
    - Error di Server Component tidak diteruskan detail aslinya ke klien di produksi (hanya digest). Ini disengaja untuk keamanan.
    - **Padanan tanpa Next.js**: `try/catch` di setiap fungsi fetch dan halaman error global yang mematikan seluruh aplikasi.
    - _Langkah konkret_: Buat komponen yang melempar error di server. Pastikan `error.tsx` menampilkan tombol "Coba lagi", sedangkan navbar tetap berfungsi. Lalu uji dengan `/books/9999` untuk `not-found.tsx`.

Benang Merah Bagian C–D: Route dinamis → URL sebagai state → Streaming bertahap → Error yang terisolasi

---

### 🏗 Checkpoint Level 2

✅ Checklist sebelum lanjut ke Level 3:

PEMAHAMAN:  
├── Bisa menjelaskan mengapa `params` dan `searchParams` di Next.js 15 harus di-`await`  
└── Bisa menjelaskan padanan tanpa Next.js dari streaming (menunggu semua data sebelum mengirim HTML)

FITUR:  
├── Route `/books`, `/books/[id]`, dan 404 kustom berfungsi  
├── Katalog dengan pencarian dan pagination tersimpan di URL  
└── Loading UI dan error UI tampil per segmen

KUALITAS:  
├── Parameter route divalidasi sebelum dipakai  
├── Error di segmen tidak menghancurkan layout di atasnya  
└── Tidak ada detail error internal yang tampil ke pengguna

Git: `feat: add dynamic routes, search params, streaming and error boundaries`

---

## 🟢 LEVEL 3: DATA & RENDERING (Minggu 5-6)

> **Tema**: _Mengambil data dari database di server, memilih strategi rendering, dan mengatur kapan cache diperbarui_  
> **Benang Merah**: Data dummy → Prisma di server → fetching paralel → static vs dynamic → ISR → cache dan revalidasi  
> **Output**: Katalog dan detail buku dari PostgreSQL, halaman detail dirender statis lalu diperbarui dengan ISR, dan cache yang di-revalidate setelah perubahan data  
> **Fitur Framework yang Dipelajari**: Data fetching di Server Component, `generateStaticParams`, route segment config (`dynamic`, `revalidate`), `fetch` dengan opsi `next`, `revalidatePath`, `revalidateTag`, Prisma singleton

---

### E. Data di Server

> 💡 **Mengapa dimulai di sini?** Server Component bisa langsung memanggil database. Ini menghapus kebutuhan endpoint perantara untuk sebagian besar data, tetapi juga menuntut Anda menjaga batas akses data dengan rapi.

11. `[[11. Data Access Layer & Prisma — Singleton untuk Development]]`
    
    - Pisahkan akses database ke `src/data/` (Data Access Layer). Halaman dan komponen memanggil fungsi seperti `getBooks()` dan `getBookById(id)`, bukan `prisma.book.findMany()` langsung.
    - Model Prisma diambil dari roadmap NestJS: `Book`, `Category`, `User`, `Loan`. Jalankan `prisma migrate dev` dan `prisma db seed`.
    - Di development, hot reload dapat membuat banyak instance `PrismaClient` dan menghabiskan koneksi. Gunakan pola singleton yang menyimpan client di `globalThis`.
    - Impor `server-only` di DAL agar tidak ada Client Component yang mengimpornya secara tidak sengaja.
    - **Padanan tanpa Next.js**: Query SQL langsung di setiap handler Express, atau `pg.Pool` yang dibuat ulang di setiap file.
    - _Langkah konkret_: Jalankan PostgreSQL dengan Docker, buat migration, lalu tulis `getBooks({ q, page, category })`. Pastikan `server-only` memunculkan error build jika DAL diimpor dari Client Component.
12. `[[12. Data Fetching di Server Components & Menghindari Waterfall]]`
    
    - Di Server Component, cukup `const books = await getBooks()`. Tidak perlu `useEffect` atau state loading.
    - Waterfall: pemanggilan berurutan yang sebenarnya bisa paralel. Gunakan `Promise.all` untuk data yang tidak saling bergantung.
    - Request yang sama dalam satu render dapat dideduplikasi lewat `React.cache` untuk fungsi yang bukan fetch.
    - Pages Router menggunakan `getServerSideProps`. Di App Router, pola yang sama dilakukan langsung di komponen.
    - **Padanan tanpa Next.js**: `useEffect` + `fetch` di klien, yang menghasilkan waterfall (HTML kosong → JS → fetch → render) dan risiko race condition.
    - _Langkah konkret_: Halaman detail buku memuat buku dan ulasannya secara berurutan (waterfall). Ubah menjadi `Promise.all`, lalu ukur waktu render dengan `console.time` sebelum dan sesudah.

### F. Strategi Rendering & Caching

> 💡 **Mengapa dimulai di sini?** Next.js memutuskan sendiri apakah suatu route dirender statis saat build atau dinamis per request. Anda perlu tahu cara membaca dan mengendalikan keputusan itu.

13. `[[13. Strategi Rendering — Static, Dynamic, ISR]]`
    
    - Static (SSG): route dirender saat build. Contoh: halaman tentang aplikasi. Untuk route dinamis, gunakan `generateStaticParams` agar daftar `id` ditentukan saat build.
    - Dynamic (SSR): route dirender per request. Terjadi otomatis saat route memakai `cookies()`, `headers()`, atau `searchParams`. Dapat dipaksa dengan `export const dynamic = 'force-dynamic'`.
    - ISR: static dengan revalidasi berkala. `export const revalidate = 60` atau `fetch(url, { next: { revalidate: 60 } })`. Halaman lama disajikan sambil dibangun ulang di belakang layar.
    - CSR: bagian yang hanya dirender di browser melalui Client Component. Gunakan untuk widget interaktif, bukan untuk konten utama.
    - Halaman detail buku: static dengan `generateStaticParams` untuk buku populer, dan ISR untuk sisanya.
    - **Padanan tanpa Next.js**: Membangun HTML statis dengan script custom, atau merender ulang setiap request dengan `renderToString` tanpa cache.
    - _Langkah konkret_: Jalankan `npm run build`, lalu cek ringkasan route. Ubah `revalidate` dari 60 menjadi 10, ubah buku baru di database, dan amati kapan perubahan muncul di halaman.
14. `[[14. Caching & Revalidation — Data Cache, revalidatePath, revalidateTag]]`
    
    - Next.js 15 mengubah default: `fetch` tidak di-cache secara default. Opt-in dengan `cache: 'force-cache'` atau `next: { revalidate }`.
    - Tag: `fetch(url, { next: { tags: ['books'] } })` lalu `revalidateTag('books')` dari Server Action atau Route Handler setelah data berubah.
    - `revalidatePath('/books')` membersihkan cache untuk path tertentu. Pilih tag jika banyak halaman bergantung pada data yang sama.
    - Full Route Cache menyimpan hasil render route statis. Ia dibersihkan oleh revalidasi dan saat deploy baru.
    - Pahami batasnya: cache di level data dan route berbeda. Pastikan Anda tahu layer mana yang sedang di-cache saat debugging.
    - **Padanan tanpa Next.js**: Redis atau objek `Map` manual dengan TTL dan logika invalidasi yang ditulis sendiri di setiap tempat.
    - _Langkah konkret_: Tandai data buku dengan tag `books`. Ubah judul buku lewat script, panggil `revalidateTag` dari route handler sementara, dan pastikan halaman katalog berubah tanpa menunggu waktu revalidasi habis.

Benang Merah Bagian E–F: Database di server → Fetching tanpa waterfall → Pilihan rendering → Cache yang dikendalikan secara eksplisit

---

### 🏗 Checkpoint Level 3

✅ Checklist sebelum lanjut ke Level 4:

PEMAHAMAN:  
├── Bisa menjelaskan perbedaan static, dynamic, dan ISR beserta pemicunya  
└── Bisa menjelaskan padanan tanpa Next.js dari caching (cache manual dan invalidasi manual)

FITUR:  
├── Katalog dan detail buku membaca data dari PostgreSQL  
├── Halaman detail memakai `generateStaticParams` dan ISR  
└── Perubahan data dapat memicu revalidasi cache

KUALITAS:  
├── Semua query berada di DAL, bukan di komponen  
├── `server-only` mencegah DAL terimpor ke klien  
├── Tidak ada waterfall yang bisa diparalelkan  
└── Route hasil build sesuai harapan (○ statis, ƒ dinamis)

Git: `feat: add prisma data layer, rendering strategies and cache revalidation`

---

## 🟢 LEVEL 4: INTERAKSI, AUTENTIKASI & OTORISASI (Minggu 7-8)

> **Tema**: _Mengubah data dari UI dengan aman, lalu membatasi siapa yang boleh melakukan apa_  
> **Benang Merah**: Form tanpa JavaScript → Server Action → validasi → feedback → Route Handler → session → middleware → otorisasi di data layer  
> **Output**: Peminjaman dan pengembalian lewat Server Action, login dengan session cookie, dashboard admin yang dilindungi, dan API JSON untuk integrasi  
> **Fitur Framework yang Dipelajari**: Server Actions (`'use server'`), `useActionState`, `useFormStatus`, `useOptimistic`, Route Handlers, `cookies()`, `redirect()`, `middleware.ts`, `revalidatePath`

---

### G. Mutasi & API

> 💡 **Mengapa dimulai di sini?** Setelah data bisa dibaca, aplikasi harus bisa mengubah data. Server Actions memungkinkan form bekerja bahkan sebelum JavaScript dimuat, sehingga ini salah satu fitur paling penting di Next.js.

15. `[[15. Server Actions — Form, Validasi, Revalidasi]]`
    
    - Fungsi dengan `'use server'` dapat dipanggil dari form (`<form action={createLoan}>`) atau dari Client Component. Next.js membuat endpoint POST tersembunyi untuknya.
    - Anggap setiap Server Action sebagai endpoint publik. Selalu validasi `FormData` dengan Zod, cek autentikasi, lalu cek otorisasi sebelum mengubah data.
    - Setelah mutasi sukses, panggil `revalidatePath` atau `revalidateTag` agar data yang di-cache ikut diperbarui, lalu `redirect` jika perlu.
    - Form tetap bekerja tanpa JavaScript (progressive enhancement), karena form mengirim POST biasa.
    - **Padanan tanpa Next.js**: Membuat endpoint POST di Express, mengatur `fetch` di klien, memparsing body, dan menangani redirect serta refresh data secara manual.
    - _Langkah konkret_: Buat `createBook` sebagai Server Action dengan Zod. Kirim form dengan judul kosong dan pastikan error validasi kembali ke form. Kirim form valid dan pastikan katalog menampilkan buku baru.
16. `[[16. Feedback Mutasi — useActionState, useFormStatus, useOptimistic]]`
    
    - `useActionState(action, initialState)` mengembalikan state hasil action dan fungsi aksi baru. Cocok untuk menampilkan error validasi.
    - `useFormStatus()` (dari `react-dom`) memberi tahu tombol submit apakah form sedang dikirim. Harus berada di komponen anak dari `<form>`.
    - `useOptimistic` menampilkan hasil yang diharapkan sebelum server merespons, lalu menyesuaikannya jika gagal. Gunakan untuk aksi cepat seperti favorit.
    - **Padanan tanpa React/Next.js**: Flag `isSubmitting` manual, `setErrors` yang diisi dari respons fetch, dan UI yang dipaksa menunggu.
    - _Langkah konkret_: Ubah form tambah buku memakai `useActionState`. Tampilkan tombol "Menyimpan..." dengan `useFormStatus`. Tambahkan tombol pinjam dengan `useOptimistic` dan simulasikan kegagalan untuk melihat rollback.
17. `[[17. Route Handlers — API untuk Integrasi Eksternal]]`
    
    - `app/api/books/route.ts` mengekspor fungsi `GET`, `POST`, dan lainnya. Ia menerima `Request` standar Web API dan mengembalikan `Response`.
    - Gunakan Route Handler untuk API yang dikonsumsi pihak lain, webhook, atau klien mobile. Untuk mutasi dari halaman sendiri, Server Action biasanya cukup.
    - Sejak Next.js 15, `GET` Route Handler tidak di-cache secara default. Set `export const dynamic = 'force-static'` jika ingin di-cache.
    - Route Handler dengan parameter: `params` juga Promise (`{ params }: { params: Promise<{ id: string }> }`).
    - **Padanan tanpa Next.js**: Server Express terpisah dengan `app.get('/api/books', ...)`, CORS, dan deployment sendiri.
    - _Langkah konkret_: Buat `GET /api/books?q=` yang mengembalikan JSON dan `GET /api/books/[id]` yang mengembalikan 404 untuk id yang tidak ada. Uji dengan `curl -i`.

### H. Autentikasi & Proteksi

> 💡 **Mengapa dimulai di sini?** Autentikasi menyentuh cookie, hashing, database, dan middleware sekaligus. Ini paling mudah dipahami setelah Server Action dan Route Handler sudah dikuasai.

18. `[[18. Autentikasi — Register, Login, Session Cookie]]`
    
    - Password di-hash dengan `scrypt` (atau bcrypt). Jangan simpan plaintext.
    - Session: buat token acak dengan `crypto.randomBytes(32)`, simpan **hash** token di tabel `Session` (sehingga kebocoran database tidak langsung membocorkan session), dan kirim token mentah ke browser sebagai cookie.
    - Cookie: `httpOnly` (tidak bisa dibaca JavaScript), `secure` di produksi, `sameSite: 'lax'`, dan masa berlaku yang jelas.
    - Cookie hanya bisa di-set di Server Action atau Route Handler, bukan di Server Component. Gunakan `await cookies()` untuk membacanya (Next.js 15).
    - Logout menghapus session dari database dan menghapus cookie.
    - **Padanan tanpa Next.js**: Membaca header `Cookie` secara manual, memparsingnya, dan menulis `Set-Cookie` dengan string yang rawan salah atribut.
    - _Langkah konkret_: Buat register dan login sebagai Server Action. Periksa di DevTools bahwa cookie bertanda `HttpOnly`. Periksa database bahwa token yang tersimpan adalah hash, bukan token mentah.
19. `[[19. Request Lifecycle & Middleware — Pemeriksaan Cepat dan Batasannya]]`
    
    - Urutan kira-kira: request masuk → `middleware.ts` (jika cocok `matcher`) → route (static cache, Route Handler, atau render) → response.
    - Middleware cocok untuk pemeriksaan ringan: apakah cookie session ada, redirect dari path lama, atau header tambahan.
    - Batasan penting: middleware bukan lapisan keamanan utama. Verifikasi session yang sebenarnya dilakukan di DAL atau Server Action. Ada laporan kerentanan bypass middleware di beberapa versi Next.js, sehingga pertahanan tidak boleh bergantung padanya saja.
    - Pola yang aman: middleware mengarahkan pengguna tanpa cookie ke `/login`, sedangkan `requireUser()` di halaman admin tetap memverifikasi session ke database.
    - **Padanan tanpa Next.js**: Rantai `app.use((req, res, next) => ...)` di Express, yang dijalankan untuk semua route tanpa filter path yang rapi.
    - _Langkah konkret_: Tambahkan `middleware.ts` dengan `matcher: ['/admin/:path*']`. Hapus cookie di browser lalu buka `/admin`, pastikan diarahkan ke login. Lalu tambahkan cookie palsu dan pastikan halaman admin tetap menolak lewat `requireUser()`.
20. `[[20. Otorisasi — Role Admin & Verifikasi di Data Layer]]`
    
    - Role disimpan di tabel `User` (`admin` atau `member`). Fungsi `requireRole('admin')` di DAL memeriksa session dan role sebelum mengembalikan data.
    - Halaman admin, Server Action admin, dan Route Handler admin semuanya memanggil fungsi yang sama. Dengan begitu, pengecekan tidak bisa terlewat.
    - Pisahkan respons: 401 (belum login) untuk Route Handler, dan redirect ke login untuk halaman. Untuk akses ditolak, gunakan 403 atau `forbidden()` dari `next/navigation` jika tersedia di versi Anda.
    - Sembunyikan tombol admin di UI sebagai kenyamanan, tetapi jangan pernah menganggapnya sebagai keamanan.
    - **Padanan tanpa Next.js**: `if (user.role !== 'admin') return res.status(403)` yang ditulis ulang di setiap handler dan sering terlewat.
    - _Langkah konkret_: Login sebagai member, lalu panggil Server Action `deleteBook` dari konsol browser dengan id buku. Pastikan action menolak dan database tidak berubah.

Benang Merah Bagian G–H: Form sebagai mutasi → Feedback ke pengguna → API untuk pihak lain → Session yang aman → Middleware sebagai pemeriksaan cepat → Otorisasi di data layer

---

### 🏗 Checkpoint Level 4

✅ Checklist sebelum lanjut ke Level 5:

PEMAHAMAN:  
├── Bisa menjelaskan mengapa Server Action harus dianggap endpoint publik  
└── Bisa menjelaskan padanan tanpa Next.js dari session cookie dan middleware

FITUR:  
├── Peminjaman dan pengembalian berfungsi lewat Server Action  
├── Register, login, dan logout berfungsi  
├── `GET /api/books` mengembalikan JSON  
└── Dashboard admin hanya dapat diakses role admin

KUALITAS:  
├── Setiap Server Action memvalidasi input dengan Zod  
├── Setiap Server Action dan halaman admin memanggil pengecekan otorisasi  
├── Token session disimpan dalam bentuk hash dan cookie bertanda `httpOnly`  
└── Middleware tidak menjadi satu-satunya pengecekan akses

Git: `feat: add server actions, route handlers, session auth and role-based access`

---

## 🟢 LEVEL 5: KUALITAS — SEO, PERFORMA, KEAMANAN, TESTING (Minggu 9-10)

> **Tema**: _Membuat aplikasi mudah ditemukan, cepat, aman, dan terbukti benar_  
> **Benang Merah**: Metadata → SEO teknis → aset yang dioptimasi → bundle yang ringan → keamanan header dan input → observability → testing  
> **Output**: Metadata dinamis per halaman, sitemap dan robots, gambar serta font yang dioptimasi, header keamanan dengan CSP, logging error, dan suite test  
> **Fitur Framework yang Dipelajari**: `metadata`, `generateMetadata`, `sitemap.ts`, `robots.ts`, `next/image`, `next/font`, `next/script`, `next/dynamic`, `headers()` di `next.config.ts`, `instrumentation.ts`

---

### I. Metadata & SEO

21. `[[21. Metadata, SEO & Sitemap — generateMetadata, opengraph, robots, sitemap]]`
    - `export const metadata` untuk halaman statis. `generateMetadata({ params })` untuk halaman dinamis yang judulnya bergantung pada data buku.
    - Open Graph dan Twitter Card untuk pratinjau tautan di media sosial. `opengraph-image.tsx` dapat menghasilkan gambar dinamis dengan `ImageResponse`.
    - `app/sitemap.ts` dan `app/robots.ts` menghasilkan file XML dan teks secara otomatis dari data.
    - Canonical URL mencegah konten duplikat. Gunakan `metadataBase` dari `NEXT_PUBLIC_SITE_URL`.
    - **Padanan tanpa Next.js**: Menulis `<head>` manual di setiap HTML, membuat `sitemap.xml` dengan script, dan lupa memperbarui title saat data berubah.
    - _Langkah konkret_: Tambahkan `generateMetadata` di halaman detail buku dengan judul dan deskripsi dari database. Buka `/sitemap.xml` dan pastikan semua buku tercantum. Validasi pratinjau tautan dengan alat Open Graph.

### J. Performa Aset

22. `[[22. Optimasi Gambar, Font & Script — next/image, next/font, next/script]]`
    
    - `next/image` menghasilkan ukuran dan format yang tepat, lazy loading secara default, dan mencegah layout shift jika `width` dan `height` diset. Gunakan `priority` untuk gambar di atas lipatan (above the fold).
    - Gambar eksternal harus didaftarkan di `images.remotePatterns` pada `next.config.ts`.
    - `next/font/google` mengunduh font saat build dan menyajikannya dari domain yang sama, sehingga tidak ada request tambahan ke pihak ketiga.
    - `next/script` mengatur kapan script pihak ketiga dimuat (`beforeInteractive`, `afterInteractive`, `lazyOnload`).
    - **Padanan tanpa Next.js**: `<img>` tanpa ukuran dan tanpa lazy loading, font dari CDN yang memperlambat render, dan `<script>` tag yang memblokir.
    - _Langkah konkret_: Ganti cover buku dengan `next/image`. Ukur Largest Contentful Paint di Lighthouse sebelum dan sesudah, lalu catat hasilnya.
23. `[[23. Bundle, Dynamic Import & Analisis Performa]]`
    
    - Server Component tidak menambah ukuran bundle klien. Ini alasan utama memindahkan logika berat ke server.
    - `next/dynamic` untuk memuat Client Component berat secara lazy, misalnya grafik di dashboard admin. Opsi `ssr: false` hanya jika benar-benar diperlukan.
    - Analisis bundle dengan `@next/bundle-analyzer`. Cari dependency besar di Client Component dan pindahkan ke server bila memungkinkan.
    - Ukur dengan Lighthouse dan Web Vitals (LCP, INP, CLS) pada build produksi, bukan `npm run dev`.
    - **Padanan tanpa Next.js**: Semua JavaScript dimuat di awal, termasuk library grafik untuk halaman admin yang jarang dibuka.
    - _Langkah konkret_: Pindahkan grafik statistik admin ke `next/dynamic`. Jalankan analisis bundle dan catat ukuran chunk halaman katalog sebelum dan sesudah.

### K. Keamanan & Observability

24. `[[24. Keamanan Next.js — Secret, Header, CSP, Input Tidak Dipercaya]]`
    
    - Secret hanya ada di server dan di DAL dengan `server-only`. Periksa hasil build dengan mencari secret di `.next/`.
    - Header keamanan di `next.config.ts` (`headers()`): `X-Content-Type-Options`, `Referrer-Policy`, `Strict-Transport-Security` (di HTTPS), dan `X-Frame-Options` atau `frame-ancestors`.
    - Content Security Policy: Next.js mendukung nonce untuk script inline. Hindari `unsafe-eval` dan batasi sumber script. Uji CSP di browser karena kesalahan kebijakan akan memblokir aset tanpa pesan jelas.
    - XSS: React meng-escape JSX secara default. Hati-hati dengan `dangerouslySetInnerHTML` dan `href` dari input pengguna (`javascript:`).
    - Server Action dan Route Handler: validasi semua input, batasi ukuran body, dan terapkan rate limit untuk login (in-memory untuk latihan, Redis untuk produksi).
    - **Padanan tanpa Next.js**: Mengatur header satu per satu di setiap response, atau membiarkan secret tercampur di kode klien.
    - _Langkah konkret_: Coba simpan judul buku berisi `<img src=x onerror=alert(1)>` lalu pastikan tampil sebagai teks. Kirim 20 request login salah dalam semenit dan pastikan respons 429.
25. `[[25. Logging, Error Reporting & instrumentation.ts]]`
    
    - `instrumentation.ts` dengan fungsi `register()` dijalankan sekali saat server start. Cocok untuk inisialisasi logger, OpenTelemetry, atau validasi env.
    - `onRequestError` (tersedia di versi terbaru Next.js) dapat dipakai untuk mencatat error server secara terpusat. Periksa dokumentasi versi Anda.
    - Logger terstruktur (JSON) ke stdout. Jangan pernah mencatat password, token, atau cookie.
    - Error boundary di Client Component dapat mengirim error ke layanan seperti Sentry, dari `error.tsx` lewat `useEffect`.
    - **Padanan tanpa Next.js**: `console.log` yang tersebar, dan error di produksi hanya terlihat di terminal server.
    - _Langkah konkret_: Pasang logger di `instrumentation.ts`. Picu error di Server Component dan pastikan muncul sebagai log JSON dengan path dan waktu, tanpa data sensitif.

### L. Testing

26. `[[26. Testing — Vitest, React Testing Library, Playwright]]`
    - Unit test untuk fungsi murni (validator Zod, formatter, helper otorisasi) dengan Vitest.
    - Client Component diuji dengan React Testing Library, seperti di roadmap React.
    - Server Component async sulit diuji dengan unit test. Dokumentasi Next.js menyarankan E2E untuk kasus ini. Uji DAL dengan database test terpisah.
    - E2E dengan Playwright: alur register → login → pinjam buku → lihat riwayat, dan akses admin ditolak untuk member.
    - Piramida: banyak unit untuk logika, sedikit komponen untuk UI interaktif, dan E2E untuk alur penuh.
    - **Padanan tanpa test runner**: Mengklik manual setiap kali setelah perubahan, atau `console.log` di server untuk memeriksa hasil.
    - _Langkah konkret_: Tulis unit test untuk skema Zod pendaftaran. Tulis E2E Playwright untuk alur login → pinjam buku, dan satu test yang memastikan member tidak bisa membuka `/admin`.

Benang Merah Bagian I–L: Halaman ditemukan → Aset ringan → Keamanan berlapis → Error terlihat → Perilaku terbukti dengan test

---

### 🏗 Checkpoint Level 5

✅ Checklist sebelum lanjut ke Level 6:

PEMAHAMAN:  
├── Bisa menjelaskan mengapa Server Component mengurangi ukuran bundle klien  
└── Bisa menjelaskan padanan tanpa Next.js dari metadata dan optimasi gambar

FITUR:  
├── Metadata dinamis tampil di halaman detail buku  
├── `/sitemap.xml` dan `/robots.txt` berfungsi  
└── E2E login → pinjam berjalan hijau

KUALITAS:  
├── Header keamanan dan CSP aktif tanpa memblokir aset penting  
├── Tidak ada secret di `.next/` hasil build  
├── Log error tidak memuat data sensitif  
└── Lighthouse performa minimal 90 pada halaman katalog (mobile)

Git: `test: add seo metadata, performance optimizations, security headers and e2e tests`

---

## 🟢 LEVEL 6: BUILD, DEPLOYMENT & EKOSISTEM (Minggu 11-12)

> **Tema**: _Membawa aplikasi full-stack ke pengguna nyata dan memahami pilihan arsitektur serta ekosistem yang lebih luas_  
> **Benang Merah**: Build produksi → output yang tepat → deploy (Vercel atau container) → CI/CD → pola desain → ekosistem  
> **Output**: Aplikasi terdeploy dengan database produksi, pipeline CI/CD hijau, dan dokumentasi keputusan arsitektur (rendering, cache, auth)  
> **Fitur Framework yang Dipelajari**: `output: 'standalone'`, `next start`, environment production, Dockerfile multi-stage, `prisma migrate deploy`, Vercel (opsional), GitHub Actions

---

### M. Build & Deployment

27. `[[27. Build & Output — next build, standalone, Environment Production]]`
    
    - `next build` menghasilkan `.next/` berisi server, aset statis, dan manifest route.
    - `output: 'standalone'` di `next.config.ts` menghasilkan folder `.next/standalone` yang berisi hanya dependency yang dibutuhkan, cocok untuk container.
    - Pastikan `NEXT_PUBLIC_*` dan `DATABASE_URL` diset untuk production. Ingat bahwa `NEXT_PUBLIC_*` diganti saat build, sehingga harus tersedia saat build.
    - Jalankan `prisma migrate deploy` sebagai langkah terpisah sebelum server start, bukan saat build.
    - **Padanan tanpa Next.js**: Menyalin seluruh folder proyek termasuk `node_modules` dev ke server dan menjalankannya dengan `ts-node`.
    - _Langkah konkret_: Set `output: 'standalone'`, jalankan `npm run build`, lalu jalankan `node .next/standalone/server.js` dengan env production. Pastikan aset statis tetap tampil (ingat salin `public` dan `.next/static` jika perlu).
28. `[[28. Deploy — Vercel, Node Server, atau Docker]]`
    
    - Opsi mudah: Vercel dengan koneksi ke repository GitHub. Atur env di dashboard, jangan commit `.env.local`.
    - Opsi container: Dockerfile multi-stage (stage `deps`, `builder`, `runner`), user non-root, dan `docker compose` untuk app dan PostgreSQL.
    - Catatan self-hosting: cache ISR dan data cache disimpan di filesystem atau memori secara default. Untuk banyak instance, perlu cache handler bersama (mis. Redis). Pertimbangkan ini sebelum scaling horizontal.
    - Pastikan CORS dan domain di `NEXT_PUBLIC_SITE_URL` sesuai dengan domain produksi.
    - **Padanan tanpa Next.js**: SSH ke server, `git pull`, `npm install`, `npm run build`, lalu restart proses secara manual setiap deploy.
    - _Langkah konkret_: Deploy ke Vercel atau jalankan container dengan `docker compose up --build`. Buka halaman detail buku langsung lewat URL (bukan navigasi), dan pastikan halaman tampil dan cookie login berfungsi di HTTPS.
29. `[[29. CI/CD — GitHub Actions untuk Lint, Type-check, Test, Build & Deploy]]`
    
    - Workflow: `npm ci` → lint (ESLint) → `tsc --noEmit` → test (Vitest) → build → E2E (Playwright dengan database test sebagai service container) → deploy hanya dari `main`.
    - Simpan secret di GitHub Secrets dan variabel di GitHub Variables, bukan di repository.
    - Jalankan `prisma migrate deploy` di job deploy, sebelum atau sesudah rilis sesuai strategi Anda, dan pastikan migrasi bersifat backward compatible.
    - Gagal di tahap mana pun harus menghentikan deploy.
    - **Padanan tanpa otomasi**: Menjalankan semua langkah secara manual sebelum setiap rilis dan berharap tidak ada yang terlewat.
    - _Langkah konkret_: Buat `.github/workflows/ci.yml`. Buat pull request dengan satu test yang sengaja gagal dan pastikan merge diblokir.

### N. Pola Desain & Ekosistem

30. `[[30. Pola Desain & Ekosistem Next.js — Pilihan Arsitektur dan Arah Lanjut]]`
    - Pola yang sudah Anda bangun: Data Access Layer, Server Action sebagai endpoint terkontrol, komposisi Server dan Client Component, dan pemisahan pengecekan otorisasi.
    - Pilihan rendering per halaman: tidak semua halaman perlu SSR atau ISR. Tentukan berdasarkan kebutuhan data dan frekuensi perubahan.
    - Ekosistem: Auth.js (NextAuth) untuk autentikasi siap pakai dengan provider OAuth, Prisma atau Drizzle untuk data, shadcn/ui atau Radix UI untuk komponen aksesibel, Tailwind CSS (roadmap terpisah), dan Vitest serta Playwright untuk testing.
    - Fitur yang masih berkembang: Partial Prerendering, Cache Components (`use cache`), dan Turbopack. Periksa status stabilnya di dokumentasi resmi sebelum dipakai di produksi.
    - Kapan memakai Next.js: aplikasi publik yang butuh SEO dan full-stack dalam satu proyek. Kapan memakai alternatif: dashboard internal tanpa SEO (SPA dengan Vite cukup), atau aplikasi yang sangat bergantung pada server terpisah.
    - **Padanan tanpa ekosistem**: Membangun ulang sistem auth, cache, dan optimasi aset dari nol di setiap proyek.
    - _Langkah konkret_: Ganti autentikasi manual dengan Auth.js untuk satu provider (mis. GitHub). Bandingkan jumlah kode, kemudahan rotasi secret, dan keamanan default dengan implementasi manual dari Level 4.

Benang Merah Bagian M–N: Build → Deploy → Otomatisasi → Keputusan arsitektur → Ekosistem

---

### 🏗 Checkpoint Level 6 — Proyek Akhir

✅ Checklist penyelesaian roadmap:

PEMAHAMAN:  
├── Bisa menjelaskan kapan memakai SSG, SSR, ISR, atau CSR untuk setiap halaman  
└── Bisa menjelaskan padanan tanpa Next.js untuk routing, data fetching, dan autentikasi

FITUR:  
├── Seluruh fitur (katalog, detail, auth, peminjaman, admin, API) berjalan di produksi  
├── Deep link ke halaman dalam tampil dengan benar  
└── Database produksi termigrasi dan terisi data awal

KUALITAS:  
├── Pipeline CI/CD hijau (lint, type-check, test, build, E2E, deploy)  
├── Tidak ada secret di repository, bundle klien, atau `.next/static`  
└── Dokumentasi keputusan rendering dan caching tersedia di README

Git: `ci: add github actions pipeline and production deployment for next.js`

---

## 🎓 Penutup

Setelah menyelesaikan roadmap ini, Anda sudah bisa membangun aplikasi full-stack dengan Next.js yang ramah SEO, aman, dan siap produksi. Langkah lanjutan yang disarankan:

- Pelajari **Partial Prerendering** dan **Cache Components** saat fiturnya sudah stabil di versi yang Anda pakai.
- Pelajari **Auth.js** secara mendalam, termasuk OAuth dan database session adapter.
- Bandingkan dengan **Remix (React Router framework mode)** atau **Astro** untuk memahami trade-off arsitektur lain.
- Perdalam **observability** dengan OpenTelemetry dan metrik Web Vitals dari pengguna nyata.

---

## 📚 File Terkait

- `Format Roadmap.md` — struktur umum dan roadmap bahasa.
- `Format Roadmap Framework.md` — ketentuan penyusunan roadmap framework (dipakai untuk roadmap ini).
- `Format Roadmap Tool & Teknologi.md` — roadmap tool/teknologi non-bahasa (Git, Docker, HTML/CSS).
- `Format Penjelasan Materi.md` — panduan menulis materi tiap poin.
- `Format Pembuatan Project.md` — menyusun roadmap project.
- `Roadmap React.md` — dasar React yang menjadi prasyarat.
- `Roadmap NestJS.md` — backend alternatif dengan skema data yang sama.

---

Catatan: Versi yang dipakai adalah Next.js 15 (App Router), React 19, Prisma 6, dan Node.js 22 LTS. Next.js berkembang cepat, dan beberapa fitur (Cache Components, Partial Prerendering, serta konvensi middleware) dapat berubah di versi mendatang. Periksa dokumentasi resmi di nextjs.org sebelum mengikuti langkah yang melibatkan API spesifik versi.