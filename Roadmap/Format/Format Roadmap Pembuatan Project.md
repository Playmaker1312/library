# Format Roadmap Pembuatan Project — Ketentuan Penyusunan Roadmap Alur Pembuatan Aplikasi

> **Dokumen ini adalah KETENTUAN untuk AI.** Dipakai saat menyusun **roadmap alur pembuatan project** — yaitu rencana bertahap membangun sebuah aplikasi nyata dari nol sampai jadi, **berdasarkan fitur**, bukan berdasarkan materi.
> **Bedakan dengan:** `Format Pembuatan Project.md` (roadmap yang memetakan *materi belajar* → *implementasi*).
> **Pasangan:** `Format Penjelasan Roadmap Project.md` (isi tiap tahap, lengkap dengan source code + tracing).

---

## 0. Posisi Format Ini dalam Rantai Vault

| Format | Untuk siapa | Sifat isinya | Hasil akhir |
|---|---|---|---|
| `Format Roadmap.md` | Dentang belajar **bahasa** | Peta **materi** (21 fundamental + fitur khas) | Peta belajar |
| `Format Pembuatan Project.md` | Dentang belajar **materi** | Peta **versi** (Level 1-7: materi → implementasi) | Peta versi aplikasi |
| **`Format Roadmap Pembuatan Project.md` (dokumen ini)** | Dentang **membangun aplikasi** | Peta **fitur/tahapan** (Tahap 1-N: fitur yang bisa dijalankan) | **Peta alur pembuatan project** |
| `Format Penjelasan Roadmap Project.md` | Dentang **ngoding per tahap** | Panduan build 1 tahap | Source code siap pakai |

### 0.1 Perbedaan Inti (WAJIB dipahami sebelum menulis)

```
❌ Roadmap Project PHP (yang lama, di Roadmap/Proyek/)
   = Level 1: belajar variabel & sintaks PHP
   → Level 2: + string, array, fungsi
   → Level 3: + form, session, file
   → Level 4: + OOP, PDO, MySQL
   → Level 5: + keamanan
   → Level 6: + MVC, REST API
   → Level 7: + testing, deploy
   👉 "Saya belajar apa, urutannya bagaimana"

✅ Roadmap Pembuatan E-Commerce PHP (format ini)
   = Tahap 1: setup project + skema database
   → Tahap 2: koneksi database + model dasar
   → Tahap 3: login & register
   → Tahap 4: dashboard admin
   → Tahap 5: CRUD produk & kategori
   → Tahap 6: katalog & pencarian (publik)
   → Tahap 7: keranjang belanja
   → Tahap 8: checkout & pesanan
   → Tahap 9: dashboard pelanggan
   → Tahap 10: notifikasi email
   → Tahap 11: laporan & optimasi
   → Tahap 12: testing & deploy
   👉 "Saya bangun fitur apa, urutannya bagaimana, hasilnya seperti apa"
```

| | Roadmap Project (lama) | Roadmap Pembuatan Project (baru) |
|---|---|---|
| Satuan utama | **Level** (tingkat belajar) | **Tahap** (fitur yang bisa didemokan) |
| Isi tiap unit | Konsep bahasa + latihan | Fitur aplikasi + kode implementasi |
| Penanda selesai | "Paham materinya" | "Fitur jalan & bisa diklik user" |
| Pembaca | Sedang belajar bahasa | Sedang membangun aplikasi |

> **Aturan mutlak:** jangan pernah membuat roadmap baru ini dengan gaya "Level 1: belajar X, Level 2: belajar Y". Kalau isinya masih terasa seperti belajar teori, itu salah format.

---

## 1. Prinsip Wajib (tidak boleh dilanggar)

| # | Prinsip | Artinya |
|---|---|---|
| 1 | **Feature-Based, bukan Theory-Based** | Satuan roadmap adalah **fitur yang bisa dijalankan**, bukan konsep yang dipelajari. |
| 2 | **Vertical Slice** | Satu tahap memotong satu fitur **utuh**: UI + logika + database. Bukan "belajar query dulu semua, baru bikin halaman". |
| 3 | **Runnable tiap Tahap** | Setiap tahap menghasilkan aplikasi yang **bisa dibuka di browser dan didemokan**. Tidak ada tahap yang setengah jadi. |
| 4 | **Urut Berdependensi** | Tahap N hanya butuh yang sudah ada dari Tahap N-1 ke bawah. Tidak ada lompatan. |
| 5 | **Autentikasi & Otorisasi Early** | Login, register, session, dan role dibangun di tahap awal — bukan di akhir. |
| 6 | **Data Model dari Awal** | Skema database ditetapkan sejak Tahap 1 supaya tidak ada bongkar-pasang tabel di tengah jalan. |
| 7 | **Security Bawaan** | Escape output, prepared statement, CSRF, validasi, password hash — menyatu di setiap tahap, bukan satu tahap khusus di akhir. |
| 8 | **Definition of Done** | Tiap tahap punya **kriteria selesai** yang bisa diuji (bukan "sudah mengerjakan fitur"). |
| 9 | **Versioned** | Tiap tahap diakhiri **commit Git** dengan pesan konvensional + **tag** versi. |
| 10 | **Realistis & Berbatas** | Ada batas scope yang jelas (mis. "pembayaran disimulasikan dulu, integrasi Midtrans menyusul"). |

---

## 2. Struktur Baku File Roadmap Pembuatan Project

### 2.1 Kepala file

```markdown
# 🗺️ Roadmap Pembuatan <Nama Aplikasi>: <Subjudul>

> **"<kutipan yang menjelaskan sudut pandang membangun aplikasi>"** — satu paragraf alasan.

### Prinsip Roadmap Ini

- **Feature-Based**: setiap tahap menghasilkan satu fitur yang bisa dijalankan & didemokan
- **Vertical Slice**: UI + logika + database dipotong menyatu per tahap
- **Runnable Tiap Tahap**: tak ada tahap yang setengah jadi
- **Security Bawaan**: escape, prepared statement, CSRF, validasi ada di setiap tahap
- **Data Model dari Awal**: skema database dikunci sejak tahap awal

### Prasyarat Sebelum Memulai

```
Sebelum mulai membangun project ini, pastikan sudah:
├── <kemampuan prasyarat 1>
├── <kemampuan prasyarat 2>
└── <tool yang harus terpasang>
```
```

### 2.2 Spesifikasi Aplikasi

```markdown
### Spesifikasi Aplikasi

| Aspek | Keterangan |
|---|---|
| **Nama Aplikasi** | <mis. Tokoku — Toko Online Sederhana> |
| **Deskripsi** | <1-2 kalimat: siapa yang pakai, untuk apa> |
| **Target Pengguna** | <daftar peran: Pengunjung, Pelanggan, Admin> |
| **Fitur Utama** | <daftar fitur inti, 6-12 item> |
| **Tech Stack** | <bahasa, database, web server, library, tool> |
| **Arsitektur** | <mis. MVC sederhana, Front Controller + Router> |
| **Target Akhir** | <hasil akhir: aplikasi terdeploy + URL> |
| **Out of Scope** | <apa yang SENGAJA tidak dibuat di roadmap ini> |
```

> **Out of Scope** wajib ada. Tanpa batas, roadmap akan melebar tanpa akhir.

### 2.3 Gambaran Besar — Alur Tahapan

````markdown
## 📋 Gambaran Besar — Alur Tahapan Pembuatan

```
Tahap 1: Setup Project & Skema Database
    ↓ (tambah fitur)
Tahap 2: Login & Register + Session
    ↓ (tambah fitur)
Tahap 3: Dashboard Admin
    ↓ ...
Tahap N: Testing, Optimasi & Deploy
```
````

Aturan:
- Tiap baris = 1 tahap, format `Tahap N: <judul> — <apa yang ditambahkan>`.
- Panah `↓ (tambah fitur)` **wajib** — ini yang membedakan format ini dari format lama.
- Jumlah tahap wajar: **8-15 tahap** untuk aplikasi web tunggal. Lebih dari itu, pecah jadi roadmap terpisah.

### 2.4 Peta Alur Pengguna (Wajib)

````markdown
## 🧭 Peta Alur Pengguna

```
PENGUNJUNG (belum login)
   │
   ├─► Lihat katalog ─► Lihat detail produk ─► "Masuk" ─┐
   │                                                     │
   │                                          ┌──────────▼──────────┐
   │                                          │  HALAMAN LOGIN     │
   │                                          └──────────┬──────────┘
   │                                                     │ Berhasil
   │                                          ┌──────────▼──────────┐
   │                                          │  PELANGGAN LOGIN   │
   │                                          └──────────┬──────────┘
   │                                                     │
   │      ┌──────────────────────────────────────────────┼──────────────┐
   │      ▼                        ▼                   ▼              ▼
   │  Tambah ke keranjang ─► Checkout ─► Bayar ─► Pesanan dibuat
   │                                     │            │
   │                                     │            └── Lihat status pesanan
   │                                     ▼
   └─────────────────────────────── Gagal / batal ──► Kembali ke keranjang

ADMIN (role = admin)
   │
   ├─► Dashboard (statistik, grafik penjualan)
   ├─► CRUD Produk
   ├─► CRUD Kategori
   ├─► Kelola Pesanan (ubah status)
   ├─► Kelola Pelanggan
   └─► Laporan & Export
```
````

### 2.5 Peta Peran & Hak Akses (Wajib)

```markdown
## 🔐 Peta Peran & Hak Akses

| Fitur | Pengunjung | Pelanggan | Admin |
|---|---|---|---|
| Lihat katalog | ✅ | ✅ | ✅ |
| Tambah ke keranjang | ❌ | ✅ | ✅ |
| Checkout & bayar | ❌ | ✅ | ✅ |
| Lihat pesanan sendiri | ❌ | ✅ | ✅ |
| Dashboard admin | ❌ | ❌ | ✅ |
| CRUD produk | ❌ | ❌ | ✅ |
| Kelola pesanan | ❌ | ❌ | ✅ |
| Laporan penjualan | ❌ | ❌ | ✅ |
```

### 2.6 Peta Database (Wajib)

````markdown
## 🗄️ Peta Database

### Relasi Antar Tabel
```
users ──1:N──> orders ──1:N──> order_items ──N:1──> products
  │                              │                    │
  └──1:N──> addresses            └── belongs to ──┐   └──N:1──> categories
                                    users          └──1:N──> product_images
```

### Daftar Tabel

| Tabel | Kolom Inti | Relasi | Dibuat di Tahap |
|---|---|---|---|
| `users` | id, name, email, password_hash, role | — | Tahap 1 |
| `categories` | id, name, slug | products.category_id → categories.id | Tahap 1 |
| `products` | id, category_id, name, price, stock | category_id → categories.id | Tahap 1 |
| `orders` | id, user_id, total, status, created_at | user_id → users.id | Tahap 1 |
| `order_items` | id, order_id, product_id, qty, price | order_id → orders.id, product_id → products.id | Tahap 1 |
````

> **Aturan:** semua tabel & kolom inti ditulis di roadmap (bukan Cuma di materi), supaya tidak ada surprise schema di tengah jalan. Detail kolom lengkap bisa dibuka di materi Tahap 1.

### 2.7 Peta Route / URL (Wajib)

```markdown
## 🗺️ Peta Route / URL

| Method | URL | Handler | Akses | Tahap |
|---|---|---|---|---|
| GET | `/` | `HomeController@index` | Publik | 6 |
| GET | `/login` | `AuthController@showLogin` | Publik | 3 |
| POST | `/login` | `AuthController@login` | Publik | 3 |
| GET | `/produk` | `ProdukController@index` | Publik | 6 |
| GET | `/dashboard` | `DashboardController@index` | Admin | 4 |
| POST | `/keranjang` | `KeranjangController@tambah` | Pelanggan | 7 |
| POST | `/checkout` | `CheckoutController@store` | Pelanggan | 8 |
```

> Daftar route adalah **kontrak antar tahap**. Tahap 4 tidak boleh membuat route yang bentrok dengan Tahap 6.

### 2.8 Tiap Tahap

````markdown
## 🟢 TAHAP 1: <NAMA TAHAP> (Hari 1-2)

> **Tujuan**: _<satu kalimat, pakai kata kerja: "Membuat ...">_
> **Output yang bisa didemokan**: _<apa yang bisa diklik setelah tahap ini selesai>_
> **Prasyarat**: <tahap sebelumnya / pengetahuan yang dibutuhkan>
> **Modul yang disentuh**: <file/tabel yang dibuat atau diubah>

### Kriteria Selesai (Definition of Done)

```
✅ <kriteria 1 yang bisa diuji>
✅ <kriteria 2>
✅ <kriteria 3>
```

### Langkah-langkah

#### [[Belajar/IT/Pemrograman/Project/Pembuatan <Nama>/Tahap 1 - <Nama>/1. <Judul>]]

- <penjelasan singkat langkah ini>
- _Langkah konkret_: <aksi nyata>

```<bahasa>
<kode inti / potongan penting>
```

### 🏗️ Checkpoint Tahap 1

```
✅ Checklist sebelum lanjut ke Tahap 2:

FITUR:
├── <fitur yang harus jalan>

KUALITAS:
├── <aspek keamanan/struktur wajib>

Git: feat: <pesan commit>
Tag: v0.1.0
```
````

#### 2.8.1 Tabel Modul yang Disentuh (Wajib per tahap)

```markdown
| Tipe | File / Tabel | Keterangan |
|---|---|---|
| ✨ Buat | `config/database.php` | Koneksi PDO |
| ✨ Buat | `database/schema.sql` | Skema 5 tabel |
| ✨ Buat | `src/Core/Database.php` | Wrapper PDO |
| ✨ Buat | `public/index.php` | Front controller |
| ✏️ Ubah | — | — |
| 🗑️ Hapus | — | — |
```

#### 2.8.2 Verifikasi / Pengujian (Wajib per tahap)

```markdown
### 🧪 Verifikasi Tahap 1

| # | Cara uji | Hasil yang diharapkan |
|---|---|---|
| 1 | Buka `http://tokoku.test` | Halaman "database terhubung" tampil |
| 2 | Jalankan `php scripts/migrate.php` | 5 tabel dibuat tanpa error |
| 3 | Cek `phpMyAdmin` | 5 tabel + 1 seed user admin |
```

### 2.9 Checkpoint tiap tahap

Checkpoint **wajib** punya blok: `FITUR`, `KUALITAS`, `Git`, dan `Tag`. Tidak boleh ada tahap tanpa checkpoint.

### 2.10 Penutup (wajib)

```markdown
## 🚀 Setelah Semua Tahap Selesai

- **Deploy**: <platform, server, domain>
- **Dokumentasi**: <README, ERD, dokumentasi API>
- **Seed data demo**: <cara mengisi data contoh>
- **Ide iterasi lanjutan**: <3-5 ide>

---

## 📊 Ringkasan Tahapan

| Tahap | Nama | Durasi | Output Bisa Didemokan | Tag |
|---|---|---|---|---|
| 1 | Setup & Skema DB | 2 hari | Koneksi DB berhasil | `v0.1.0` |
| 2 | Model & Repository | 2 hari | Data produk tampil dari DB | `v0.2.0` |
| 3 | Login & Register | 3 hari | User bisa masuk ke aplikasi | `v0.3.0` |
| 4 | Dashboard Admin | 2 hari | Statistik terlihat | `v0.4.0` |
| ... | ... | ... | ... | ... |
```

---

## 3. Aturan Penyusunan

1. **Satu tahap = satu fitur yang bisa didemokan.** Kalau satu tahap berisi 5 fitur, pecah.
2. **Jumlah tahap 8-15.** Kurang dari 8, tambahkan detail; lebih dari 15, pecah roadmap.
3. **Judul tahap pakai kata kerja** ("Membuat Login & Register", bukan "Autentikasi").
4. **Tiap tahap wajib punya**: Tujuan, Output, Prasyarat, Modul Disentuh, Kriteria Selesai, Langkah, Verifikasi, Checkpoint.
5. **Kode di roadmap = cuplikan inti saja** (15-40 baris). Kode lengkap ada di file materi (`Format Penjelasan Roadmap Project.md`).
6. **Link ke materi memakai path lengkap** `[[Belajar/IT/Pemrograman/Project/Pembuatan <Nama>/Tahap N - <Nama>/<N. Judul>]]`.
7. **Gunakan satu konteks aplikasi** dari awal sampai akhir (jangan ganti-ganti contoh).
8. **Sertakan tabel hak akses & peta route** — roadmap yang hanya berisi daftar fitur tidak bisa dipakai coding.
9. **Sertakan "Out of Scope"** di spesifikasi.
10. **Jangan mengulang materi belajar.** Tunjuk ke roadmap belajar, fokus ke implementasi.

---

## 4. Lokasi & Penamaan File

**File roadmap alur pembuatan project:**
```
Roadmap/Proyek/Roadmap Pembuatan <Nama Aplikasi>.md
```
Contoh:
- `Roadmap/Proyek/Roadmap Pembuatan E-Commerce PHP.md`
- `Roadmap/Proyek/Roadmap Pembuatan Sistem Reservasi Hotel.md`
- `Roadmap/Proyek/Roadmap Pembuatan Blog Pribadi.md`

> **Bedakan dengan `Roadmap Project <X>.md`** di folder yang sama:
> - `Roadmap Project PHP.md` = **versi** (7 level: materi → implementasi).
> - `Roadmap Pembuatan E-Commerce PHP.md` = **alur pembuatan** (12 tahap: fitur → fitur).

**File materi tiap langkah:**
```
Belajar/IT/Pemrograman/Project/Pembuatan <Nama Aplikasi>/
├── Tahap 1 - <Nama Tahap>/
│   ├── 1. <Judul>.md
│   ├── 2. <Judul>.md
│   └── ...
├── Tahap 2 - <Nama Tahap>/
│   └── ...
```

- Nama folder tahap: `Tahap N - <Nama>` (bukan "Level", karena ini bukan level belajar).
- Penomoran materi **global** lintas tahap (1, 2, 3, …), sama seperti format project lama.
- Cara menulis tiap file materi → lihat `Format Penjelasan Roadmap Project.md`.

---

## 5. Template Roadmap Pembuatan Project (copy-paste)

````markdown
# 🗺️ Roadmap Pembuatan <Nama Aplikasi>: <Subjudul>

> **"<kutipan>"** — <alasan>

### Prinsip Roadmap Ini

- **Feature-Based**: setiap tahap menghasilkan satu fitur yang bisa dijalankan & didemokan
- **Vertical Slice**: UI + logika + database dipotong menyatu per tahap
- **Runnable Tiap Tahap**: tak ada tahap yang setengah jadi
- **Security Bawaan**: escape, prepared statement, CSRF, validasi ada di setiap tahap
- **Data Model dari Awal**: skema database dikunci sejak tahap awal

### Prasyarat Sebelum Memulai

```
Sebelum mulai membangun project ini, pastikan sudah:
├── <prasyarat 1>
└── <prasyarat 2>
```

### Spesifikasi Aplikasi

| Aspek | Keterangan |
|---|---|
| Nama Aplikasi | <...> |
| Deskripsi | <...> |
| Target Pengguna | <...> |
| Fitur Utama | <...> |
| Tech Stack | <...> |
| Arsitektur | <...> |
| Target Akhir | <...> |
| Out of Scope | <...> |

---

## 📋 Gambaran Besar — Alur Tahapan Pembuatan

```
Tahap 1: <judul> — <apa yang ditambahkan>
    ↓ (tambah fitur)
Tahap 2: <judul> — <apa yang ditambahkan>
    ↓ (tambah fitur)
Tahap N: <judul> — <apa yang ditambahkan>
```

---

## 🧭 Peta Alur Pengguna

```
<diagram alur>
```

## 🔐 Peta Peran & Hak Akses

| Fitur | <Peran 1> | <Peran 2> |
|---|---|---|
| <fitur> | ✅ | ❌ |

## 🗄️ Peta Database

### Relasi Antar Tabel
```
<ERD ascii>
```

### Daftar Tabel

| Tabel | Kolom Inti | Relasi | Dibuat di Tahap |
|---|---|---|---|

## 🗺️ Peta Route / URL

| Method | URL | Handler | Akses | Tahap |
|---|---|---|---|---|

---

## 🟢 TAHAP 1: <NAMA TAHAP> (Hari 1-2)

> **Tujuan**: _<...>_
> **Output yang bisa didemokan**: _<...>_
> **Prasyarat**: <...>
> **Modul yang disentuh**: <...>

### Kriteria Selesai (Definition of Done)

```
✅ <kriteria>
```

### Modul yang Disentuh

| Tipe | File / Tabel | Keterangan |
|---|---|---|

### Langkah-langkah

#### [[Belajar/IT/Pemrograman/Project/Pembuatan <Nama>/Tahap 1 - <Nama>/1. <Judul>]]

- <penjelasan>
- _Langkah konkret_: <aksi>

```<bahasa>
<cuplikan inti>
```

### 🧪 Verifikasi Tahap 1

| # | Cara uji | Hasil yang diharapkan |
|---|---|---|

### 🏗️ Checkpoint Tahap 1

```
✅ Checklist sebelum lanjut ke Tahap 2:

FITUR:
├── <...>

KUALITAS:
├── <...>

Git: feat: <...>
Tag: v0.1.0
```

---

## 🟢 TAHAP 2: <NAMA TAHAP> (Hari 3-4)

> **Tujuan**: _<...>_
> **Output yang bisa didemokan**: _<...>_
> **Prasyarat**: Tahap 1
> **Modul yang disentuh**: <...>

### Kriteria Selesai (Definition of Done)
### Modul yang Disentuh
### Langkah-langkah
### 🧪 Verifikasi Tahap 2
### 🏗️ Checkpoint Tahap 2

---

## 🚀 Setelah Semua Tahap Selesai

- **Deploy**: <...>
- **Dokumentasi**: <...>
- **Ide iterasi lanjutan**: <...>

---

## 📊 Ringkasan Tahapan

| Tahap | Nama | Durasi | Output Bisa Didemokan | Tag |
|---|---|---|---|---|
````

---

## 6. Checklist Kualitas Roadmap Pembuatan Project

- [ ] Ada **Prinsip Roadmap**, **Prasyarat**, dan **Spesifikasi Aplikasi** (termasuk *Out of Scope*).
- [ ] Ada **Gambaran Besar Alur Tahapan** dengan panah `↓ (tambah fitur)`.
- [ ] Setiap satuan adalah **fitur yang bisa dijalankan**, bukan materi/konsep.
- [ ] Ada **Peta Alur Pengguna**, **Peta Peran & Hak Akses**, **Peta Database**, dan **Peta Route**.
- [ ] Jumlah tahap **8-15** dan tiap tahap punya checkpoint.
- [ ] Tiap tahap punya: Tujuan, Output Didemokan, Prasyarat, Modul Disentuh, Kriteria Selesai, Verifikasi.
- [ ] Link materi memakai path lengkap `[[Belajar/IT/Pemrograman/Project/Pembuatan <Nama>/Tahap N - .../N. Judul]]`.
- [ ] Kode di roadmap hanya **cuplikan inti**; kode lengkap ada di file materi.
- [ ] Ada **Ringkasan Tahapan** (tabel + tag versi).
- [ ] Ada penutup: deploy, dokumentasi, iterasi lanjutan.
- [ ] **Tidak** terasa seperti roadmap belajar (tidak ada "Level 1: belajar variabel").

---

**File terkait:**
- `Format Pembuatan Project.md` — roadmap versi (materi → implementasi), **beda** dengan format ini.
- `Format Penjelasan Roadmap Project.md` — menulis isi tiap tahap (source code lengkap + tracing).
- `Format Roadmap.md` — roadmap belajar bahasa.
- `Format Penjelasan Materi.md` — menulis materi konsep.
