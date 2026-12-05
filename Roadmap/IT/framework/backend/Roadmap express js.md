# 🗺️ Roadmap Express.js: Membangun REST API Siap Produksi

## Filosofi Roadmap Ini

> **"Express tidak memberitahumu cara membangun aplikasi — ia memberimu alat, dan kamu yang memutuskan arsitekturnya."** — Express adalah framework _minimalist & unopinionated_. Berbeda dari Laravel/NestJS yang punya struktur ketat, Express memberi kebebasan penuh. Kebebasan ini powerful tapi berbahaya tanpa disiplin — roadmap ini mengajarkan disiplin itu lewat satu aplikasi nyata yang tumbuh dari server 5 baris menjadi REST API siap deploy.

### Prinsip Desain

- **Satu Aplikasi, Tumbuh Bersama**: _Perpustakaan Digital API_ — dari `app.get('/')` sederhana (Level 1) → CRUD buku dengan database (Level 3) → sistem peminjaman dengan auth & role (Level 4) → REST API lengkap dengan caching & testing (Level 5-6) → live ter-deploy (Level 7).
- **Bahasa Dulu, Framework Kemudian**: Roadmap ini **mengasumsikan JavaScript (ES6+) dan dasar Node.js** (module system, `require`/`import`, async/await, Promise, event loop, npm) sudah dikuasai. Tidak ada pengulangan sintaks JS di sini.
- **Security dari Hari Pertama**: Validasi input, hashing password, dan environment variable sudah diperkenalkan sejak Level 1-4, bukan ditumpuk di akhir sebagai "bab tambahan".
- **Benang Merah Eksplisit**: Setiap level menjawab pertanyaan "apa yang tadinya manual di Node.js murni, dan bagaimana Express menyederhanakannya?"

### Prasyarat Sebelum Memulai

text

```
Sebelum roadmap framework ini, pastikan sudah:
├── Menyelesaikan Roadmap JavaScript — khususnya materi 1-21
├── Menguasai dasar Node.js: module system, npm/package.json, async/await, event loop, 
│   http module bawaan (createServer)
├── Terpasang Node.js (v20+) & npm, serta editor + Postman/Thunder Client
└── Pengetahuan dasar: HTTP (method, status code, header), REST, dasar Git, dasar database 
    (SQL atau NoSQL salah satu)
```

### Spesifikasi Aplikasi

|Aspek|Keterangan|
|---|---|
|Nama Aplikasi|**Perpustakaan Digital API** (Library Management REST API)|
|Deskripsi|REST API untuk mengelola koleksi buku, anggota, dan transaksi peminjaman/pengembalian, dengan role admin & anggota.|
|Fitur Utama|CRUD buku & kategori, registrasi/login anggota, peminjaman & pengembalian buku, role admin vs anggota, pencarian & pagination, riwayat peminjaman.|
|Tech Stack|Express.js 5, Node.js 20+, MongoDB + Mongoose (ODM), JWT, Jest + Supertest, Redis (caching opsional)|
|Target Akhir|API terdokumentasi, teruji, aman, dan ter-deploy di VPS/cloud (Railway/Render) dengan CI/CD dasar|

---

## 📋 Gambaran Besar — Apa yang Akan Dibangun

text

```
Level 1: Fondasi — filosofi, instalasi, struktur folder, konfigurasi, routing dasar
     ↓
Level 2: Middleware, Controller, Request/Response, Templating dasar
     ↓
Level 3: Data — MongoDB, Mongoose, Model, Relasi, Service Layer
     ↓
Level 4: Validasi, Autentikasi (JWT), Otorisasi (role-based)
     ↓
Level 5: REST API lanjutan — error handling global, logging, caching
     ↓
Level 6: Testing, Keamanan menyeluruh, Performa
     ↓
Level 7: Build & Deployment, Design Pattern & Ekosistem
```

---

## 🟢 LEVEL 1: Fondasi Express (Minggu 1-2)

> **Tema**: _Dari `http.createServer` manual ke server Express pertama_  
> **Benang Merah**: Instalasi → struktur folder → konfigurasi env → routing dasar → server menyala  
> **Output**: Server Express berjalan, merespons beberapa route dasar `/books` (masih data dummy array)  
> **Fitur Framework yang Dipelajari**: Setup project, struktur direktori, `.env`, routing dasar, `express.Router()`

---

### A. Filosofi & Instalasi

> 💡 **Mengapa dimulai di sini?** Sebelum menulis satu baris route pun, kamu harus paham _kenapa_ Express dipilih dibanding `http` bawaan Node, dan bagaimana cara menginstalnya dengan benar.

1. `[[1. Filosofi Express.js — Minimalist & Unopinionated]]`
    
    - Masalah yang dipecahkan: menulis server HTTP murni di Node itu verbose (parsing URL, body, routing manual).
    - Prinsip: Express hanya menyediakan _routing + middleware layer_, tidak memaksa struktur ORM/folder seperti Laravel.
    - Trade-off: fleksibel tapi butuh disiplin tim untuk konsistensi struktur.
    - **Padanan di bahasa native**: di Node murni kamu harus `http.createServer((req, res) => {...})` lalu parsing `req.url` manual dengan `url.parse()`.
    - _Langkah konkret_: baca dokumentasi resmi Express, bandingkan contoh server Node murni vs Express side-by-side.
2. `[[2. Instalasi & Setup Project Express]]`
    
    - `npm init -y`, `npm install express`, `npm install -D nodemon`.
    - Konvensi `package.json` scripts: `dev`, `start`.
    - **Padanan di bahasa native**: tanpa Express, kamu cukup `node server.js` tanpa dependency tambahan — tapi semua fitur routing/middleware harus ditulis sendiri.
    - _Langkah konkret_: `npm init -y && npm install express && npm install -D nodemon`, buat `server.js` dengan `app.listen(3000)`.
3. `[[3. Struktur Direktori & Konvensi Express]]`
    
    - Express **tidak punya struktur baku** — ini konvensi komunitas: `routes/`, `controllers/`, `models/`, `middlewares/`, `config/`, `services/`.
    - Mengapa dipisah: single responsibility, memudahkan testing.
    - **Padanan di bahasa native**: tanpa konvensi, semua kode numpuk di satu file `server.js` (anti-pattern "fat file").
    - _Langkah konkret_: buat folder `src/{routes,controllers,models,middlewares,config,services}`.

### B. Konfigurasi & Routing Dasar

> 💡 **Mengapa di sini?** Sebelum membuat route sungguhan, kamu harus bisa memisahkan konfigurasi (port, DB url) dari kode, dan paham cara Express mendaftarkan route.

4. `[[4. Konfigurasi & Environment Variable]]`
    
    - `.env`, package `dotenv`, `process.env`, pemisahan config per environment (`development`/`production`).
    - **Padanan di bahasa native**: tanpa dotenv, konfigurasi biasanya di-hardcode atau diset manual lewat `export VAR=value` di terminal setiap kali run.
    - _Langkah konkret_: `npm install dotenv`, buat `.env` berisi `PORT=3000`, load dengan `require('dotenv').config()`.
5. `[[5. Routing Dasar — app.get, app.post, Parameter & Query]]`
    
    - `app.get('/books', handler)`, route parameter `:id`, query string `req.query`.
    - **Padanan di bahasa native**: di Node murni, routing dilakukan dengan if-else/switch berdasarkan `req.url` dan `req.method` — cepat jadi kacau saat route bertambah.
    - _Langkah konkret_: buat endpoint `GET /books`, `GET /books/:id`, `GET /books?search=...` dengan data array dummy.
6. `[[6. Route Grouping dengan express.Router()]]`
    
    - Modularisasi route per resource, `app.use('/books', bookRouter)`.
    - **Padanan di bahasa native**: tanpa Router, semua route didefinisikan di file utama — tidak scalable.
    - _Langkah konkret_: pindahkan route `/books` ke `routes/book.routes.js`, import ke `server.js`.
7. `[[7. app.listen & Server Lifecycle]]`
    
    - Port binding, graceful start, dasar `process.on('SIGTERM')` untuk nanti (deployment).
    - **Padanan di bahasa native**: `http.createServer().listen(port)` — konsepnya sama, Express hanya membungkusnya.
    - _Langkah konkret_: jalankan `npm run dev`, uji dengan Postman semua endpoint yang sudah dibuat.

---

### 🏗️ Checkpoint Level 1

✅ Checklist sebelum lanjut ke Level 2:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa Express disebut "unopinionated" dibanding Laravel/NestJS
├── Bisa jelaskan padanan routing manual di Node http murni
└── Bisa jelaskan fungsi tiap folder dalam struktur project

FITUR:
├── GET /books mengembalikan daftar buku (dummy)
├── GET /books/:id mengembalikan satu buku
└── Route sudah dipisah pakai express.Router()

KUALITAS:
├── .env terpasang & tidak di-commit (sudah di .gitignore)
├── Server bisa jalan via `npm run dev` tanpa error
└── Struktur folder sesuai konvensi (routes/controllers/dst terpisah)
```

**Git**: `feat: setup express project with basic routing structure`

---

## 🟢 LEVEL 2: Middleware, Controller & Request-Response (Minggu 3-4)

> **Tema**: _Memahami "jantung" Express: middleware chain_  
> **Benang Merah**: Middleware bawaan → middleware custom → controller pattern → error-handling dasar  
> **Output**: Endpoint `/books` sudah pakai controller terpisah, ada logger middleware, dan error 404/500 ditangani rapi  
> **Fitur Framework yang Dipelajari**: Middleware chain, `req`/`res`, controller pattern, error-handling middleware, view engine dasar

---

### A. Middleware & Request Lifecycle

> 💡 **Mengapa dimulai di sini?** Middleware adalah konsep PALING khas Express — semua fitur lain (auth, validasi, logging) nantinya dibangun di atas middleware.

8. `[[8. Request Lifecycle & Middleware Chain]]`
    
    - Alur request: masuk → middleware 1 → middleware 2 → ... → route handler → response.
    - `next()` sebagai kontrol lanjut/stop.
    - **Padanan di bahasa native**: di Node murni, "middleware" harus disimulasikan manual dengan memanggil fungsi berantai sendiri — tidak ada mekanisme baku.
    - _Langkah konkret_: buat middleware sederhana yang mencetak `req.method` dan `req.url` ke console, daftarkan dengan `app.use()`.
9. `[[9. Built-in Middleware — express.json, express.urlencoded, express.static]]`
    
    - Parsing body JSON/form otomatis, serving file statis.
    - **Padanan di bahasa native**: tanpa ini, kamu harus `req.on('data')` + `req.on('end')` manual untuk membaca body request.
    - _Langkah konkret_: tambahkan `app.use(express.json())`, uji `POST /books` dengan body JSON.
10. `[[10. Custom Middleware — Logger & Skeleton Auth-Check]]`
    
    - Membuat middleware sendiri: logger request-response time, placeholder cek token (dilengkapi di Level 4).
    - **Padanan di bahasa native**: sama seperti di atas — fungsi wrapper manual sebelum handler dipanggil.
    - _Langkah konkret_: buat `middlewares/logger.js`, log `method, url, status, durasi`.

### B. Controller & Response

> 💡 **Mengapa di sini?** Agar route tidak menggemuk, logic bisnis dipindah ke controller — ini bentuk "separation of concern" khas Express meski tidak dipaksakan framework.

11. `[[11. Controller Pattern — Memisahkan Logic dari Route]]`
    
    - Route hanya memetakan path → controller function; controller berisi logic.
    - **Padanan di bahasa native**: tanpa pola ini, semua logic ditulis langsung di dalam callback route — sulit di-test & di-reuse.
    - _Langkah konkret_: pindahkan logic `/books` ke `controllers/book.controller.js`, route tinggal memanggil `bookController.getAll`.
12. `[[12. Request & Response Object — req.params, req.body, req.query, res.json, res.status]]`
    
    - Anatomi object `req` dan `res`, method umum (`res.json`, `res.status`, `res.send`).
    - **Padanan di bahasa native**: `req`/`res` di Express sebenarnya adalah ekstensi dari object `IncomingMessage`/`ServerResponse` Node native, dengan method tambahan yang lebih nyaman.
    - _Langkah konkret_: buat response format konsisten `{ success, data, message }` di semua endpoint.
13. `[[13. Error-Handling Middleware Dasar]]`
    
    - Middleware 4-parameter `(err, req, res, next)`, 404 handler, 500 handler.
    - **Padanan di bahasa native**: tanpa ini, error tak tertangani akan mengirim stack trace mentah ke client atau meng-crash server.
    - _Langkah konkret_: tambahkan middleware 404 di akhir route, dan error handler global paling bawah file.
14. `[[14. View Engine / Templating Dasar (EJS) — Opsional untuk Admin Page]]`
    
    - Template engine di Express (EJS/Pug), `app.set('view engine', 'ejs')`, layout sederhana.
    - Catatan: karena fokus roadmap ini REST API, templating hanya dibahas sebagai pengetahuan dasar (mis. untuk halaman admin dashboard sederhana).
    - **Padanan di bahasa native**: tanpa view engine, HTML harus digabung manual lewat string concatenation — rawan XSS & sulit dibaca.
    - _Langkah konkret_: buat satu halaman `GET /admin` yang merender daftar buku pakai EJS (opsional, boleh dilewati jika fokus API murni).

---

### 🏗️ Checkpoint Level 2

✅ Checklist sebelum lanjut ke Level 3:

text

```
PEMAHAMAN:
├── Bisa jelaskan urutan eksekusi middleware chain & peran next()
├── Bisa jelaskan padanan parsing body manual di Node http murni
└── Bisa jelaskan kenapa controller dipisah dari route

FITUR:
├── Semua endpoint /books memakai controller terpisah
├── Ada logger middleware aktif di setiap request
└── 404 & error 500 mengembalikan response JSON konsisten (bukan crash)

KUALITAS:
├── Response format konsisten { success, data, message } di semua endpoint
├── Tidak ada logic bisnis tersisa di file route
└── Error-handling middleware diletakkan paling akhir (urutan middleware benar)
```

**Git**: `feat: add middleware chain, controller pattern, and global error handler`

---

## 🟢 LEVEL 3: Data — MongoDB, Mongoose & Service Layer (Minggu 5-6)

> **Tema**: _Dari array dummy ke database sungguhan_  
> **Benang Merah**: Koneksi DB → schema/model → relasi → service layer memisahkan logic dari controller  
> **Output**: CRUD buku & kategori tersimpan permanen di MongoDB, dengan relasi antar koleksi  
> **Fitur Framework yang Dipelajari**: Integrasi database, Model & ODM (Mongoose), relasi, service/repository layer

---

### A. Integrasi Database

> 💡 **Mengapa dimulai di sini?** Tanpa database, aplikasi "mati" setiap kali server restart. Ini titik di mana aplikasi mulai punya state yang persisten.

15. `[[15. Koneksi Database — MongoDB & Mongoose]]`
    
    - `mongoose.connect()`, connection string dari `.env`, event `connected`/`error`.
    - **Padanan di bahasa native**: tanpa ODM, kamu harus pakai driver MongoDB native (`mongodb` package) dan menulis query mentah tanpa validasi schema.
    - _Langkah konkret_: `npm install mongoose`, buat `config/db.js`, panggil saat server start.
16. `[[16. Model & Schema Mongoose]]`
    
    - `mongoose.Schema`, tipe data, default value, timestamps.
    - **Padanan di bahasa native**: tanpa schema, dokumen MongoDB bisa berstruktur bebas tanpa validasi — rawan data tidak konsisten.
    - _Langkah konkret_: buat `models/Book.js` dan `models/Category.js` dengan field sesuai kebutuhan aplikasi.
17. `[[17. Migration & Seeder (Schema Sync & Data Dummy)]]`
    
    - Mongoose tidak punya migration formal seperti SQL — gunakan seeder script untuk data awal.
    - **Padanan di bahasa native**: tanpa seeder, data awal harus di-input manual satu per satu lewat Postman/Compass.
    - _Langkah konkret_: buat `scripts/seed.js` untuk mengisi kategori & buku contoh, jalankan dengan `node scripts/seed.js`.

### B. Relasi & Service Layer

> 💡 **Mengapa di sini?** Setelah data tersimpan, langkah berikutnya adalah menghubungkan antar koleksi dan merapikan logic akses data agar controller tetap bersih.

18. `[[18. Relasi Antar Model — ref & populate]]`
    
    - `ObjectId` reference, `.populate()` untuk join data.
    - **Padanan di bahasa native**: tanpa ODM, join antar koleksi di MongoDB harus pakai `$lookup` aggregation manual yang lebih rumit.
    - _Langkah konkret_: relasikan `Book` ke `Category`, uji endpoint `GET /books/:id` menampilkan detail kategori lengkap.
19. `[[19. Query Builder & CRUD Operations]]`
    
    - `find`, `findById`, `create`, `findByIdAndUpdate`, `findByIdAndDelete`, filtering & sorting.
    - **Padanan di bahasa native**: tanpa query builder Mongoose, setiap operasi harus ditulis dengan driver native yang lebih verbose.
    - _Langkah konkret_: lengkapi CRUD penuh untuk `/books` dan `/categories`.
20. `[[20. Service / Repository Layer Pattern]]`
    
    - Memindahkan akses database dari controller ke `services/book.service.js`.
    - Controller → Service → Model: siapa yang bertanggung jawab atas apa.
    - **Padanan di bahasa native**: tanpa pola ini, controller langsung memanggil Model — sulit di-test & logic bisnis tercampur dengan HTTP handling.
    - _Langkah konkret_: refactor semua controller agar memanggil service, bukan model langsung.

---

### 🏗️ Checkpoint Level 3

✅ Checklist sebelum lanjut ke Level 4:

text

```
PEMAHAMAN:
├── Bisa jelaskan beda ODM (Mongoose) vs driver native MongoDB
└── Bisa jelaskan alur Controller → Service → Model

FITUR:
├── CRUD penuh untuk /books dan /categories tersimpan permanen di MongoDB
├── GET /books/:id menampilkan data kategori ter-populate
└── Seeder berhasil mengisi data awal

KUALITAS:
├── Tidak ada akses Model langsung dari controller (semua lewat service)
├── Koneksi DB pakai environment variable, bukan hardcode
└── Error dari database (mis. ID tidak valid) ditangkap error handler, bukan crash
```

**Git**: `feat: integrate mongodb with mongoose, add relations and service layer`

---

## 🟢 LEVEL 4: Validasi, Autentikasi & Otorisasi (Minggu 7-8)

> **Tema**: _Siapa boleh melakukan apa_  
> **Benang Merah**: Validasi input → register/login → JWT → middleware proteksi → role-based access  
> **Output**: Anggota bisa register/login, meminjam buku; admin punya akses khusus kelola data  
> **Fitur Framework yang Dipelajari**: Validasi input, autentikasi JWT, middleware auth, otorisasi berbasis role

---

### A. Validasi Input

> 💡 **Mengapa dimulai di sini?** Sebelum membangun auth, data yang masuk (email, password) harus dipastikan valid — validasi adalah lapisan pertahanan pertama.

21. `[[21. Validasi Input dengan express-validator]]`
    - `body()`, `check()`, `validationResult()`, custom error message.
    - **Padanan di bahasa native**: tanpa library validasi, kamu harus menulis if-else manual untuk setiap aturan (format email, panjang password, dsb.) — rawan celah.
    - _Langkah konkret_: `npm install express-validator`, buat middleware validasi untuk `POST /auth/register`.

### B. Autentikasi & Otorisasi

> 💡 **Mengapa di sini?** Setelah data tervalidasi, aplikasi butuh identitas pengguna untuk membatasi siapa yang bisa melakukan aksi tertentu (meminjam buku, mengelola data).

22. `[[22. Autentikasi — Register & Hashing Password dengan bcrypt]]`
    
    - Hash password sebelum disimpan, jangan pernah simpan plaintext.
    - **Padanan di bahasa native**: tanpa bcrypt, developer pemula sering menyimpan password mentah — risiko keamanan fatal.
    - _Langkah konkret_: `npm install bcrypt`, hash password di service register, buat model `User` dengan role (`admin`/`member`).
23. `[[23. JWT — Login & Pembuatan Token]]`
    
    - `jsonwebtoken`, `jwt.sign()`, payload, expiry, secret key dari `.env`.
    - **Padanan di bahasa native**: tanpa JWT, status login harus disimpan di session server (stateful) — lebih sulit di-scale horizontal.
    - _Langkah konkret_: buat endpoint `POST /auth/login`, kembalikan token JWT jika kredensial valid.
24. `[[24. Middleware Autentikasi — Proteksi Route]]`
    
    - Middleware `verifyToken` membaca header `Authorization: Bearer`, decode & attach `req.user`.
    - **Padanan di bahasa native**: setara dengan menulis fungsi pengecekan token manual di setiap handler — repetitif tanpa middleware.
    - _Langkah konkret_: lindungi endpoint `POST /books`, `PUT /books/:id`, `DELETE /books/:id` dengan middleware ini.
25. `[[25. Otorisasi — Role-Based Access Control]]`
    
    - Middleware `authorize('admin')`, cek `req.user.role`.
    - **Padanan di bahasa native**: tanpa middleware khusus, setiap controller harus mengecek role manual — mudah terlewat di satu endpoint.
    - _Langkah konkret_: hanya admin yang bisa `POST/PUT/DELETE /books`; anggota hanya bisa `GET` dan membuat peminjaman.
26. `[[26. Logout & Refresh Token Dasar]]`
    
    - Strategi logout stateless (client membuang token) vs blacklist token, konsep refresh token.
    - **Padanan di bahasa native**: tanpa strategi ini, token yang sudah dikeluarkan tidak bisa "ditarik kembali" sampai expired.
    - _Langkah konkret_: implementasikan endpoint peminjaman `POST /borrow` dan `POST /return` yang mewajibkan user login.

---

### 🏗️ Checkpoint Level 4

✅ Checklist sebelum lanjut ke Level 5:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa password harus di-hash, bukan dienkripsi/disimpan plaintext
├── Bisa jelaskan alur token JWT dari login sampai request terproteksi
└── Bisa jelaskan beda autentikasi (siapa kamu) vs otorisasi (apa yang boleh kamu lakukan)

FITUR:
├── POST /auth/register & POST /auth/login berfungsi dengan validasi
├── Endpoint kelola buku terproteksi, hanya admin yang bisa akses
└── Anggota bisa POST /borrow dan POST /return

KUALITAS:
├── Password selalu di-hash sebelum disimpan
├── JWT secret disimpan di .env, bukan hardcode
└── Validasi error mengembalikan pesan jelas, bukan 500 generic
```

**Git**: `feat: implement jwt authentication and role-based authorization`

---

## 🟢 LEVEL 5: REST API Lanjutan, Error Handling & Caching (Minggu 9-10)

> **Tema**: _Dari "bisa jalan" ke "API yang matang"_  
> **Benang Merah**: Desain resource REST → pagination → error handler global konsisten → logging → caching  
> **Output**: API dengan response terstandarisasi, pencarian & pagination, logging request, dan caching endpoint populer  
> **Fitur Framework yang Dipelajari**: Desain REST, error handling global, logging, caching, N+1 query awareness

---

### A. Desain REST API

> 💡 **Mengapa dimulai di sini?** Setelah fitur inti selesai, saatnya merapikan API agar mudah dikonsumsi klien lain (frontend, mobile).

27. `[[27. Desain REST API & Resource Convention]]`
    
    - Naming resource (`/books`, bukan `/getBooks`), HTTP method sesuai aksi (GET/POST/PUT/DELETE), status code yang tepat (200/201/400/401/403/404).
    - **Padanan di bahasa native**: tanpa konvensi, API cenderung berevolusi tidak konsisten (mis. kadang `/getBooks`, kadang `/book-list`).
    - _Langkah konkret_: audit semua endpoint, samakan status code dan penamaan sesuai konvensi REST.
28. `[[28. Serialisasi Response, Searching & Pagination]]`
    
    - Transform data sebelum dikirim (hilangkan field sensitif seperti password), `limit`/`page` query, `.skip().limit()` di Mongoose.
    - **Padanan di bahasa native**: tanpa pagination, endpoint list bisa mengembalikan ribuan data sekaligus — berat untuk client & server.
    - _Langkah konkret_: tambahkan `GET /books?page=1&limit=10&search=...`.

### B. Error Handling, Logging & Performa

> 💡 **Mengapa di sini?** API yang matang harus bisa diobservasi (logging) dan tahan terhadap error tak terduga tanpa membuka detail internal ke klien.

29. `[[29. Penanganan Error Global & Format Error Konsisten]]`
    
    - Custom Error class (`AppError`), satu format error di seluruh API `{ success: false, message, errors }`.
    - **Padanan di bahasa native**: tanpa ini, setiap controller punya format error berbeda-beda — menyulitkan konsumen API.
    - _Langkah konkret_: buat `utils/AppError.js`, refactor semua `throw` error memakai class ini.
30. `[[30. Logging & Monitoring — morgan & winston]]`
    
    - Request logging (`morgan`), aplikasi-level logging (`winston`) untuk error & info.
    - **Padanan di bahasa native**: tanpa logger, debugging production hanya mengandalkan `console.log` yang hilang begitu proses restart.
    - _Langkah konkret_: `npm install morgan winston`, log setiap request & error ke file terpisah.
31. `[[31. Caching dengan Redis / In-Memory]]`
    
    - Cache hasil query yang sering diakses (mis. daftar kategori), invalidasi cache saat data berubah.
    - **Padanan di bahasa native**: tanpa caching, setiap request selalu menghantam database — boros resource untuk data yang jarang berubah.
    - _Langkah konkret_: cache endpoint `GET /categories` dengan Redis atau `node-cache`, uji perbedaan response time.
32. `[[32. Eager Loading vs N+1 Query Problem]]`
    
    - Masalah N+1 saat `populate()` dipanggil berulang dalam loop, solusi `populate` sekali di level query.
    - **Padanan di bahasa native**: tanpa kesadaran ini, kode yang "terlihat benar" bisa membuat ratusan query database tanpa disadari.
    - _Langkah konkret_: audit endpoint yang melakukan query di dalam loop, refactor jadi satu query dengan `populate`/`$lookup`.

---

### 🏗️ Checkpoint Level 5

✅ Checklist sebelum lanjut ke Level 6:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa status code & naming resource harus konsisten
├── Bisa jelaskan masalah N+1 query dan cara menghindarinya
└── Bisa jelaskan kapan caching tepat dipakai dan risikonya (stale data)

FITUR:
├── GET /books mendukung pagination & search
├── Semua error mengembalikan format konsisten
└── Endpoint populer (categories) sudah di-cache

KUALITAS:
├── Field sensitif (password) tidak pernah terkirim di response
├── Request & error ter-log ke file, bukan hanya console
└── Tidak ditemukan query di dalam loop (N+1) di endpoint utama
```

**Git**: `feat: add pagination, global error handling, logging and caching`

---

## 🟢 LEVEL 6: Testing, Keamanan Menyeluruh & Performa (Minggu 11-12)

> **Tema**: _Memastikan API tahan banting_  
> **Benang Merah**: Unit test → integration test → hardening keamanan → optimasi performa  
> **Output**: Test suite otomatis, API lolos audit keamanan dasar, response time terukur  
> **Fitur Framework yang Dipelajari**: Testing (Jest/Supertest), keamanan (Helmet, CORS, rate limiting), optimasi performa

---

### A. Testing

> 💡 **Mengapa dimulai di sini?** Sebelum deploy, kamu harus yakin perubahan kode tidak merusak fitur yang sudah ada — testing adalah jaring pengaman.

33. `[[33. Unit Testing dengan Jest]]`
    
    - Testing fungsi murni (mis. helper, service logic) tanpa dependency eksternal, mocking.
    - **Padanan di bahasa native**: tanpa framework testing, verifikasi hanya dilakukan manual lewat Postman setiap kali ada perubahan — tidak scalable & rawan human error.
    - _Langkah konkret_: `npm install -D jest`, test `service/book.service.js` dengan database di-mock.
34. `[[34. Integration/Feature Testing dengan Supertest]]`
    
    - Testing endpoint end-to-end dengan database test terpisah, `beforeAll`/`afterAll` untuk setup-teardown.
    - **Padanan di bahasa native**: setara menguji seluruh alur HTTP request secara manual berulang-ulang — Supertest mengotomasinya.
    - _Langkah konkret_: `npm install -D supertest`, test alur register → login → create book → borrow book.

### B. Keamanan Menyeluruh

> 💡 **Mengapa di sini?** Setelah fitur & test stabil, perkuat pertahanan terhadap serangan umum sebelum API dibuka ke publik.

35. `[[35. Keamanan Dasar — Helmet, CORS, Rate Limiting]]`
    
    - `helmet()` untuk header keamanan, `cors()` untuk kontrol origin, `express-rate-limit` untuk mencegah brute force.
    - **Padanan di bahasa native**: tanpa library ini, header keamanan harus diset manual satu per satu — mudah terlewat.
    - _Langkah konkret_: `npm install helmet cors express-rate-limit`, terapkan di `server.js`, batasi `POST /auth/login` maksimal 5x/menit.
36. `[[36. Mencegah Serangan Umum — XSS, NoSQL Injection, CSRF]]`
    
    - Sanitasi input (`express-mongo-sanitize`), escape output, pemahaman kenapa CSRF kurang relevan untuk API token-based tapi tetap wajib dipahami.
    - **Padanan di bahasa native**: tanpa sanitasi, query seperti `{ "$gt": "" }` di body JSON bisa membypass autentikasi di MongoDB.
    - _Langkah konkret_: `npm install express-mongo-sanitize`, terapkan sebagai middleware global.
37. `[[37. Review Hashing Password & Secret Management]]`
    
    - Audit ulang salt rounds bcrypt, rotasi JWT secret, jangan commit `.env` ke Git.
    - **Padanan di bahasa native**: setara audit keamanan manual pada kode autentikasi yang sudah ditulis sejak Level 4.
    - _Langkah konkret_: cek `.gitignore` mencakup `.env`, pastikan `bcrypt.hash` memakai salt rounds ≥ 10.

### C. Performa

38. `[[38. Optimasi Performa — Compression & Clustering]]`
    - `compression()` middleware, dasar Node.js `cluster` module untuk multi-core.
    - **Padanan di bahasa native**: tanpa compression, response besar (JSON panjang) terkirim mentah — boros bandwidth; tanpa clustering, Express hanya memakai 1 core CPU.
    - _Langkah konkret_: `npm install compression`, ukur response time sebelum/sesudah dengan Postman.

---

### 🏗️ Checkpoint Level 6

✅ Checklist sebelum lanjut ke Level 7:

text

```
PEMAHAMAN:
├── Bisa jelaskan beda unit test vs integration test dalam konteks Express
├── Bisa jelaskan minimal 3 jenis serangan umum dan cara Express menangkalnya
└── Bisa jelaskan kenapa Node.js butuh clustering untuk multi-core

FITUR:
├── Test suite (unit + integration) berjalan dengan `npm test` dan lolos
├── Helmet, CORS, rate limiting aktif di semua endpoint
└── Endpoint auth tidak bisa di-brute force (terbukti via test manual)

KUALITAS:
├── Coverage test mencakup alur kritikal (auth, borrow/return)
├── .env tidak pernah ter-commit ke Git (cek riwayat commit)
└── Response besar sudah terkompresi (cek header Content-Encoding)
```

**Git**: `feat: add testing suite and harden security with helmet, cors, rate limiting`

---

## 🟢 LEVEL 7: Build & Deployment (Minggu 13-14)

> **Tema**: _Dari localhost ke internet_  
> **Benang Merah**: Siapkan environment production → deploy → otomasi CI/CD → rapikan pola desain akhir  
> **Output**: API Perpustakaan Digital live di URL publik, dengan pipeline deploy otomatis  
> **Fitur Framework yang Dipelajari**: Process manager, environment production, deployment, CI/CD, design pattern & ekosistem

---

### A. Build & Deployment

> 💡 **Mengapa dimulai di sini?** Setelah API teruji dan aman, langkah terakhir adalah membuatnya bisa diakses publik secara stabil.

39. `[[39. Environment Production & Process Manager (PM2)]]`
    
    - Perbedaan config `development` vs `production`, `NODE_ENV`, PM2 untuk restart otomatis & zero-downtime reload.
    - **Padanan di bahasa native**: tanpa PM2, proses Node akan mati total jika terjadi crash tak tertangani — butuh restart manual.
    - _Langkah konkret_: `npm install -g pm2`, jalankan `pm2 start server.js --name library-api`.
40. `[[40. Deployment ke VPS/Cloud]]`
    
    - Opsi: VPS (Nginx reverse proxy + PM2) atau PaaS (Railway/Render), environment variable di platform, MongoDB Atlas untuk database production.
    - **Padanan di bahasa native**: setara menyiapkan server Linux dari nol — framework hanya mempermudah bagian aplikasinya, bukan infrastrukturnya.
    - _Langkah konkret_: deploy API ke Railway/Render, hubungkan ke MongoDB Atlas, uji endpoint via URL publik.
41. `[[41. CI/CD Dasar dengan GitHub Actions]]`
    
    - Workflow otomatis: jalankan test setiap push, deploy otomatis jika test lolos.
    - **Padanan di bahasa native**: tanpa CI/CD, testing & deployment dilakukan manual setiap kali ada perubahan — rawan lupa dan human error.
    - _Langkah konkret_: buat `.github/workflows/ci.yml` yang menjalankan `npm test` pada setiap push ke `main`.

### B. Design Pattern & Ekosistem

42. `[[42. Design Pattern & Ekosistem Express]]`
    - Rekap pola yang sudah dipakai: MVC-ish, Service/Repository, middleware chain sebagai bentuk _chain of responsibility_.
    - Ekosistem populer: `helmet`, `cors`, `multer` (upload file), `joi`/`zod` (alternatif validasi), `socket.io` (realtime, pengembangan lanjutan).
    - **Padanan di bahasa native**: Express sendiri hanya "kerangka minimal" — kekuatannya ada di ekosistem package pihak ketiga, berbeda dari framework "all-in-one" seperti Laravel/NestJS.
    - _Langkah konkret_: buat dokumentasi singkat (`README.md`) berisi arsitektur aplikasi, daftar endpoint, dan package yang dipakai beserta alasannya.

---

### 🏗️ Checkpoint Level 7 (Final)

✅ Checklist kelulusan roadmap:

text

```
PEMAHAMAN:
├── Bisa jelaskan perbedaan environment development vs production
├── Bisa jelaskan alur CI/CD yang sudah dibangun
└── Bisa menjelaskan keseluruhan arsitektur aplikasi dari routing sampai deployment

FITUR:
├── API live & bisa diakses lewat URL publik
├── Semua fitur Level 1-6 masih berfungsi di environment production
└── Pipeline CI/CD berjalan otomatis saat push ke main

KUALITAS:
├── PM2/process manager menjaga aplikasi tetap hidup
├── Environment variable production terpisah dari development
└── README.md mendokumentasikan arsitektur & endpoint dengan jelas
```

**Git**: `feat: deploy library api to production with ci/cd pipeline`

> 🎉 **Selesai!** Kamu sudah membangun REST API dari nol sampai live, menguasai 20 kurikulum inti framework + fitur khas Express (middleware chain, routing, req/res, error-handling middleware, templating, integrasi DB & ORM).

---

## 📎 Catatan Versi & Referensi

- Versi yang dipakai di roadmap ini: **Express 5.x**, **Node.js 20+ LTS**, **Mongoose 8.x**
- File terkait:
    - `Roadmap JavaScript.md` — prasyarat bahasa
    - `Format Penjelasan Materi.md` — format penulisan tiap materi di atas
    - `Format Pembuatan Project.md` — jika ingin memecah Perpustakaan Digital API ini jadi roadmap project tersendiri

[Format Roadmap Framework.pdfPDF](https://messages-prod.27c852f3500f38c1e7786e2c9ff9e48f.r2.cloudflarestorage.com/019b2248-2ae6-7b1e-b795-0525a153f6b6/1792497952662-Format%20Roadmap%20Framework.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=b33de61d4f22a31b59b25364ab5037c5%2F20261020%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261020T120554Z&X-Amz-Expires=3600&X-Amz-Signature=8f9c0e4c245c93be5ffd06e5f405aaefd51515be67e87445bdc382dab644dea3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

buatkan saya roadmap belajar express js sesuai formap pembuatan roadmap di atas