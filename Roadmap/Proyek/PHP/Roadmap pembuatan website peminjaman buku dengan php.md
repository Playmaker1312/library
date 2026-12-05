
# 🗺 Roadmap Pembuatan Sistem Peminjaman Buku Perpustakaan: PHP Native dari Nol sampai Siap Pakai

> **"Perpustakaan butuh sistem yang membuat pustakawan tidak lagi mencatat peminjaman di buku besar, dan anggota bisa tahu kapan harus mengembalikan buku tanpa harus datang ke meja layanan."** — roadmap ini membangun sistem itu, fitur demi fitur, mulai dari katalog publik sampai laporan denda, murni dengan PHP native (tanpa framework) supaya proses dan alurnya transparan untuk dipelajari.

### Prinsip Roadmap Ini

- **Feature-Based**: setiap tahap menghasilkan satu fitur yang bisa dijalankan & didemokan
- **Vertical Slice**: UI + logika + database dipotong menyatu per tahap
- **Runnable Tiap Tahap**: tak ada tahap yang setengah jadi
- **Security Bawaan**: escape, prepared statement, CSRF, validasi, password hash ada di setiap tahap
- **Data Model dari Awal**: skema database dikunci sejak Tahap 1

### Prasyarat Sebelum Memulai

text

```
Sebelum mulai membangun project ini, pastikan sudah:
├── Paham dasar PHP (variabel, array, fungsi, kondisi, perulangan)
├── Paham dasar HTML/CSS + sedikit Bootstrap
├── Paham dasar SQL (SELECT, INSERT, UPDATE, DELETE, JOIN)
├── Mengerti cara kerja HTTP request-response (GET/POST)
└── Sudah terinstal: PHP 8.x, MySQL/MariaDB, Composer (opsional), XAMPP/Laragon
```

### Spesifikasi Aplikasi

|Aspek|Keterangan|
|---|---|
|**Nama Aplikasi**|SiPinBuk — Sistem Peminjaman Buku Perpustakaan|
|**Deskripsi**|Aplikasi web untuk mengelola katalog buku, peminjaman, dan pengembalian di perpustakaan sekolah/kampus kecil. Anggota bisa mencari buku & mengajukan pinjam; admin/pustakawan mengelola buku, menyetujui peminjaman, dan mencatat pengembalian.|
|**Target Pengguna**|Pengunjung (belum login), Anggota (member terdaftar), Admin (pustakawan)|
|**Fitur Utama**|Katalog & pencarian buku, Register & Login, Pengajuan peminjaman, Approval & pengembalian, Riwayat peminjaman, Denda keterlambatan, CRUD buku & kategori, Kelola anggota, Laporan & statistik, Notifikasi jatuh tempo|
|**Tech Stack**|PHP Native 8.x, MySQL (PDO), HTML/CSS, Bootstrap 5, Apache (XAMPP/Laragon)|
|**Arsitektur**|MVC sederhana buatan sendiri: Front Controller (`public/index.php`) + Router manual + Controller/Model/View terpisah folder|
|**Target Akhir**|Aplikasi berjalan di hosting/VPS sederhana, bisa diakses pustakawan & anggota via browser|
|**Out of Scope**|Pembayaran denda online, integrasi email asli (disimulasikan sebagai notifikasi in-app), aplikasi mobile, barcode/RFID scanner, multi-cabang perpustakaan|

---

## 📋 Gambaran Besar — Alur Tahapan Pembuatan

text

```
Tahap 1: Setup Project & Skema Database
    ↓ (tambah fitur)
Tahap 2: Model Dasar & Katalog Buku Publik
    ↓ (tambah fitur)
Tahap 3: Register & Login Anggota + Session
    ↓ (tambah fitur)
Tahap 4: Dashboard Admin & Proteksi Role
    ↓ (tambah fitur)
Tahap 5: CRUD Buku & Kategori (Admin)
    ↓ (tambah fitur)
Tahap 6: Pencarian & Detail Buku
    ↓ (tambah fitur)
Tahap 7: Pengajuan Peminjaman Buku (Anggota)
    ↓ (tambah fitur)
Tahap 8: Approval Peminjaman & Pengembalian (Admin)
    ↓ (tambah fitur)
Tahap 9: Riwayat Peminjaman & Denda Keterlambatan
    ↓ (tambah fitur)
Tahap 10: Kelola Data Anggota (Admin)
    ↓ (tambah fitur)
Tahap 11: Laporan & Statistik Dashboard
    ↓ (tambah fitur)
Tahap 12: Notifikasi Jatuh Tempo
    ↓ (tambah fitur)
Tahap 13: Hardening Keamanan & Validasi
    ↓ (tambah fitur)
Tahap 14: Testing & Deploy
```

---

## 🧭 Peta Alur Pengguna

text

```
PENGUNJUNG (belum login)
    │
    ├─► Lihat katalog buku ─► Cari/Filter buku ─► Lihat detail buku ─► "Pinjam" ─┐
    │                                                                            │
    │                                                      ┌─────────────────────▼─────┐
    │                                                      │      HALAMAN LOGIN         │
    │                                                      └─────────────────────┬─────┘
    │                                                                            │ Berhasil
    │                                                      ┌─────────────────────▼─────┐
    │                                                      │      ANGGOTA LOGIN         │
    │                                                      └─────────────────────┬─────┘
    │                                                                            │
    │                        ┌───────────────────────────────────────────────────┤
    │                        ▼                                                   ▼
    │              Ajukan Peminjaman                                   Lihat Riwayat & Status
    │                        │                                                   │
    │                        ▼                                                   ▼
    │              Menunggu Persetujuan Admin                         Lihat Notifikasi Jatuh Tempo
    │                        │
    │           ┌────────────┴────────────┐
    │           ▼                         ▼
    │      Disetujui (Dipinjam)      Ditolak
    │           │
    │           ▼
    │      Dikembalikan (dicatat admin) ─► Denda dihitung jika telat
    │
ADMIN (role = admin)
    │
    ├─► Dashboard (statistik peminjaman)
    ├─► CRUD Buku & Kategori
    ├─► Kelola Peminjaman (setujui/tolak/kembalikan)
    ├─► Kelola Anggota (lihat/blokir)
    └─► Laporan & Export
```

## 🔐 Peta Peran & Hak Akses

|Fitur|Pengunjung|Anggota|Admin|
|---|---|---|---|
|Lihat & cari katalog buku|✅|✅|✅|
|Lihat detail buku|✅|✅|✅|
|Register & Login|✅|-|-|
|Ajukan peminjaman buku|❌|✅|❌|
|Lihat riwayat & notifikasi sendiri|❌|✅|❌|
|Dashboard admin|❌|❌|✅|
|CRUD buku & kategori|❌|❌|✅|
|Setujui/tolak/kembalikan peminjaman|❌|❌|✅|
|Kelola anggota (blokir)|❌|❌|✅|
|Laporan & export|❌|❌|✅|

## 🗄 Peta Database

### Relasi Antar Tabel

text

```
categories ──1:N──> books ──1:N──> loans ──N:1──> users
                                      │
                                      └── denda dihitung dari tanggal_jatuh_tempo vs tanggal_kembali

users ──1:N──> notifications
```

### Daftar Tabel

|Tabel|Kolom Inti|Relasi|Dibuat di Tahap|
|---|---|---|---|
|`users`|id, name, email, password, role(enum: admin/anggota), no_telp, status(enum: aktif/blokir), created_at|—|Tahap 1|
|`categories`|id, name, slug|books.category_id → categories.id|Tahap 1|
|`books`|id, category_id, title, author, publisher, year, isbn, stock, cover, description|category_id → categories.id|Tahap 1|
|`loans`|id, user_id, book_id, tgl_pinjam, tgl_jatuh_tempo, tgl_kembali, status(enum: diajukan/dipinjam/ditolak/dikembalikan), denda|user_id → users.id, book_id → books.id|Tahap 1|
|`notifications`|id, user_id, message, is_read, created_at|user_id → users.id|Tahap 1|

## 🗺 Peta Route / URL

|Method|URL|Handler|Akses|Tahap|
|---|---|---|---|---|
|GET|`/`|`HomeController@index`|Publik|2|
|GET|`/katalog`|`BukuController@index`|Publik|2|
|GET|`/katalog/cari`|`BukuController@cari`|Publik|6|
|GET|`/buku/{id}`|`BukuController@detail`|Publik|6|
|GET|`/register`|`AuthController@showRegister`|Publik|3|
|POST|`/register`|`AuthController@register`|Publik|3|
|GET|`/login`|`AuthController@showLogin`|Publik|3|
|POST|`/login`|`AuthController@login`|Publik|3|
|GET|`/logout`|`AuthController@logout`|Anggota/Admin|3|
|GET|`/dashboard`|`DashboardController@index`|Admin|4|
|GET|`/admin/buku`|`AdminBukuController@index`|Admin|5|
|POST|`/admin/buku`|`AdminBukuController@store`|Admin|5|
|GET|`/admin/buku/edit/{id}`|`AdminBukuController@edit`|Admin|5|
|POST|`/admin/buku/update/{id}`|`AdminBukuController@update`|Admin|5|
|POST|`/admin/buku/hapus/{id}`|`AdminBukuController@hapus`|Admin|5|
|GET/POST|`/admin/kategori`|`AdminKategoriController@index/store`|Admin|5|
|POST|`/pinjam/{id}`|`PeminjamanController@ajukan`|Anggota|7|
|GET|`/pinjam/saya`|`PeminjamanController@riwayat`|Anggota|9|
|GET|`/admin/peminjaman`|`AdminPeminjamanController@index`|Admin|8|
|POST|`/admin/peminjaman/setujui/{id}`|`AdminPeminjamanController@setujui`|Admin|8|
|POST|`/admin/peminjaman/tolak/{id}`|`AdminPeminjamanController@tolak`|Admin|8|
|POST|`/admin/peminjaman/kembalikan/{id}`|`AdminPeminjamanController@kembalikan`|Admin|8|
|GET|`/admin/anggota`|`AdminAnggotaController@index`|Admin|10|
|POST|`/admin/anggota/blokir/{id}`|`AdminAnggotaController@blokir`|Admin|10|
|GET|`/admin/laporan`|`LaporanController@index`|Admin|11|
|GET|`/admin/laporan/export`|`LaporanController@export`|Admin|11|
|GET|`/notifikasi`|`NotifikasiController@index`|Anggota|12|

---

## 🟢 TAHAP 1: Setup Project & Skema Database (Hari 1-2)

> **Tujuan**: _Membuat struktur folder project, koneksi database PDO, dan skema 5 tabel inti._  
> **Output yang bisa didemokan**: _Buka `http://sipinbuk.test` → muncul halaman "Database terhubung" + 5 tabel sudah ada di phpMyAdmin._  
> **Prasyarat**: PHP & MySQL aktif di local server  
> **Modul yang disentuh**: `config/`, `database/`, `src/Core/`, `public/index.php`

### Kriteria Selesai (Definition of Done)

text

```
✅ Struktur folder MVC sederhana terbentuk
✅ Koneksi PDO ke MySQL berhasil tanpa error
✅ 5 tabel (users, categories, books, loans, notifications) dibuat via schema.sql
✅ 1 user admin default ter-seed dengan password ter-hash
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`config/database.php`|Konfigurasi koneksi PDO|
|✨ Buat|`database/schema.sql`|Skema 5 tabel|
|✨ Buat|`database/seed.php`|Seed user admin default|
|✨ Buat|`src/Core/Database.php`|Wrapper koneksi PDO singleton|
|✨ Buat|`public/index.php`|Front controller awal|

### Langkah-langkah

#### [[1. Struktur Folder dan Koneksi Database]]

- Buat struktur folder: `public/`, `src/Controllers/`, `src/Models/`, `src/Core/`, `views/`, `config/`, `database/`.
- _Langkah konkret_: buat `config/database.php` berisi kredensial, lalu `src/Core/Database.php` sebagai wrapper PDO.

PHP

```
// src/Core/Database.php
class Database {
    private static ?PDO $instance = null;

    public static function getConnection(): PDO {
        if (self::$instance === null) {
            $config = require __DIR__ . '/../../config/database.php';
            $dsn = "mysql:host={$config['host']};dbname={$config['dbname']};charset=utf8mb4";
            self::$instance = new PDO($dsn, $config['user'], $config['pass'], [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            ]);
        }
        return self::$instance;
    }
}
```

#### [[2. Skema Database]]

- Tulis `database/schema.sql` untuk 5 tabel inti sesuai Peta Database.

SQL

```
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('admin','anggota') DEFAULT 'anggota',
    no_telp VARCHAR(20),
    status ENUM('aktif','blokir') DEFAULT 'aktif',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    slug VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE books (
    id INT AUTO_INCREMENT PRIMARY KEY,
    category_id INT,
    title VARCHAR(150) NOT NULL,
    author VARCHAR(100),
    publisher VARCHAR(100),
    year YEAR,
    isbn VARCHAR(30),
    stock INT DEFAULT 0,
    cover VARCHAR(255),
    description TEXT,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

CREATE TABLE loans (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT, book_id INT,
    tgl_pinjam DATE, tgl_jatuh_tempo DATE, tgl_kembali DATE NULL,
    status ENUM('diajukan','dipinjam','ditolak','dikembalikan') DEFAULT 'diajukan',
    denda INT DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (book_id) REFERENCES books(id)
);

CREATE TABLE notifications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT, message VARCHAR(255),
    is_read TINYINT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 🧪 Verifikasi Tahap 1

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Buka `http://sipinbuk.test`|Halaman "Database terhubung" tampil|
|2|Import `schema.sql` via phpMyAdmin|5 tabel dibuat tanpa error|
|3|Jalankan `database/seed.php`|1 user admin dengan `password_hash` tampil di tabel `users`|

### 🏗 Checkpoint Tahap 1

text

```
✅ Checklist sebelum lanjut ke Tahap 2:
FITUR:
├── Koneksi database PDO berjalan
├── 5 tabel inti sudah ada
├── Seed admin default berhasil

KUALITAS:
├── Password admin di-hash dengan password_hash()
├── Koneksi pakai PDO prepared (anti SQL Injection sejak awal)

Git: feat: setup project struktur folder & skema database
Tag: v0.1.0
```

---

## 🟢 TAHAP 2: Model Dasar & Katalog Buku Publik (Hari 3-4)

> **Tujuan**: _Menampilkan daftar buku dari database ke halaman katalog publik._  
> **Output yang bisa didemokan**: _Pengunjung membuka `/katalog` dan melihat daftar buku beserta stoknya._  
> **Prasyarat**: Tahap 1  
> **Modul yang disentuh**: `src/Models/Book.php`, `src/Controllers/BukuController.php`, `views/katalog/index.php`, Router dasar

### Kriteria Selesai (Definition of Done)

text

```
✅ Router sederhana bisa mengarahkan URL ke controller yang tepat
✅ Model Book bisa mengambil semua data buku dari database
✅ Halaman /katalog menampilkan daftar buku (judul, penulis, stok, kategori)
✅ Output di-escape dengan htmlspecialchars()
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Core/Router.php`|Router manual berbasis array|
|✨ Buat|`src/Models/Book.php`|Query ambil semua/satu buku|
|✨ Buat|`src/Controllers/BukuController.php`|Logika halaman katalog|
|✨ Buat|`views/katalog/index.php`|Tampilan daftar buku|
|✏️ Ubah|`public/index.php`|Tambahkan routing ke BukuController|

### Langkah-langkah

#### [[3. Router Sederhana]]

- Buat router manual yang memetakan `method + path` ke `[Controller, method]`.

PHP

```
// src/Core/Router.php
class Router {
    private array $routes = [];

    public function add(string $method, string $path, array $handler): void {
        $this->routes[] = compact('method', 'path', 'handler');
    }

    public function dispatch(string $method, string $uri): void {
        $path = parse_url($uri, PHP_URL_PATH);
        foreach ($this->routes as $route) {
            if ($route['method'] === $method && $route['path'] === $path) {
                [$controller, $action] = $route['handler'];
                (new $controller())->$action();
                return;
            }
        }
        http_response_code(404);
        echo "404 - Halaman tidak ditemukan";
    }
}
```

#### [[4. Model dan Controller Buku]]

- Model `Book` mengambil data via PDO prepared statement; controller memanggil model lalu me-render view.

PHP

```
// src/Models/Book.php
class Book {
    public static function all(): array {
        $db = Database::getConnection();
        $stmt = $db->query("SELECT books.*, categories.name AS kategori
                             FROM books LEFT JOIN categories ON books.category_id = categories.id
                             ORDER BY books.title ASC");
        return $stmt->fetchAll();
    }
}

// src/Controllers/BukuController.php
class BukuController {
    public function index(): void {
        $books = Book::all();
        require __DIR__ . '/../../views/katalog/index.php';
    }
}
```

### 🧪 Verifikasi Tahap 2

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Insert 3 data buku manual lewat phpMyAdmin|Data tersimpan di tabel `books`|
|2|Buka `/katalog`|3 buku tampil dengan judul, penulis, stok|
|3|Coba title buku mengandung tag `<script>`|Tampil sebagai teks biasa (sudah di-escape)|

### 🏗 Checkpoint Tahap 2

text

```
FITUR:
├── Halaman katalog publik menampilkan data buku dari database

KUALITAS:
├── Semua output buku di-escape dengan htmlspecialchars()
├── Query pakai PDO (bukan string concat manual)

Git: feat: tampilkan katalog buku dari database
Tag: v0.2.0
```

---

## 🟢 TAHAP 3: Register & Login Anggota + Session (Hari 5-7)

> **Tujuan**: _Membuat alur pendaftaran dan login anggota dengan session._  
> **Output yang bisa didemokan**: _User baru bisa daftar, login, dan melihat namanya muncul di navbar; logout mengembalikan ke publik._  
> **Prasyarat**: Tahap 2  
> **Modul yang disentuh**: `src/Models/User.php`, `src/Controllers/AuthController.php`, `views/auth/`, session handling

### Kriteria Selesai (Definition of Done)

text

```
✅ Form register menyimpan user baru dengan password ter-hash
✅ Form login memvalidasi email+password, lalu membuat session
✅ Navbar berubah sesuai status login (tamu/anggota/admin)
✅ Logout menghapus session
✅ Validasi: email unik, password minimal 6 karakter
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Models/User.php`|Query create/find user|
|✨ Buat|`src/Controllers/AuthController.php`|Logika register/login/logout|
|✨ Buat|`views/auth/register.php`, `views/auth/login.php`|Form UI|
|✨ Buat|`src/Core/Session.php`|Helper session|
|✏️ Ubah|`public/index.php`|Tambah route auth|

### Langkah-langkah

#### [[5. Register Anggota]]

- Validasi input, cek email unik, hash password sebelum simpan.

PHP

```
// src/Controllers/AuthController.php
public function register(): void {
    $name = trim($_POST['name'] ?? '');
    $email = trim($_POST['email'] ?? '');
    $password = $_POST['password'] ?? '';

    if (strlen($password) < 6) {
        $_SESSION['error'] = "Password minimal 6 karakter";
        header('Location: /register'); exit;
    }
    if (User::findByEmail($email)) {
        $_SESSION['error'] = "Email sudah terdaftar";
        header('Location: /register'); exit;
    }

    User::create($name, $email, password_hash($password, PASSWORD_DEFAULT));
    header('Location: /login'); exit;
}
```

#### [[6. Login dan Session]]

- Verifikasi password_verify, simpan data penting ke `$_SESSION`.

PHP

```
public function login(): void {
    $email = trim($_POST['email'] ?? '');
    $password = $_POST['password'] ?? '';
    $user = User::findByEmail($email);

    if (!$user || !password_verify($password, $user['password'])) {
        $_SESSION['error'] = "Email atau password salah";
        header('Location: /login'); exit;
    }
    if ($user['status'] === 'blokir') {
        $_SESSION['error'] = "Akun Anda diblokir, hubungi admin";
        header('Location: /login'); exit;
    }

    $_SESSION['user'] = ['id' => $user['id'], 'name' => $user['name'], 'role' => $user['role']];
    header('Location: ' . ($user['role'] === 'admin' ? '/dashboard' : '/katalog')); exit;
}
```

### 🧪 Verifikasi Tahap 3

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Daftar dengan email baru|Data masuk ke tabel `users`, password ter-hash|
|2|Daftar dengan email yang sama|Muncul pesan "Email sudah terdaftar"|
|3|Login dengan akun yang baru dibuat|Masuk ke `/katalog`, nama tampil di navbar|
|4|Klik logout|Session hilang, kembali ke tampilan pengunjung|

### 🏗 Checkpoint Tahap 3

text

```
FITUR:
├── Register anggota berfungsi
├── Login & logout berfungsi dengan session
├── Validasi email unik & password minimal

KUALITAS:
├── Password di-hash dengan password_hash()
├── Verifikasi dengan password_verify()
├── Input trim() sebelum diproses

Git: feat: tambah register, login, dan session anggota
Tag: v0.3.0
```

---

## 🟢 TAHAP 4: Dashboard Admin & Proteksi Role (Hari 8-9)

> **Tujuan**: _Membuat halaman dashboard khusus admin dan middleware pembatas akses berdasarkan role._  
> **Output yang bisa didemokan**: _Admin login → masuk ke `/dashboard`; anggota yang mencoba akses `/dashboard` ditolak._  
> **Prasyarat**: Tahap 3  
> **Modul yang disentuh**: `src/Core/Auth.php`, `src/Controllers/DashboardController.php`, `views/admin/dashboard.php`

### Kriteria Selesai (Definition of Done)

text

```
✅ Middleware authGuard() mengecek session & role sebelum masuk controller admin
✅ Anggota yang akses /dashboard diarahkan ke halaman "akses ditolak" / redirect
✅ Dashboard menampilkan ringkasan sederhana (jumlah buku, jumlah anggota)
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Core/Auth.php`|Helper cek login & role|
|✨ Buat|`src/Controllers/DashboardController.php`|Logika dashboard admin|
|✨ Buat|`views/admin/dashboard.php`, `views/layouts/admin.php`|Layout khusus admin|

### Langkah-langkah

#### [[7. Middleware Role Guard]]

PHP

```
// src/Core/Auth.php
class Auth {
    public static function check(): bool {
        return isset($_SESSION['user']);
    }

    public static function role(): ?string {
        return $_SESSION['user']['role'] ?? null;
    }

    public static function requireRole(string $role): void {
        if (!self::check() || self::role() !== $role) {
            http_response_code(403);
            require __DIR__ . '/../../views/errors/403.php';
            exit;
        }
    }
}
```

#### [[8. Controller Dashboard]]

PHP

```
// src/Controllers/DashboardController.php
class DashboardController {
    public function index(): void {
        Auth::requireRole('admin');
        $totalBuku = Book::count();
        $totalAnggota = User::countByRole('anggota');
        require __DIR__ . '/../../views/admin/dashboard.php';
    }
}
```

### 🧪 Verifikasi Tahap 4

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Login sebagai admin, buka `/dashboard`|Dashboard tampil dengan statistik dasar|
|2|Login sebagai anggota, buka `/dashboard`|Muncul halaman 403 / akses ditolak|
|3|Akses `/dashboard` tanpa login|Redirect ke `/login`|

### 🏗 Checkpoint Tahap 4

text

```
FITUR:
├── Dashboard admin tampil dengan statistik dasar
├── Role guard memblokir akses anggota ke area admin

KUALITAS:
├── Semua rute admin wajib lewat Auth::requireRole()

Git: feat: tambah dashboard admin & proteksi role
Tag: v0.4.0
```

---

## 🟢 TAHAP 5: CRUD Buku & Kategori (Admin) (Hari 10-13)

> **Tujuan**: _Admin bisa mengelola data buku dan kategori secara penuh (create, read, update, delete)._  
> **Output yang bisa didemokan**: _Admin tambah buku baru lewat form → buku langsung muncul di katalog publik._  
> **Prasyarat**: Tahap 4  
> **Modul yang disentuh**: `src/Controllers/AdminBukuController.php`, `AdminKategoriController.php`, `views/admin/buku/`, `views/admin/kategori/`

### Kriteria Selesai (Definition of Done)

text

```
✅ Admin bisa tambah, edit, hapus buku
✅ Admin bisa tambah, edit, hapus kategori
✅ Validasi input: judul wajib, stok harus angka >= 0
✅ Upload cover buku (opsional) divalidasi tipe file
✅ Form pakai token CSRF
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Controllers/AdminBukuController.php`|CRUD buku|
|✨ Buat|`src/Controllers/AdminKategoriController.php`|CRUD kategori|
|✨ Buat|`views/admin/buku/index.php`, `form.php`|Tampilan admin buku|
|✨ Buat|`src/Core/Csrf.php`|Helper token CSRF|
|✏️ Ubah|`src/Models/Book.php`|Tambah method create/update/delete|

### Langkah-langkah

#### [[9. CSRF Token]]

PHP

```
// src/Core/Csrf.php
class Csrf {
    public static function token(): string {
        if (empty($_SESSION['csrf_token'])) {
            $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
        }
        return $_SESSION['csrf_token'];
    }

    public static function verify(string $token): bool {
        return hash_equals($_SESSION['csrf_token'] ?? '', $token);
    }
}
```

#### [[10. Simpan dan Validasi Buku]]

PHP

```
// src/Controllers/AdminBukuController.php
public function store(): void {
    Auth::requireRole('admin');
    if (!Csrf::verify($_POST['csrf_token'] ?? '')) { http_response_code(419); exit; }

    $title = trim($_POST['title'] ?? '');
    $stock = (int)($_POST['stock'] ?? 0);

    if ($title === '' || $stock < 0) {
        $_SESSION['error'] = "Judul wajib diisi & stok tidak boleh negatif";
        header('Location: /admin/buku'); exit;
    }

    Book::create([
        'category_id' => $_POST['category_id'],
        'title' => $title,
        'author' => trim($_POST['author']),
        'stock' => $stock,
    ]);
    header('Location: /admin/buku'); exit;
}
```

### 🧪 Verifikasi Tahap 5

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Tambah buku baru dari form admin|Buku muncul di tabel `books` dan di `/katalog`|
|2|Submit form tanpa judul|Muncul pesan error, data tidak tersimpan|
|3|Edit stok buku jadi 0|Stok ter-update, tampil "Stok habis" di katalog|
|4|Kirim form tanpa CSRF token valid|Request ditolak (403/419)|

### 🏗 Checkpoint Tahap 5

text

```
FITUR:
├── CRUD buku lengkap (create, read, update, delete)
├── CRUD kategori lengkap
├── Perubahan admin langsung terlihat di katalog publik

KUALITAS:
├── Semua form POST admin dilindungi CSRF token
├── Validasi input server-side (bukan hanya HTML required)

Git: feat: tambah CRUD buku dan kategori untuk admin
Tag: v0.5.0
```

---

## 🟢 TAHAP 6: Pencarian & Detail Buku (Hari 14-15)

> **Tujuan**: _Menambahkan fitur pencarian buku berdasarkan judul/penulis/kategori dan halaman detail buku._  
> **Output yang bisa didemokan**: _Pengunjung mengetik kata kunci di kolom cari → hasil tersaring; klik buku → tampil halaman detail lengkap._  
> **Prasyarat**: Tahap 5  
> **Modul yang disentuh**: `src/Controllers/BukuController.php`, `views/katalog/cari.php`, `views/katalog/detail.php`

### Kriteria Selesai (Definition of Done)

text

```
✅ Pencarian berdasarkan judul/penulis menggunakan LIKE (prepared statement)
✅ Filter berdasarkan kategori
✅ Halaman detail buku menampilkan info lengkap + tombol "Pinjam" (disabled jika belum login)
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✏️ Ubah|`src/Models/Book.php`|Tambah method `search()`, `find($id)`|
|✏️ Ubah|`src/Controllers/BukuController.php`|Tambah action `cari()`, `detail()`|
|✨ Buat|`views/katalog/detail.php`|Halaman detail buku|

### Langkah-langkah

#### [[11. Query Pencarian Aman]]

PHP

```
// src/Models/Book.php
public static function search(string $keyword, ?int $categoryId = null): array {
    $db = Database::getConnection();
    $sql = "SELECT * FROM books WHERE (title LIKE :kw OR author LIKE :kw)";
    $params = ['kw' => "%$keyword%"];

    if ($categoryId) {
        $sql .= " AND category_id = :cat";
        $params['cat'] = $categoryId;
    }
    $stmt = $db->prepare($sql);
    $stmt->execute($params);
    return $stmt->fetchAll();
}
```

### 🧪 Verifikasi Tahap 6

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Cari dengan kata kunci judul sebagian|Hasil buku yang relevan muncul|
|2|Cari dengan keyword mengandung `%` atau `'`|Tidak error, tetap aman (prepared statement)|
|3|Buka detail salah satu buku|Info lengkap tampil, tombol Pinjam terlihat|

### 🏗 Checkpoint Tahap 6

text

```
FITUR:
├── Pencarian buku berdasarkan judul/penulis
├── Filter berdasarkan kategori
├── Halaman detail buku tampil lengkap

KUALITAS:
├── Pencarian memakai prepared statement (anti SQL Injection)

Git: feat: tambah pencarian dan halaman detail buku
Tag: v0.6.0
```

---

## 🟢 TAHAP 7: Pengajuan Peminjaman Buku (Anggota) (Hari 16-18)

> **Tujuan**: _Anggota bisa mengajukan peminjaman buku dari halaman detail._  
> **Output yang bisa didemokan**: _Anggota klik "Pinjam" → status peminjaman "diajukan" tercatat, stok buku belum berkurang sampai disetujui admin._  
> **Prasyarat**: Tahap 6  
> **Modul yang disentuh**: `src/Models/Loan.php`, `src/Controllers/PeminjamanController.php`

### Kriteria Selesai (Definition of Done)

text

```
✅ Anggota hanya bisa ajukan pinjam jika stok buku > 0
✅ Anggota tidak bisa ajukan buku yang sama 2x jika masih dalam status diajukan/dipinjam
✅ Data peminjaman tersimpan dengan status "diajukan"
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Models/Loan.php`|Query terkait peminjaman|
|✨ Buat|`src/Controllers/PeminjamanController.php`|Logika ajukan pinjam|

### Langkah-langkah

#### [[12. Validasi dan Simpan Pengajuan]]

PHP

```
// src/Controllers/PeminjamanController.php
public function ajukan(int $bookId): void {
    Auth::requireRole('anggota');
    $userId = $_SESSION['user']['id'];
    $book = Book::find($bookId);

    if (!$book || $book['stock'] < 1) {
        $_SESSION['error'] = "Buku tidak tersedia";
        header("Location: /buku/$bookId"); exit;
    }
    if (Loan::hasActiveLoan($userId, $bookId)) {
        $_SESSION['error'] = "Anda masih memiliki pinjaman aktif untuk buku ini";
        header("Location: /buku/$bookId"); exit;
    }

    Loan::create($userId, $bookId);
    $_SESSION['success'] = "Pengajuan peminjaman berhasil, menunggu persetujuan admin";
    header("Location: /buku/$bookId"); exit;
}
```

### 🧪 Verifikasi Tahap 7

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Anggota ajukan pinjam buku stok > 0|Data masuk ke `loans` status `diajukan`|
|2|Ajukan buku yang sama 2x|Muncul pesan "masih ada pinjaman aktif"|
|3|Ajukan buku dengan stok 0|Muncul pesan "Buku tidak tersedia"|

### 🏗 Checkpoint Tahap 7

text

```
FITUR:
├── Anggota bisa mengajukan peminjaman buku
├── Validasi stok & duplikasi pengajuan berjalan

KUALITAS:
├── Stok belum dikurangi sebelum admin menyetujui (konsistensi data)

Git: feat: tambah pengajuan peminjaman buku oleh anggota
Tag: v0.7.0
```

---

## 🟢 TAHAP 8: Approval Peminjaman & Pengembalian (Admin) (Hari 19-22)

> **Tujuan**: _Admin bisa menyetujui/menolak pengajuan, dan mencatat pengembalian buku._  
> **Output yang bisa didemokan**: _Admin membuka daftar pengajuan, klik "Setujui" → stok buku berkurang & status jadi "dipinjam"; klik "Kembalikan" → stok bertambah lagi._  
> **Prasyarat**: Tahap 7  
> **Modul yang disentuh**: `src/Controllers/AdminPeminjamanController.php`, `views/admin/peminjaman/`

### Kriteria Selesai (Definition of Done)

text

```
✅ Admin melihat daftar semua pengajuan peminjaman beserta statusnya
✅ Setujui → status jadi "dipinjam", stok buku -1, tgl_jatuh_tempo terisi (+7 hari)
✅ Tolak → status jadi "ditolak", stok tidak berubah
✅ Kembalikan → status jadi "dikembalikan", stok buku +1, tgl_kembali terisi
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Controllers/AdminPeminjamanController.php`|Logika approve/tolak/kembalikan|
|✏️ Ubah|`src/Models/Loan.php`|Tambah method `approve()`, `reject()`, `returnBook()`|
|✨ Buat|`views/admin/peminjaman/index.php`|Daftar pengajuan|

### Langkah-langkah

#### [[13. Setujui dan Kurangi Stok]]

PHP

```
// src/Models/Loan.php
public static function approve(int $loanId): void {
    $db = Database::getConnection();
    $db->beginTransaction();
    try {
        $loan = self::find($loanId);
        $db->prepare("UPDATE loans SET status='dipinjam', tgl_pinjam=CURDATE(),
                       tgl_jatuh_tempo = DATE_ADD(CURDATE(), INTERVAL 7 DAY)
                       WHERE id = ?")->execute([$loanId]);
        $db->prepare("UPDATE books SET stock = stock - 1 WHERE id = ?")
           ->execute([$loan['book_id']]);
        $db->commit();
    } catch (Exception $e) {
        $db->rollBack();
        throw $e;
    }
}
```

#### [[14. Proses Pengembalian]]

PHP

```
public static function returnBook(int $loanId): void {
    $db = Database::getConnection();
    $loan = self::find($loanId);
    $db->prepare("UPDATE loans SET status='dikembalikan', tgl_kembali=CURDATE() WHERE id=?")
       ->execute([$loanId]);
    $db->prepare("UPDATE books SET stock = stock + 1 WHERE id=?")
       ->execute([$loan['book_id']]);
}
```

### 🧪 Verifikasi Tahap 8

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Admin setujui pengajuan|Stok buku berkurang 1, status "dipinjam", jatuh tempo +7 hari|
|2|Admin tolak pengajuan|Status "ditolak", stok tidak berubah|
|3|Admin proses pengembalian|Stok buku bertambah 1, status "dikembalikan"|

### 🏗 Checkpoint Tahap 8

text

```
FITUR:
├── Admin bisa menyetujui, menolak, dan memproses pengembalian

KUALITAS:
├── Update stok & status memakai transaction (beginTransaction/commit/rollBack)

Git: feat: tambah approval peminjaman dan proses pengembalian
Tag: v0.8.0
```

---

## 🟢 TAHAP 9: Riwayat Peminjaman & Denda Keterlambatan (Hari 23-25)

> **Tujuan**: _Anggota bisa melihat riwayat peminjamannya; sistem menghitung denda otomatis jika telat._  
> **Output yang bisa didemokan**: _Anggota membuka `/pinjam/saya` → melihat daftar riwayat dengan status dan denda (jika ada)._  
> **Prasyarat**: Tahap 8  
> **Modul yang disentuh**: `src/Controllers/PeminjamanController.php`, `src/Models/Loan.php`, `views/anggota/riwayat.php`

### Kriteria Selesai (Definition of Done)

text

```
✅ Anggota melihat seluruh riwayat peminjamannya sendiri (bukan milik orang lain)
✅ Denda dihitung otomatis saat pengembalian: Rp1.000/hari keterlambatan
✅ Admin melihat total denda per peminjaman di halaman kelola peminjaman
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✏️ Ubah|`src/Models/Loan.php`|Tambah `calculateDenda()`, `findByUser()`|
|✏️ Ubah|`src/Controllers/PeminjamanController.php`|Tambah action `riwayat()`|
|✨ Buat|`views/anggota/riwayat.php`|Tampilan riwayat|

### Langkah-langkah

#### [[15. Hitung Denda Otomatis]]

PHP

```
// src/Models/Loan.php
public static function calculateDenda(string $tglJatuhTempo, string $tglKembali): int {
    $jatuhTempo = new DateTime($tglJatuhTempo);
    $kembali = new DateTime($tglKembali);
    $selisih = (int)$jatuhTempo->diff($kembali)->format('%r%a');
    return $selisih > 0 ? $selisih * 1000 : 0;
}

public static function returnBook(int $loanId): void {
    $db = Database::getConnection();
    $loan = self::find($loanId);
    $denda = self::calculateDenda($loan['tgl_jatuh_tempo'], date('Y-m-d'));

    $db->prepare("UPDATE loans SET status='dikembalikan', tgl_kembali=CURDATE(), denda=? WHERE id=?")
       ->execute([$denda, $loanId]);
    $db->prepare("UPDATE books SET stock = stock + 1 WHERE id=?")->execute([$loan['book_id']]);
}
```

#### [[16. Riwayat Milik Sendiri]]

PHP

```
// src/Controllers/PeminjamanController.php
public function riwayat(): void {
    Auth::requireRole('anggota');
    $loans = Loan::findByUser($_SESSION['user']['id']);
    require __DIR__ . '/../../views/anggota/riwayat.php';
}
```

### 🧪 Verifikasi Tahap 9

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Anggota A buka `/pinjam/saya`|Hanya riwayat milik Anggota A yang tampil|
|2|Kembalikan buku setelah lewat jatuh tempo (ubah tanggal manual untuk tes)|Denda dihitung sesuai jumlah hari telat x Rp1.000|
|3|Kembalikan buku tepat/sebelum jatuh tempo|Denda = 0|

### 🏗 Checkpoint Tahap 9

text

```
FITUR:
├── Riwayat peminjaman anggota berfungsi & terisolasi per user
├── Denda keterlambatan dihitung otomatis

KUALITAS:
├── Query riwayat difilter WHERE user_id = session, bukan dari input user langsung

Git: feat: tambah riwayat peminjaman dan perhitungan denda
Tag: v0.9.0
```

---

## 🟢 TAHAP 10: Kelola Data Anggota (Admin) (Hari 26-27)

> **Tujuan**: _Admin bisa melihat daftar anggota dan memblokir anggota yang bermasalah (misalnya sering telat)._  
> **Output yang bisa didemokan**: _Admin membuka `/admin/anggota`, klik "Blokir" pada salah satu anggota → anggota tersebut tidak bisa login lagi._  
> **Prasyarat**: Tahap 9  
> **Modul yang disentuh**: `src/Controllers/AdminAnggotaController.php`, `views/admin/anggota/`

### Kriteria Selesai (Definition of Done)

text

```
✅ Admin melihat daftar semua anggota beserta status (aktif/blokir)
✅ Admin bisa blokir/aktifkan kembali anggota
✅ Anggota berstatus blokir tidak bisa login (sudah dicek sejak Tahap 3, dipastikan lagi di sini)
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Controllers/AdminAnggotaController.php`|Logika kelola anggota|
|✏️ Ubah|`src/Models/User.php`|Tambah `toggleStatus()`|
|✨ Buat|`views/admin/anggota/index.php`|Daftar anggota|

### Langkah-langkah

#### [[17. Blokir dan Aktifkan Anggota]]

PHP

```
// src/Controllers/AdminAnggotaController.php
public function blokir(int $userId): void {
    Auth::requireRole('admin');
    if (!Csrf::verify($_POST['csrf_token'] ?? '')) { http_response_code(419); exit; }
    User::toggleStatus($userId);
    header('Location: /admin/anggota'); exit;
}

// src/Models/User.php
public static function toggleStatus(int $id): void {
    $db = Database::getConnection();
    $db->prepare("UPDATE users SET status = IF(status='aktif','blokir','aktif')
                   WHERE id = ? AND role = 'anggota'")->execute([$id]);
}
```

### 🧪 Verifikasi Tahap 10

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Admin buka `/admin/anggota`|Daftar anggota tampil dengan status|
|2|Admin klik blokir salah satu anggota|Status berubah jadi "blokir"|
|3|Anggota yang diblokir coba login|Muncul pesan "Akun Anda diblokir"|

### 🏗 Checkpoint Tahap 10

text

```
FITUR:
├── Admin bisa melihat & mengelola status anggota

KUALITAS:
├── Query toggle status dibatasi role='anggota' (admin tidak bisa memblokir diri sendiri via celah ini)

Git: feat: tambah kelola data anggota untuk admin
Tag: v0.10.0
```

---

## 🟢 TAHAP 11: Laporan & Statistik Dashboard (Hari 28-30)

> **Tujuan**: _Menambahkan laporan peminjaman & statistik ringkas di dashboard admin, plus export sederhana._  
> **Output yang bisa didemokan**: _Admin melihat grafik jumlah peminjaman per bulan & bisa export laporan ke CSV._  
> **Prasyarat**: Tahap 10  
> **Modul yang disentuh**: `src/Controllers/LaporanController.php`, `views/admin/laporan/`

### Kriteria Selesai (Definition of Done)

text

```
✅ Dashboard menampilkan total buku, anggota, peminjaman aktif, total denda bulan ini
✅ Laporan peminjaman bisa difilter berdasarkan rentang tanggal
✅ Export laporan ke file CSV berhasil diunduh
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Controllers/LaporanController.php`|Logika laporan & export|
|✏️ Ubah|`src/Models/Loan.php`|Tambah `reportByDateRange()`|
|✨ Buat|`views/admin/laporan/index.php`|Tampilan laporan + grafik (Chart.js)|

### Langkah-langkah

#### [[18. Query Laporan Rentang Tanggal]]

PHP

```
// src/Models/Loan.php
public static function reportByDateRange(string $from, string $to): array {
    $db = Database::getConnection();
    $stmt = $db->prepare("SELECT loans.*, users.name AS anggota, books.title AS buku
                           FROM loans
                           JOIN users ON loans.user_id = users.id
                           JOIN books ON loans.book_id = books.id
                           WHERE loans.tgl_pinjam BETWEEN :from AND :to
                           ORDER BY loans.tgl_pinjam DESC");
    $stmt->execute(['from' => $from, 'to' => $to]);
    return $stmt->fetchAll();
}
```

#### [[19. Export CSV]]

PHP

```
// src/Controllers/LaporanController.php
public function export(): void {
    Auth::requireRole('admin');
    $data = Loan::reportByDateRange($_GET['from'], $_GET['to']);

    header('Content-Type: text/csv');
    header('Content-Disposition: attachment; filename="laporan_peminjaman.csv"');
    $out = fopen('php://output', 'w');
    fputcsv($out, ['Anggota', 'Buku', 'Tgl Pinjam', 'Tgl Kembali', 'Denda']);
    foreach ($data as $row) {
        fputcsv($out, [$row['anggota'], $row['buku'], $row['tgl_pinjam'], $row['tgl_kembali'], $row['denda']]);
    }
    fclose($out);
}
```

### 🧪 Verifikasi Tahap 11

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Buka dashboard admin|Statistik total buku/anggota/peminjaman tampil benar|
|2|Filter laporan rentang 1 bulan|Data yang tampil sesuai rentang tanggal|
|3|Klik tombol export|File CSV terunduh dengan data yang sesuai|

### 🏗 Checkpoint Tahap 11

text

```
FITUR:
├── Statistik dashboard admin lengkap
├── Laporan dengan filter tanggal & export CSV berfungsi

KUALITAS:
├── Filter tanggal divalidasi format sebelum query (cegah query error)

Git: feat: tambah laporan, statistik dashboard, dan export CSV
Tag: v0.11.0
```

---

## 🟢 TAHAP 12: Notifikasi Jatuh Tempo (Hari 31-32)

> **Tujuan**: _Memberi peringatan in-app kepada anggota yang buku pinjamannya mendekati/lewat jatuh tempo._  
> **Output yang bisa didemokan**: _Anggota login → melihat ikon notifikasi dengan badge jumlah; isi notifikasi berisi "Buku X jatuh tempo besok"._  
> **Prasyarat**: Tahap 11  
> **Modul yang disentuh**: `src/Controllers/NotifikasiController.php`, `src/Models/Notification.php`, `scripts/cek_jatuh_tempo.php`

### Kriteria Selesai (Definition of Done)

text

```
✅ Script cek_jatuh_tempo.php membuat notifikasi untuk peminjaman yang H-1 atau sudah telat
✅ Anggota bisa melihat daftar notifikasi miliknya & menandai sudah dibaca
✅ Badge jumlah notifikasi belum dibaca tampil di navbar
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`src/Models/Notification.php`|Query notifikasi|
|✨ Buat|`src/Controllers/NotifikasiController.php`|Tampilkan & tandai dibaca|
|✨ Buat|`scripts/cek_jatuh_tempo.php`|Script dijalankan manual/cron|

### Langkah-langkah

#### [[20. Generate Notifikasi Jatuh Tempo]]

PHP

```
// scripts/cek_jatuh_tempo.php
require __DIR__ . '/../src/Core/Database.php';
$db = Database::getConnection();

$stmt = $db->query("SELECT loans.id, loans.user_id, books.title
                     FROM loans JOIN books ON loans.book_id = books.id
                     WHERE loans.status = 'dipinjam'
                     AND loans.tgl_jatuh_tempo <= DATE_ADD(CURDATE(), INTERVAL 1 DAY)");

foreach ($stmt->fetchAll() as $loan) {
    $pesan = "Buku \"{$loan['title']}\" akan/sudah jatuh tempo. Segera dikembalikan.";
    $db->prepare("INSERT INTO notifications (user_id, message) VALUES (?, ?)")
       ->execute([$loan['user_id'], $pesan]);
}
```

### 🧪 Verifikasi Tahap 12

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Ubah tanggal jatuh tempo salah satu pinjaman jadi besok, jalankan script|Notifikasi baru muncul di tabel `notifications`|
|2|Anggota login, buka `/notifikasi`|Pesan notifikasi tampil|
|3|Klik "tandai dibaca"|Badge berkurang / notifikasi hilang dari daftar belum dibaca|

### 🏗 Checkpoint Tahap 12

text

```
FITUR:
├── Notifikasi jatuh tempo otomatis dibuat oleh script
├── Anggota bisa melihat & menandai dibaca

KUALITAS:
├── Script idempoten sederhana (tidak membuat duplikat notifikasi untuk loan yang sama di hari yang sama) — bisa dicek manual dulu

Git: feat: tambah notifikasi jatuh tempo peminjaman
Tag: v0.12.0
```

---

## 🟢 TAHAP 13: Hardening Keamanan & Validasi (Hari 33-34)

> **Tujuan**: _Mengunci celah keamanan yang mungkin masih longgar dari tahap-tahap sebelumnya._  
> **Output yang bisa didemokan**: _Semua form sudah bervalidasi penuh, semua halaman sensitif butuh login+role yang benar, tidak ada SQL Injection/XSS yang berhasil dites._  
> **Prasyarat**: Tahap 12  
> **Modul yang disentuh**: seluruh controller & view (audit ulang)

### Kriteria Selesai (Definition of Done)

text

```
✅ Semua query memakai prepared statement (audit ulang seluruh Model)
✅ Semua output ke HTML di-escape htmlspecialchars()
✅ Semua form POST memakai CSRF token
✅ Session diatur httponly + regenerate id setelah login
✅ Rate limit sederhana pada percobaan login (anti brute force dasar)
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✏️ Ubah|seluruh `src/Models/*.php`|Audit prepared statement|
|✏️ Ubah|`src/Controllers/AuthController.php`|Tambah rate limit & session regenerate|
|✨ Buat|`src/Core/View.php`|Helper `e()` untuk escape output di view|

### Langkah-langkah

#### [[21. Session Aman dan Rate Limit Login]]

PHP

```
// src/Controllers/AuthController.php
public function login(): void {
    $_SESSION['login_attempt'] = ($_SESSION['login_attempt'] ?? 0) + 1;
    if ($_SESSION['login_attempt'] > 5) {
        $_SESSION['error'] = "Terlalu banyak percobaan, coba lagi nanti";
        header('Location: /login'); exit;
    }

    $user = User::findByEmail(trim($_POST['email'] ?? ''));
    if ($user && password_verify($_POST['password'] ?? '', $user['password'])) {
        session_regenerate_id(true);
        $_SESSION['user'] = ['id' => $user['id'], 'name' => $user['name'], 'role' => $user['role']];
        unset($_SESSION['login_attempt']);
        header('Location: /katalog'); exit;
    }
    $_SESSION['error'] = "Email atau password salah";
    header('Location: /login'); exit;
}
```

#### [[22. Helper Escape Output]]

PHP

```
// src/Core/View.php
function e(string $value): string {
    return htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
}
// dipakai di semua view: <?= e($book['title']) ?>
```

### 🧪 Verifikasi Tahap 13

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Coba login salah 6 kali berturut-turut|Muncul pesan "terlalu banyak percobaan"|
|2|Input `<script>alert(1)</script>` di form judul buku|Tampil sebagai teks, tidak dieksekusi sebagai script|
|3|Submit form admin tanpa token CSRF (pakai Postman)|Request ditolak|
|4|Cek session id sebelum & sesudah login|Session id berubah (regenerate)|

### 🏗 Checkpoint Tahap 13

text

```
FITUR:
├── Tidak ada fitur baru — fokus penguatan keamanan fitur lama

KUALITAS:
├── Semua query diaudit pakai prepared statement
├── Semua output HTML diaudit pakai escape
├── Session regenerate + rate limit login aktif

Git: fix: hardening keamanan (CSRF, escape, rate limit, session)
Tag: v0.13.0
```

---

## 🟢 TAHAP 14: Testing & Deploy (Hari 35-37)

> **Tujuan**: _Menguji seluruh alur aplikasi end-to-end dan men-deploy ke server/hosting._  
> **Output yang bisa didemokan**: _Aplikasi bisa diakses lewat domain/subdomain publik, seluruh alur dari register sampai laporan berjalan mulus._  
> **Prasyarat**: Tahap 13  
> **Modul yang disentuh**: seluruh aplikasi, `README.md`, konfigurasi server

### Kriteria Selesai (Definition of Done)

text

```
✅ Seluruh alur pengguna (pengunjung → anggota → admin) diuji manual end-to-end
✅ Environment production terpisah dari local (file .env atau config terpisah)
✅ Aplikasi berhasil diakses via URL publik
✅ README berisi cara instalasi & kredensial demo
```

### Modul yang Disentuh

|Tipe|File / Tabel|Keterangan|
|---|---|---|
|✨ Buat|`README.md`|Dokumentasi instalasi & demo|
|✨ Buat|`.env.example`|Contoh konfigurasi environment|
|✏️ Ubah|`config/database.php`|Baca dari environment variable|

### Langkah-langkah

#### [[23. Checklist Pengujian Manual End-to-End]]

- Uji alur: Register → Login → Cari buku → Ajukan pinjam → Admin setujui → Admin kembalikan → Cek denda → Cek laporan.
- _Langkah konkret_: buat tabel checklist manual dan centang satu per satu sebelum deploy.

#### [[24. Konfigurasi Environment dan Upload ke Server]]

PHP

```
// config/database.php
return [
    'host'   => getenv('DB_HOST') ?: 'localhost',
    'dbname' => getenv('DB_NAME') ?: 'sipinbuk',
    'user'   => getenv('DB_USER') ?: 'root',
    'pass'   => getenv('DB_PASS') ?: '',
];
```

### 🧪 Verifikasi Tahap 14

|#|Cara uji|Hasil yang diharapkan|
|---|---|---|
|1|Jalankan checklist end-to-end di local|Semua alur berjalan tanpa error|
|2|Upload ke hosting, import database|Aplikasi tampil dengan data kosong/seed|
|3|Akses dari luar jaringan lokal via URL publik|Aplikasi bisa dibuka & dipakai normal|

### 🏗 Checkpoint Tahap 14

text

```
FITUR:
├── Seluruh fitur Tahap 1-13 terverifikasi jalan di production

KUALITAS:
├── Kredensial database tidak hardcoded (pakai environment variable)
├── README lengkap untuk instalasi ulang oleh orang lain

Git: chore: deploy aplikasi ke production & tambah dokumentasi
Tag: v1.0.0
```

---

## 🚀 Setelah Semua Tahap Selesai

- **Deploy**: hosting shared/VPS dengan PHP 8.x + MySQL, atau cPanel sederhana
- **Dokumentasi**: `README.md` (instalasi), ERD database, daftar route API/halaman
- **Seed data demo**: jalankan `database/seed.php` untuk 1 admin + beberapa buku contoh
- **Ide iterasi lanjutan**:
    1. Integrasi email asli untuk notifikasi jatuh tempo
    2. Pembayaran denda online (gateway pembayaran)
    3. Barcode/QR code untuk setiap buku
    4. Multi-cabang perpustakaan dengan transfer stok antar cabang
    5. Reservasi buku (booking antre jika stok habis)

---

## 📊 Ringkasan Tahapan

|Tahap|Nama|Durasi|Output Bisa Didemokan|Tag|
|---|---|---|---|---|
|1|Setup & Skema DB|2 hari|Koneksi DB + 5 tabel siap|`v0.1.0`|
|2|Katalog Buku Publik|2 hari|Daftar buku tampil dari DB|`v0.2.0`|
|3|Register & Login|3 hari|Anggota bisa daftar & masuk|`v0.3.0`|
|4|Dashboard Admin & Role Guard|2 hari|Dashboard admin + proteksi role|`v0.4.0`|
|5|CRUD Buku & Kategori|4 hari|Admin kelola buku & kategori|`v0.5.0`|
|6|Pencarian & Detail Buku|2 hari|Pencarian & halaman detail jalan|`v0.6.0`|
|7|Pengajuan Peminjaman|3 hari|Anggota ajukan pinjam buku|`v0.7.0`|
|8|Approval & Pengembalian|4 hari|Admin setujui/tolak/kembalikan|`v0.8.0`|
|9|Riwayat & Denda|3 hari|Riwayat anggota + denda otomatis|`v0.9.0`|
|10|Kelola Anggota|2 hari|Admin blokir/aktifkan anggota|`v0.10.0`|
|11|Laporan & Statistik|3 hari|Dashboard statistik + export CSV|`v0.11.0`|
|12|Notifikasi Jatuh Tempo|2 hari|Notifikasi in-app untuk anggota|`v0.12.0`|
|13|Hardening Keamanan|2 hari|Celah keamanan tertutup|`v0.13.0`|
|14|Testing & Deploy|3 hari|Aplikasi live & terdokumentasi|`v1.0.0`|

---

**Lokasi file roadmap ini**: `Roadmap/Proyek/PHP/Roadmap pembuatan website peminjaman buku dengan php.md`  
**Lokasi materi tiap langkah**: `Belajar/IT/Pemrograman/Project/Pembuatan Sistem Peminjaman Buku Perpustakaan/Tahap N - <Nama>/<nomor global>. <Judul>.md`

[Format Roadmap Pembuatan Project.pdfPDF](https://messages-prod.27c852f3500f38c1e7786e2c9ff9e48f.r2.cloudflarestorage.com/019b2248-2ae6-7b1e-b795-0525a153f6b6/1792576534644-Format%20Roadmap%20Pembuatan%20Project.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=b33de61d4f22a31b59b25364ab5037c5%2F20261021%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261021T095536Z&X-Amz-Expires=3600&X-Amz-Signature=cabe810941a32c69183d0bcf67adc218e590bc771448a8342b1c181b7cdec484&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

buatkan saya format pembuatan project website peminjaman buku perpustakaan menggunakan php native