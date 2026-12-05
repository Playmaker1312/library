# 🗺️ Roadmap Node.js: Dari Runtime ke Server Production-Ready

> Saya akan susun roadmap ini sesuai **Format Roadmap Framework** yang kamu gunakan. Node.js diperlakukan sebagai "framework/runtime" yang dibangun di atas JavaScript — jadi prasyaratnya adalah JavaScript dasar (21 materi fundamental), dan roadmap ini fokus ke **apa yang ditambahkan Node.js** ke JavaScript: kemampuan jadi server, akses file system, event loop non-blocking, dsb.

---

text

```
# 🗺 Roadmap Node.js: Dari Script ke Server Production-Ready
```

## Filosofi Roadmap Ini

> **"JavaScript yang keluar dari penjara browser."** — Node.js bukan bahasa baru, bukan juga framework MVC seperti Laravel. Ia adalah _runtime_ yang mengambil mesin JavaScript (V8) dan menambal kekurangannya agar bisa bicara dengan file system, network, dan proses OS. Memahami Node.js = memahami **event loop** dan **I/O non-blocking**, bukan menghafal API.

### Prinsip Desain

- **Satu Aplikasi, Tumbuh Bersama**: _Perpustakaan Digital API_ — dimulai dari server HTTP manual (tanpa framework) di Level 1-2 → bertambah database & auth di Level 3-4 → bertambah real-time notification + file upload streaming di Level 5 → siap production (tes, aman, ter-cluster) di Level 6-7.
- **Bahasa Dulu, Framework Kemudian**: Asumsi kamu sudah menguasai 21 materi fundamental JavaScript (variabel, fungsi, closure, `this`, prototype, async/await, Promise, destructuring, module ES6, dll). Roadmap ini **tidak mengulang** itu — hanya menjelaskan apa yang **baru** ada karena kamu sekarang di luar browser.
- **Security dari Hari Pertama**: Validasi input, hashing password, dan environment variable sensitif diperkenalkan sejak server pertama kali dibuat, bukan ditempel belakangan.
- **Benang Merah Eksplisit**: Event Loop (Level 1) → I/O non-blocking lewat `fs`/`http` (Level 2) → Streams untuk data besar (Level 3) → Concurrency lanjutan: `cluster`/`worker_threads` (Level 5) → semuanya berakar dari satu konsep: **Node tidak pernah menunggu, ia mendaftarkan callback**.

### Prasyarat Sebelum Memulai

text

```
Sebelum roadmap ini, pastikan sudah:
├── Menyelesaikan Roadmap JavaScript — khususnya materi 1-21
│    (terutama: function, closure, callback, Promise, async/await, module ES6, this)
├── Menguasai dasar command line (cd, ls/dir, menjalankan script)
├── Terpasang Node.js (LTS terbaru, mis. Node.js 22) via nvm & npm
└── Paham dasar HTTP (method, status code, header) dan Git
```

### Spesifikasi Aplikasi

|Aspek|Keterangan|
|---|---|
|Nama Aplikasi|**Perpustakaan Digital API** (native Node.js — tanpa framework seperti Express)|
|Deskripsi|REST API untuk mengelola buku, anggota, dan peminjaman, dengan notifikasi real-time saat buku tersedia, dan upload cover buku via streaming|
|Fitur Utama|CRUD buku/anggota, peminjaman & pengembalian, auth JWT, role (admin/anggota), notifikasi real-time (WebSocket), upload file (streaming), caching, rate limiting|
|Tech Stack|Node.js 22 (http, fs, crypto, events, streams, cluster, worker_threads) + PostgreSQL (native `pg` driver) + ws (WebSocket) + Docker|
|Target Akhir|API berjalan di container Docker, di-deploy ke VPS, dengan PM2/cluster, logging, dan test suite|

> Catatan desain: kita sengaja **tidak memakai Express** supaya kamu benar-benar paham apa yang terjadi "di balik layar" sebelum nanti (di roadmap terpisah) belajar Express/NestJS yang menyederhanakan semua ini.

---

## 📋 Gambaran Besar

text

```
Level 1: Fondasi — filosofi Node.js, event loop, module system, npm
    ↓
Level 2: Core Modules & Server Dasar — fs, http, routing manual, EventEmitter
    ↓
Level 3: Data & Streams — database native, CRUD, streams, buffer
    ↓
Level 4: Auth & Keamanan Dasar — JWT, hashing, middleware manual, otorisasi
    ↓
Level 5: Fitur Lanjutan — async lanjutan, child_process, cluster, worker_threads, WebSocket, caching
    ↓
Level 6: Error Handling, Testing, Performa
    ↓
Level 7: Build & Deployment
```

---

## 🟢 LEVEL 1: Fondasi — Filosofi & Lingkungan Node.js (Minggu 1-2)

> **Tema**: _Node.js bukan sihir — ia JavaScript + libuv + I/O non-blocking._  
> **Benang Merah**: Mengapa JS butuh runtime baru → bagaimana Node menjalankannya (event loop) → bagaimana mengelola dependency (npm) → bagaimana project terstruktur.  
> **Output**: Project Node.js kosong yang terstruktur rapi, bisa menjalankan script sederhana, paham perbedaan CommonJS vs ESM.  
> **Fitur Framework yang Dipelajari**: Event loop, V8 & libuv, module system, npm, package.json, nvm.

---

### A. Filosofi & Arsitektur Node.js

> 💡 **Mengapa dimulai di sini?** Tanpa paham event loop, semua kode async Node.js akan terasa seperti "keajaiban" yang membingungkan saat debugging.

Benang Merah Bagian A:  
JS hanya untuk browser → kebutuhan JS di server → V8 diekstrak Ryan Dahl → event loop & libuv menyelesaikan masalah I/O blocking.

1. `[[1. Apa itu Node.js & Mengapa Ada — Filosofi Runtime JavaScript di Luar Browser]]`
    
    - Sejarah singkat, masalah yang dipecahkan (JS dulu cuma jalan di browser)
    - **Padanan di bahasa native**: sebelum Node, kalau mau logic yang sama di server, harus pakai bahasa lain (PHP/Java/Python) — JS "terjebak" di browser
    - _Langkah konkret_: baca dokumentasi resmi nodejs.org, jalankan `node -v`
2. `[[2. Arsitektur Node.js — V8, libuv, Event Loop, dan Non-blocking I/O]]`
    
    - Single-threaded JS, tapi I/O di-handle thread pool libuv di belakang layar
    - Fase event loop: timers → pending callbacks → poll → check → close callbacks
    - **Padanan di bahasa native**: di JS browser, event loop juga ada (buat `setTimeout`, DOM event) — Node memperluasnya dengan I/O file & network
    - _Langkah konkret_: jalankan contoh kode `setTimeout` vs `fs.readFile` vs kode sync, amati urutan eksekusi
3. `[[3. Instalasi & Version Management — nvm, node, npm]]`
    
    - Install nvm, pilih versi LTS, `node`, `npm`, `npx`
    - **Padanan di bahasa native**: mirip version manager bahasa lain (pyenv, rbenv) — tapi untuk runtime JS
    - _Langkah konkret_: install nvm, `nvm install --lts`, `node -e "console.log('hello')"`
4. `[[4. npm & package.json — Dependency Management]]`
    
    - `npm init`, `dependencies` vs `devDependencies`, semver, `package-lock.json`
    - **Padanan di bahasa native**: di browser, dependency di-load manual via `<script>` tag — tidak ada manajemen versi otomatis
    - _Langkah konkret_: `npm init -y`, install satu package (`npm install dotenv`), baca isi `package-lock.json`
5. `[[5. Module System — CommonJS vs ES Modules]]`
    
    - `require`/`module.exports` vs `import`/`export`, `"type": "module"`
    - **Padanan di bahasa native**: di browser vanilla, semua variabel global (`<script>` tanpa `type="module"`) — rawan konflik nama
    - _Langkah konkret_: buat 2 module sederhana, coba keduanya (CommonJS lalu ESM), bandingkan
6. `[[6. Struktur Direktori & Konvensi Project Node.js]]`
    
    - `src/`, `config/`, pemisahan `routes`, `services`, `models` (konvensi komunitas, bukan aturan framework)
    - **Padanan di bahasa native**: tanpa konvensi, semua file bisa ditaruh flat — makin besar project makin kacau
    - _Langkah konkret_: buat skeleton folder `src/{config,routes,controllers,services,models}`
7. `[[7. Environment & Konfigurasi — process.env dan dotenv]]`
    
    - `process.env`, file `.env`, kenapa secret tidak boleh hardcode
    - **Padanan di bahasa native**: di browser, tidak ada konsep environment variable server-side — semua variabel terlihat client
    - _Langkah konkret_: buat `.env`, baca lewat `dotenv`, tambahkan `.env` ke `.gitignore`

---

### 🏗 Checkpoint Level 1

✅ Checklist sebelum lanjut ke Level 2:

text

```
PEMAHAMAN:
├── Bisa jelaskan urutan 4 fase utama event loop dengan contoh kode
├── Bisa jelaskan beda CommonJS vs ESM dan kapan pakai yang mana
└── Bisa jelaskan kenapa Node.js single-threaded tapi tidak blocking

FITUR:
├── Project skeleton berjalan, `node src/index.js` sukses tanpa error
└── `.env` terbaca lewat `process.env`

KUALITAS:
├── `.gitignore` sudah menyembunyikan `node_modules` dan `.env`
└── `package.json` punya script `start` yang jalan
```

Git: `feat: initialize node.js project structure with env config`

---

## 🔵 LEVEL 2: Core Modules & Server Dasar (Minggu 3-4)

> **Tema**: _Server HTTP tanpa framework — paham dulu baru pakai yang instan._  
> **Benang Merah**: `fs` untuk I/O file → `EventEmitter` sebagai pondasi pola event-driven → `http` module membangun server sungguhan → routing manual.  
> **Output**: Server HTTP native yang bisa merespons beberapa endpoint JSON.  
> **Fitur Framework yang Dipelajari**: Global objects, `fs`, `path`, `EventEmitter`, `http`, routing manual, request/response lifecycle.

---

### A. Modul Inti & Pola Event-Driven

> 💡 **Mengapa dimulai di sini?** Sebelum bikin server, kamu harus kenal "alat tangan" Node: cara baca file, cara kerja objek global, dan pola event yang jadi dasar hampir semua API Node.

Benang Merah Bagian A:  
Global object → operasi file (I/O pertama yang nyata) → EventEmitter (pola di balik hampir semua modul Node) → siap bikin server.

8. `[[8. Global Objects — process, __dirname, __filename, global]]`
    
    - `process.argv`, `process.exit()`, `process.on('exit')`, perbedaan `global` vs `window`
    - **Padanan di bahasa native**: di browser, objek globalnya `window` — Node punya `global` dengan API berbeda total (tidak ada DOM)
    - _Langkah konkret_: buat script yang membaca argumen CLI lewat `process.argv`
9. `[[9. File System (fs) — Sync, Async Callback, dan Promises API]]`
    
    - `fs.readFileSync` vs `fs.readFile` vs `fs.promises.readFile`, kenapa sync berbahaya di server
    - **Padanan di bahasa native**: JS browser **tidak bisa** akses file system sama sekali (demi keamanan) — ini kapabilitas baru yang Node berikan
    - _Langkah konkret_: baca & tulis file teks dengan ketiga gaya API, bandingkan blocking-nya
10. `[[10. Path Module — Manipulasi Path Cross-Platform]]`
    
    - `path.join`, `path.resolve`, `__dirname` kombinasi
    - **Padanan di bahasa native**: browser tidak kenal "path" sistem file — ini murni kapabilitas server
    - _Langkah konkret_: buat util fungsi `getUploadPath()` yang path-safe di Windows/Linux
11. `[[11. EventEmitter — Pola Event-Driven Programming]]`
    
    - `.on()`, `.emit()`, custom event, kenapa hampir semua modul Node extends EventEmitter
    - **Padanan di bahasa native**: mirip `addEventListener` di browser DOM — konsep observer pattern yang sama, tapi untuk objek apa saja
    - _Langkah konkret_: buat class `BookNotifier extends EventEmitter`, emit event `'bookAdded'`
12. `[[12. HTTP Module — Membuat Server Dasar]]`
    
    - `http.createServer`, `req`/`res`, `res.writeHead`, `res.end`
    - **Padanan di bahasa native**: sebelum Node, JS tidak bisa jadi server sama sekali — harus pakai Apache+PHP, dsb.
    - _Langkah konkret_: buat server yang merespons `"Hello Perpustakaan"` di port 3000
13. `[[13. Routing Manual & URL Parsing]]`
    
    - `req.url`, `req.method`, modul `url`/`URLSearchParams`, if-else/switch routing
    - **Padanan di bahasa native**: tidak ada — ini "apa yang nanti digantikan" Express `app.get()`/Laravel route; di sini kamu lihat versi manualnya dulu
    - _Langkah konkret_: buat routing untuk `GET /books`, `POST /books`, `GET /books/:id` secara manual
14. `[[14. Request & Response Object — Lifecycle Request Native]]`
    
    - Membaca body request (`req.on('data')`, `req.on('end')`), set header response, status code
    - **Padanan di bahasa native**: di front-end, kamu cuma pakai `fetch()` menerima response — sekarang kamu yang **membuat** response itu
    - _Langkah konkret_: implementasikan endpoint `POST /books` yang membaca body JSON dan mengembalikannya

---

### 🏗 Checkpoint Level 2

✅ Checklist sebelum lanjut ke Level 3:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa fs.readFileSync berbahaya di server dengan banyak request
├── Bisa jelaskan pola EventEmitter dan bedanya dengan addEventListener browser
└── Bisa jelaskan alur request dari diterima http.createServer sampai res.end()

FITUR:
├── GET /books mengembalikan data array JSON
├── POST /books menerima body dan menyimpan ke array in-memory
└── GET /books/:id mengembalikan 404 jika tidak ditemukan

KUALITAS:
├── Semua response pakai Content-Type application/json yang konsisten
└── Tidak ada fs sync dipakai di handler request
```

Git: `feat: implement native http server with manual routing`

---

## 🟡 LEVEL 3: Data & Streams (Minggu 5-6)

> **Tema**: _Dari array in-memory ke database sungguhan, dan belajar menangani data besar._  
> **Benang Merah**: Koneksi database native → CRUD nyata → streams untuk file besar (upload cover buku) → buffer sebagai representasi data biner.  
> **Output**: API terhubung PostgreSQL dengan CRUD penuh + endpoint upload file streaming.  
> **Fitur Framework yang Dipelajari**: Native DB driver, Streams, Buffer, validasi input, service/repository layer.

---

### A. Persistensi Data

> 💡 **Mengapa dimulai di sini?** Array in-memory hilang tiap server restart — aplikasi nyata butuh penyimpanan permanen.

Benang Merah Bagian A:  
Native driver (`pg`) → query SQL manual → service layer memisahkan logic dari handler → validasi sebelum data masuk DB.

15. `[[15. Koneksi Database — Native Driver PostgreSQL (pg)]]`
    
    - Connection pool, query parameterized (cegah SQL Injection)
    - **Padanan di bahasa native**: ini belum ada padanannya di JS murni — ini ekosistem npm yang menambal kekurangan Node core (Node core tidak include driver DB)
    - _Langkah konkret_: setup pool koneksi, test `SELECT 1`
16. `[[16. Query & CRUD Operation — Repository Pattern Manual]]`
    
    - `INSERT/SELECT/UPDATE/DELETE` lewat `pg`, mapping row ke object
    - **Padanan di bahasa native**: tanpa ORM, kamu tulis SQL eksplisit — ini yang nanti "digantikan" oleh ORM seperti Prisma/Sequelize/Mongoose
    - _Langkah konkret_: buat `bookRepository.js` dengan fungsi `findAll`, `findById`, `create`, `update`, `remove`
17. `[[17. Validasi Input — Schema Validation dengan Zod]]`
    
    - Validasi body request sebelum masuk ke repository, pesan error terstruktur
    - **Padanan di bahasa native**: tanpa library, validasi dilakukan manual dengan if-else bertingkat — rawan luput kasus
    - _Langkah konkret_: buat schema `bookSchema`, validasi di endpoint `POST /books`
18. `[[18. Service Layer & Pemisahan Tanggung Jawab]]`
    
    - Handler (routing) → service (business logic) → repository (data) sebagai 3 lapis
    - **Padanan di bahasa native**: tanpa pemisahan, semua logic menumpuk di satu file — sulit di-test dan di-maintain
    - _Langkah konkret_: refactor handler `POST /books` agar logic pindah ke `bookService.js`

---

### B. Streams & Binary Data

> 💡 **Mengapa di sini?** Fitur upload cover buku butuh penanganan data besar tanpa memenuhi memori — inilah kekuatan unik Node dibanding runtime lain.

19. `[[19. Streams — Readable, Writable, Duplex, Transform]]`
    
    - `pipe()`, backpressure, kenapa streaming lebih efisien dari load-all-to-memory
    - **Padanan di bahasa native**: di browser, `fetch` response juga punya `body` sebagai stream — konsepnya sama, tapi Node memberi kontrol penuh (baca/tulis file besar)
    - _Langkah konkret_: buat endpoint `POST /books/:id/cover` yang menerima stream upload dan menulis ke `fs.createWriteStream`
20. `[[20. Buffer — Representasi Data Biner]]`
    
    - `Buffer.from`, encoding (utf8, base64, hex), kenapa string tidak cukup untuk data biner
    - **Padanan di bahasa native**: JS browser punya `ArrayBuffer`/`Blob` — Node punya `Buffer` dengan API lebih lengkap untuk I/O server
    - _Langkah konkret_: baca file gambar sebagai Buffer, convert ke base64, kirim sebagai bagian response JSON

---

### 🏗 Checkpoint Level 3

✅ Checklist sebelum lanjut ke Level 4:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa query parameterized mencegah SQL Injection
├── Bisa jelaskan keuntungan streaming dibanding membaca seluruh file ke memori
└── Bisa jelaskan alur 3 lapis: handler → service → repository

FITUR:
├── CRUD buku tersambung ke PostgreSQL sungguhan (bukan array in-memory lagi)
├── Validasi input menolak request body yang salah format
└── Upload cover buku berhasil via streaming, file tersimpan di folder uploads/

KUALITAS:
├── Semua query SQL pakai parameterized query, bukan string concat
├── Service layer terpisah jelas dari handler routing
└── Tidak ada memory spike saat upload file besar (diuji dengan file >10MB)
```

Git: `feat: add postgresql persistence and streaming file upload`

---

## 🟠 LEVEL 4: Auth & Keamanan Dasar (Minggu 7-8)

> **Tema**: _Siapa kamu, dan apa yang boleh kamu lakukan._  
> **Benang Merah**: Hash password → JWT sebagai pengganti session stateful → middleware manual untuk cek token → otorisasi berdasarkan role.  
> **Output**: Register/login berfungsi, endpoint sensitif terlindungi token, role admin vs anggota dibedakan.  
> **Fitur Framework yang Dipelajari**: `crypto`/bcrypt, JWT, middleware chain manual, RBAC, CORS, rate limiting.

---

### A. Autentikasi

> 💡 **Mengapa di sini?** Sebelum fitur peminjaman buku jalan, sistem harus tahu siapa anggota yang meminjam.

Benang Merah Bagian A:  
Password tidak boleh disimpan plain text → hashing → token sebagai bukti identitas → middleware memverifikasi token di tiap request terproteksi.

21. `[[21. Autentikasi — Password Hashing dengan crypto/bcrypt]]`
    
    - Kenapa plaintext berbahaya, salt, hashing one-way
    - **Padanan di bahasa native**: modul `crypto` adalah bawaan Node (bukan browser) — browser punya `SubtleCrypto` tapi beda konteks (client-side)
    - _Langkah konkret_: implementasikan `POST /auth/register` dengan hash password sebelum simpan ke DB
22. `[[22. Session vs Token — Implementasi JWT]]`
    
    - Stateless token, `sign`/`verify`, expiry, refresh token konsep dasar
    - **Padanan di bahasa native**: tanpa library, kamu bisa bikin token manual pakai `crypto.createHmac` — JWT menstandarkan formatnya
    - _Langkah konkret_: implementasikan `POST /auth/login` yang mengembalikan JWT
23. `[[23. Middleware Pattern Manual — Rantai Fungsi Sebelum Handler]]`
    
    - Fungsi `(req, res, next)` manual tanpa Express, chaining middleware
    - **Padanan di bahasa native**: ini pola higher-order function biasa — Node tidak punya middleware bawaan, ini pola komunitas yang nanti diformalkan Express
    - _Langkah konkret_: buat `authMiddleware` yang memverifikasi JWT sebelum lanjut ke handler

---

### B. Otorisasi & Keamanan

24. `[[24. Otorisasi — Role-Based Access Control]]`
    
    - Role `admin`/`anggota`, middleware cek role, hak akses per-resource
    - **Padanan di bahasa native**: tanpa sistem ini, semua user punya akses sama — rawan privilege escalation
    - _Langkah konkret_: buat `requireRole('admin')` middleware untuk endpoint `DELETE /books/:id`
25. `[[25. Keamanan Dasar — CORS, Rate Limiting, dan Sanitasi Input]]`
    
    - Header CORS manual, rate limiting sederhana (in-memory counter), sanitasi untuk cegah XSS/injection
    - **Padanan di bahasa native**: browser enforce Same-Origin Policy secara default — server harus eksplisit mengatur CORS kalau mau diakses origin lain
    - _Langkah konkret_: tambahkan header CORS di response, buat rate limiter sederhana per-IP

---

### 🏗 Checkpoint Level 4

✅ Checklist sebelum lanjut ke Level 5:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa JWT bersifat stateless dan trade-off-nya dibanding session
├── Bisa jelaskan alur middleware manual (req, res, next)
└── Bisa jelaskan bedanya autentikasi vs otorisasi dengan contoh konkret

FITUR:
├── POST /auth/register dan /auth/login berfungsi
├── Endpoint peminjaman buku hanya bisa diakses dengan token valid
└── Endpoint DELETE buku hanya bisa diakses role admin

KUALITAS:
├── Password tersimpan ter-hash, tidak pernah plain text
├── Token invalid/expired ditolak dengan status 401 yang jelas
└── Rate limiting mencegah >100 request/menit per IP
```

Git: `feat: implement JWT auth, RBAC, and basic security hardening`

---

## 🔴 LEVEL 5: Fitur Lanjutan (Minggu 9-11)

> **Tema**: _Di sinilah Node.js menunjukkan taringnya — concurrency dan real-time._  
> **Benang Merah**: Async pattern mendalam → delegasi tugas berat ke proses/thread lain → komunikasi dua arah real-time → caching agar tidak membebani DB.  
> **Output**: Notifikasi real-time saat buku tersedia, proses berat (generate laporan) tidak memblokir server, response cepat berkat caching.  
> **Fitur Framework yang Dipelajari**: `child_process`, `cluster`, `worker_threads`, WebSocket (`ws`), caching in-memory/Redis.

---

### A. Concurrency Lanjutan

> 💡 **Mengapa di sini?** Setelah fondasi CRUD & auth matang, saatnya memakai kekuatan Node.js yang sesungguhnya: menangani banyak pekerjaan sekaligus tanpa blocking.

Benang Merah Bagian A:  
Async/await yang sudah dikenal di JS dasar → pola lanjutan (`Promise.all`, `allSettled`) → saat CPU-bound, event loop tidak cukup → delegasi ke proses/thread lain.

26. `[[26. Asynchronous Pattern Lanjut — Promise.all, allSettled, dan Async Iterator]]`
    
    - Paralel vs sekuensial, error handling pada operasi paralel
    - **Padanan di bahasa native**: ini kelanjutan langsung dari `async/await` di JS dasar — sekarang diterapkan ke banyak operasi I/O Node sekaligus
    - _Langkah konkret_: buat endpoint yang mengambil data buku + data anggota secara paralel dengan `Promise.all`
27. `[[27. Child Process — spawn, exec, fork]]`
    
    - Menjalankan proses eksternal, komunikasi via IPC
    - **Padanan di bahasa native**: browser JS sama sekali tidak bisa menjalankan proses OS — ini kapabilitas eksklusif Node
    - _Langkah konkret_: buat script terpisah yang generate laporan peminjaman, panggil via `fork()`
28. `[[28. Cluster Module — Memanfaatkan Multi-core CPU]]`
    
    - Master-worker process, load balancing otomatis Node
    - **Padanan di bahasa native**: Node.js default hanya pakai 1 core (single-threaded event loop) — cluster menggandakan proses agar semua core CPU terpakai
    - _Langkah konkret_: bungkus server dengan `cluster.fork()` sejumlah `os.cpus().length`
29. `[[29. Worker Threads — Menangani Tugas CPU-Intensive]]`
    
    - Beda `cluster` (banyak proses) vs `worker_threads` (banyak thread dalam 1 proses), `SharedArrayBuffer`
    - **Padanan di bahasa native**: mirip Web Worker di browser — memindahkan kerja berat dari main thread agar tidak memblokir event loop
    - _Langkah konkret_: pindahkan proses generate laporan PDF (CPU-heavy) ke `worker_threads`

---

### B. Real-time & Caching

30. `[[30. WebSocket & Komunikasi Real-time]]`
    
    - Protokol WebSocket vs HTTP, library `ws`, broadcast event
    - **Padanan di bahasa native**: tanpa WebSocket, client harus polling berulang (request HTTP terus-menerus) — boros resource
    - _Langkah konkret_: implementasikan notifikasi real-time "buku X tersedia" ke semua client yang terhubung
31. `[[31. Caching Strategy — In-memory dan Redis]]`
    
    - TTL cache, invalidasi cache saat data berubah
    - **Padanan di bahasa native**: tanpa cache, setiap request selalu query ke DB — caching menambal beban berulang itu
    - _Langkah konkret_: cache hasil `GET /books` selama 60 detik, invalidate saat ada `POST/PUT/DELETE`

---

### 🏗 Checkpoint Level 5

✅ Checklist sebelum lanjut ke Level 6:

text

```
PEMAHAMAN:
├── Bisa jelaskan beda cluster (multi-process) vs worker_threads (multi-thread)
├── Bisa jelaskan kapan harus pakai WebSocket vs polling HTTP biasa
└── Bisa jelaskan kenapa caching bisa salah (stale data) kalau invalidasi tidak tepat

FITUR:
├── Notifikasi real-time terkirim ke client saat buku dikembalikan
├── Generate laporan tidak memblokir request lain (diuji dengan load test ringan)
└── Server berjalan multi-core via cluster

KUALITAS:
├── Cache ter-invalidate otomatis saat data buku berubah
├── WebSocket connection ditutup dengan benar saat client disconnect
└── Tidak ada memory leak terdeteksi setelah 1000 request berturut
```

Git: `feat: add realtime notification, clustering, and caching layer`

---

## 🟣 LEVEL 6: Error Handling, Testing, Performa (Minggu 12-13)

> **Tema**: _Server yang baik bukan yang tidak pernah error, tapi yang errornya terkendali._  
> **Benang Merah**: Error handling konsisten → logging terstruktur → test otomatis → profiling untuk cari bottleneck.  
> **Output**: API dengan format error konsisten, test suite jalan di CI, tidak ada event loop blocking terdeteksi.  
> **Fitur Framework yang Dipelajari**: Global error handler, `node:test`, logging, profiling.

---

### A. Error Handling & Logging

> 💡 **Mengapa di sini?** Fitur sudah lengkap — sekarang waktunya memastikan semuanya robust sebelum deploy.

32. `[[32. Error Handling — Error-first Callback, Try-Catch Async, dan Global Handler]]`
    
    - `process.on('uncaughtException')`, `process.on('unhandledRejection')`, format error API konsisten
    - **Padanan di bahasa native**: `try-catch` sudah dikenal di JS dasar — di sini diterapkan khusus ke konteks server (tidak boleh crash seluruh proses karena 1 request error)
    - _Langkah konkret_: buat `errorHandler` terpusat yang membungkus semua handler, format response error `{error, message, code}`
33. `[[33. Logging & Monitoring]]`
    
    - Logging terstruktur (level: info/warn/error), request logging, korelasi ID
    - **Padanan di bahasa native**: `console.log` saja tidak cukup untuk production — tidak ada level, tidak ada timestamp terstruktur
    - _Langkah konkret_: ganti semua `console.log` dengan logger terstruktur (`pino`/custom logger)

---

### B. Testing & Performa

34. `[[34. Testing — Node Test Runner, Mocking, dan Integration Test]]`
    
    - `node:test` built-in, unit test service layer, integration test endpoint dengan `supertest`
    - **Padanan di bahasa native**: tanpa test runner, verifikasi hanya manual lewat Postman — tidak bisa diotomasi di CI
    - _Langkah konkret_: tulis unit test `bookService`, integration test `GET /books`
35. `[[35. Performance & Optimization — Profiling dan Event Loop Blocking]]`
    
    - `--prof`, `clinic.js`, deteksi operasi sync yang memblokir event loop
    - **Padanan di bahasa native**: di browser kamu punya DevTools Performance tab — di Node pakai `--inspect` dan profiler serupa
    - _Langkah konkret_: profile endpoint yang lambat, temukan dan perbaiki operasi blocking

---

### 🏗 Checkpoint Level 6

✅ Checklist sebelum lanjut ke Level 7:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa unhandledRejection harus ditangani agar proses tidak crash diam-diam
├── Bisa jelaskan beda unit test vs integration test di konteks Node.js
└── Bisa jelaskan cara mendeteksi operasi yang memblokir event loop

FITUR:
├── Semua endpoint mengembalikan format error konsisten saat gagal
└── Test suite (unit + integration) jalan dan lulus

KUALITAS:
├── Coverage test mencakup service layer utama (auth, book, loan)
├── Tidak ada uncaught exception yang membuat proses mati tanpa log
└── Logging terstruktur aktif di semua layer (request, error, service)
```

Git: `test: add unit and integration tests, centralize error handling`

---

## ⚫ LEVEL 7: Build & Deployment (Minggu 14-15)

> **Tema**: _Dari laptop ke server sungguhan._  
> **Benang Merah**: Process manager menjaga server tetap hidup → containerization agar environment konsisten → CI/CD otomatis → deploy ke cloud/VPS.  
> **Output**: API live di internet, auto-restart jika crash, pipeline CI/CD berjalan otomatis setiap push.  
> **Fitur Framework yang Dipelajari**: PM2, Docker, CI/CD, environment production.

---

### A. Production Readiness

> 💡 **Mengapa di sini?** Semua fitur dan kualitas sudah siap — langkah terakhir adalah membuatnya bisa diakses publik dengan aman dan stabil.

36. `[[36. Process Manager — PM2 untuk Auto-restart dan Clustering]]`
    
    - `pm2 start`, `pm2 logs`, restart otomatis saat crash, built-in cluster mode
    - **Padanan di bahasa native**: tanpa process manager, jika server crash karena error tak tertangani, aplikasi mati total sampai restart manual
    - _Langkah konkret_: jalankan API dengan PM2 dalam cluster mode
37. `[[37. Containerization — Docker untuk Aplikasi Node.js]]`
    
    - `Dockerfile`, multi-stage build, `.dockerignore`
    - **Padanan di bahasa native**: tanpa container, "works on my machine" jadi masalah klasik — environment production bisa beda dari lokal
    - _Langkah konkret_: buat `Dockerfile` multi-stage, build image, jalankan container lokal
38. `[[38. CI/CD Pipeline — Automasi Test dan Deploy]]`
    
    - GitHub Actions: lint → test → build → deploy
    - **Padanan di bahasa native**: tanpa CI/CD, setiap deploy dilakukan manual dan rawan human error
    - _Langkah konkret_: buat workflow `.github/workflows/ci.yml` yang menjalankan test tiap push
39. `[[39. Deployment ke VPS/Cloud]]`
    
    - Environment variable production, reverse proxy (Nginx), HTTPS
    - **Padanan di bahasa native**: ini murni operasional server — tidak ada padanan di level bahasa, tapi penting agar API bisa diakses publik
    - _Langkah konkret_: deploy container ke VPS, setup Nginx sebagai reverse proxy dengan SSL

---

### B. Design Pattern & Ekosistem

40. `[[40. Design Pattern & Ekosistem Node.js — SOLID, Module Pattern, dan npm Ecosystem]]`
    - Dependency injection sederhana, repository pattern, package populer (lodash, dayjs, zod), kontribusi open source
    - **Padanan di bahasa native**: pola-pola ini berakar dari prinsip OOP/SOLID yang sudah kamu pelajari di JS dasar — sekarang diterapkan dalam skala aplikasi nyata
    - _Langkah konkret_: refactor satu service agar dependency-nya di-inject (bukan di-import langsung), review 3 package populer di ekosistem Node

---

### 🏗 Checkpoint Level 7 (Final)

✅ Checklist kelulusan roadmap:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa container menyelesaikan masalah "works on my machine"
├── Bisa jelaskan alur CI/CD dari push sampai deploy
└── Bisa jelaskan minimal 3 design pattern yang dipakai di project ini

FITUR:
├── API live diakses via domain/IP publik dengan HTTPS
├── Auto-restart berfungsi saat proses dimatikan paksa
└── Push ke branch main otomatis trigger test & deploy

KUALITAS:
├── Environment production terpisah total dari development (.env berbeda)
├── Tidak ada secret ter-commit ke Git
└── Monitoring/logging aktif dan bisa diakses untuk debugging production
```

Git: `chore: setup docker, ci/cd pipeline, and production deployment`

> **🎉 Output Akhir**: Perpustakaan Digital API — Node.js native, auth lengkap, real-time, ter-cluster, ter-test, ter-container, dan live di internet.

---

## Catatan Adaptasi Kurikulum (20 Poin)

|No|Kurikulum Inti|Implementasi di Roadmap Ini|
|---|---|---|
|1|Filosofi & Arsitektur|Materi 1-2|
|2|Instalasi & Setup|Materi 3-4|
|3|Struktur & Konvensi|Materi 5-6|
|4|Konfigurasi & Environment|Materi 7|
|5|Routing|Materi 13 (manual, karena Node core tak punya router)|
|6|Controller/Handler|Materi 14 (pola function handler, bukan MVC resmi)|
|7|View/Rendering|_Tidak berlaku penuh_ — Node.js core backend API-only, direpresentasikan sebagai JSON response (materi 14) & static file serving|
|8|Model & ORM|Materi 15-16 (native driver, karena Node core tak sertakan ORM)|
|9|Validasi Input|Materi 17|
|10|Request Lifecycle & Middleware|Materi 12-14, 23|
|11|Autentikasi|Materi 21-22|
|12|Otorisasi|Materi 24|
|13|State/Service Layer|Materi 18|
|14|Komunikasi API|Materi 12-14, 30|
|15|Error & Logging|Materi 32-33|
|16|Keamanan|Materi 25|
|17|Testing|Materi 34|
|18|Caching & Performa|Materi 31, 35|
|19|Build & Deployment|Materi 36-39|
|20|Design Pattern & Ekosistem|Materi 40|

**Versi yang dipakai**: Node.js 22 LTS, npm 10+, PostgreSQL 16, `ws` terbaru.

---

Mau saya lanjutkan buat **file materi detail** untuk salah satu nomor (misalnya materi 1-7 Level 1 dulu) memakai `Format Penjelasan Materi.md`?

[Format Roadmap Framework.pdfPDF](https://messages-prod.27c852f3500f38c1e7786e2c9ff9e48f.r2.cloudflarestorage.com/019b2248-2ae6-7b1e-b795-0525a153f6b6/1792475946075-Format%20Roadmap%20Framework.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=b33de61d4f22a31b59b25364ab5037c5%2F20261020%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261020T055908Z&X-Amz-Expires=3600&X-Amz-Signature=583b89c85efa9c881989bea6c0de2270aa79698ee3630c05ae1706745034f9e5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

saya ingin kamu buatkan saya roadmap dengan materi node js menggunakan ketentuan format framework yang saya gunakan