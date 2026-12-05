# Format Penjelasan Roadmap Project — Ketentuan Penulisan Materi Tahap Project

> **Dokumen ini adalah KETENTUAN untuk AI.** Dipakai saat menulis **satu file materi tahap project** — yaitu panduan langkah demi langkah membangun **satu fitur** dari roadmap alur pembuatan project.
> **Berlaku untuk:** materi di folder `Belajar/IT/Pemrograman/Project/Pembuatan <Nama Aplikasi>/Tahap N - .../`.
> **Pasangan:** cara menyusun roadmap-nya ada di `Format Roadmap Pembuatan Project.md`.
> **Bedakan dengan:** `Format Penjelasan Materi Project.md` (materi langkah project versi lama, berjenjang level belajar).

---

## 0. Posisi & Perbedaan dengan Materi Project Lama

| | `Format Penjelasan Materi Project.md` (lama) | **Dokumen ini (baru)** |
|---|---|---|
| Pemicu | Poin roadmap versi (level belajar) | Poin roadmap alur pembuatan (tahap fitur) |
| Konteks | "Level 4: OOP dan PDO" | "Tahap 5: CRUD Produk" |
| Isi inti | Konsep + implementasi | **Source code lengkap** + **tracing end-to-end** |
| Code | SIAP PAKAI (sudah ada) | **Wajib lengkap** +itude tidak boleh ada `...` di file inti |
| Tracing | Alur logika | **Alur lengkap: Request HTTP → Route → Middleware → Controller → Query → Response** |
| Kriteria | Materi selesai = paham | Materi selesai = **fitur jalan & bisa diuji** |

> **Prinsip utama dokumen ini:** pembaca harus bisa **menyalin kode, menempelkannya, dan langsung melihat hasilnya** — lalu memahami **kenapa hasilnya begitu** lewat tracing.

---

## 1. Struktur Baku File Materi Tahap

Ikuti urutan heading berikut **persis**, jangan diacak, jangan dihilangkan:

| Urutan | Heading | Isi singkat |
|---|---|---|
| 1 | `# N. <Judul>` | Judul **dengan nomor** (nomor global lintas tahap) |
| 2 | `> **Tahap N · <Nama Tahap>** — <tagline>` | Baris konteks posisi materi ini |
| 3 | `---` | Pemisah |
| 4 | `## 1. Ringkasan & Konteks Tahap` | Apa yang dibangun, acceptance criteria, benang merah |
| 5 | `## 2. Penjelasan Singkat & Konsep Dasar` | Konsep inti + istilah kunci |
| 6 | `## 3. Fungsi & Kegunaan Utama` | Kenapa fitur ini perlu ada di aplikasi |
| 7 | `## 4. Daftar File yang Dibuat / Diubah` | Tabel file (wajib) |
| 8 | `## 5. Source Code Lengkap & Implementasi` | **Kode lengkap per file** (wajib) |
| 9 | `## 6. Tracing Kode Step-by-Step` | **Telusur end-to-end** (wajib) |
| 10 | `## 7. Cara Menguji (Verifikasi Manual)` | Tabel cara uji → hasil diharapkan |
| 11 | `## 8. Analogi Sederhana` | Analogi dunia nyata |
| 12 | `## 9. Kapan Harus Digunakan & Kasus Penggunaan` | Kapan dipakai, skenario nyata |
| 13 | `## 10. Aspek Keamanan & Best Practices (Critical)` | Keamanan + praktik terbaik (wajib) |
| 14 | `## 11. Kesalahan Umum & Debugging` | Gejala → penyebab → solusi |
| 15 | `## 12. Soal Latihan & Kunci Jawaban` | `### Tantangan 1`, `### Tantangan 2`, `### Jawaban & Pembahasan` |
| 16 | `---` + `**Lanjut ke:** [[...]]` | Footer navigasi |

> **Catatan nomor di H1:** materi project memakai **nomor** di H1 (berbeda dari materi konsep). Contoh: `# 7. Login Admin dengan Session dan Role`.

---

## 2. Aturan Isi Tiap Bagian

### `> **Tahap N · <Nama Tahap>** — <tagline>`
- Satu baris, menjelaskan posisi materi ini dalam perjalanan membangun aplikasi.
- Contoh: `> **Tahap 3 · Login & Register** — Dari halaman statis ke pintu masuk yang remembering siapa kamu.`

### `## 1. Ringkasan & Konteks Tahap`
- **Apa** yang dibangun di materi ini (1-2 kalimat).
- **Acceptance criteria** dalam blok `✅` — criteria yang bisa diuji.
- **Benang Merah**: kaitan ke materi sebelumnya (file/nomor) dan ke materi berikutnya.
- Kaitkan juga ke **tahap** sebelumnya/berikutnya di roadmap.

### `## 2. Penjelasan Singkat & Konsep Dasar`
- Ringkas, 2-4 paragraf. Teori panjang tidak boleh — sudah ada di materi konsep.
- Boleh mulai dari potongan kode mini untuk ilustrasi.
- Sertakan **tabel istilah kunci** bila banyak istilah baru (mis. session, middleware, repository).

### `## 3. Fungsi & Kegunaan Utama`
- Bullet list alasan praktis **kenapa fitur ini dipakai di aplikasi**.
- Fokus pada manfaat untuk aplikasi (kohesi, keamanan, maintainability), bukan teori.

### `## 4. Daftar File yang Dibuat / Diubah` (WAJIB)
Tabel yang memetakan file → peran. Wajib ada di setiap materi.

```markdown
| Tipe | File | Peran |
|---|---|---|
| ✨ Buat | `src/Controllers/AuthController.php` | Menangani request login & register |
| ✨ Buat | `src/Views/auth/login.php` | Tampilan form login |
| ✨ Buat | `database/schema.sql` | Menambah tabel `users` |
| ✏️ Ubah | `public/index.php` | Mendaftarkan route `/login` |
| 🗑️ Hapus | — | — |
```

> Jika materi ini membuat file baru yang nanti dipakai materi berikutnya, beri tanda **→ dipakai di Tahap N+1**.

### `## 5. Source Code Lengkap & Implementasi` (WAJIB — INTI DOKUMEN)

Bagian ini adalah **inti** materi tahap. Aturannya:

1. **Tampilkan struktur folder** yang relevan lebih dulu.
2. **Kode LENGKAP**, bukan potongan. Untuk file inti (file yang menjadi tulang punggung langkah ini), tulis **utuh dari baris pertama sampai terakhir** — tidak boleh ada `// ... (sisanya tidak berubah)`.
3. Setiap blok kode diberi **nama file** di atasnya, format:
   ```markdown
   **File: `src/Controllers/AuthController.php`**
   ```
4. **Konsisten** dengan roadmap: nama class, method, tabel, dan route harus sama persis.
5. **Komentar berbahasa Indonesia** pada baris penting.
6. **Sertakan SQL-nya** bila menyentuh database — jangan tulis "// query database" lalu berhenti.
7. **Sertakan HTML/CSS-nya** bila menyentuh tampilan — jangan tulis "// form login" lalu berhenti.
8. Tutup dengan **contoh pemakaian nyata** (request/URL yang dipakai) dan **hasil akhir** (screenshot naratif / response).

Contoh penanda file inti vs pendukung:

```markdown
### 📄 File Inti — `src/Core/Database.php`

> File ini adalah tulang punggung Tahap 1. Nyalakan **dengan** kode utuh di bawah.

**File: `src/Core/Database.php`**
```php
<?php
// ... kode utuh
```

### 📄 File Pendukung — `src/Controllers/AuthController.php`

**File: `src/Controllers/AuthController.php`**
```php
<?php
// bagian yang relevan saja — penanda tetap boleh
```
```

### `## 7. Cara Menguji (Verifikasi Manual)` (WAJIB)
Tabel: `# | Cara Uji | Hasil yang Diharapkan`. Minimal 3 baris, selalu menyertakan:
- Cara buka di browser (`http://nama-app.test/...`).
- Cara cek error (PHP error log / `php -l`).
- Cara memastikan fitur **tidak** bisa ditembus (mis. akses URL admin tanpa login).

### `## 8. Analogi Sederhana`
- Satu analogi yang konsisten dengan konteks aplikasi di roadmap.
- Contoh: aplikasi e-commerce → analogi **"Toko Samping Mall"** (pintu masuk = login, meja kasir = checkout, buku catatan stok = database).

### `## 9. Kapan Harus Digunakan & Kasus Penggunaan`
- Kapan fitur ini tepat dipakai, kapan tidak.
- Sebutkan **kasus nyata** dengan URL/alur konkret.

### `## 10. Aspek Keamanan & Best Practices (Critical)`
- **Wajib ada di setiap materi.** Bukan opsional.
- Sebutkan risiko spesifik fitur ini (XSS, SQLi, CSRF, session fixation, IDOR, kebocoran data, file upload).
- Tambahkan bullet **Best Practices** implementasi (WAJIB minimal 4).

### `## 11. Kesalahan Umum & Debugging`
- Daftar error nyata, format: **Gejala** → **Penyebab** → **Solusi**.
- Sertakan tips debugging (cara baca error log, `var_dump`, `error_log`).

### `## 12. Soal Latihan & Kunci Jawaban`
- Minimal **2 tantangan** (`### Tantangan 1`, `### Tantangan 2`) yang mengembangkan fitur (bukan mengulang).
- `### Jawaban & Pembahasan`: kode solusi + **pembahasan alur** (kenapa begitu).

### Footer
- `---` lalu `**Lanjut ke:** [[<materi berikutnya>]]`.

---

## 3. Bagian Wajib: Source Code Lengkap

### 3.1 Aturan "Lengkap"

| Aspek | Aturan |
|---|---|
| File inti | **100% utuh** — dari `<?php` sampai penutup. Tidak boleh ada `...` atau "// sisanya tidak berubah". |
| File pendukung | Boleh dipotong, **tapi** wajib ditandai eksplisit di mana letak potongannya. |
| Kode yang "nanti" | Dilarang menulis "implementasikan sisanya sendiri". |
| dependensi | Kalau kode butuh file lain, **file itu juga ditulis utuh** di materi yang sama, atau di-link eksplisit. |
| Query | Tulis SQL-nya utuh, bukan placeholder. |
| Tampilan | Tulis HTML-nya utuh, minimal sampai tag penutup utama. |
| Config | Tulis isi `.env`/konfigurasi yang relevan, bukan "//isi dengan konfigurasi kamu". |

### 3.2 Wajib Menyertakan Bila Bersifat

| Bila materi ini... | Wajib sertakan |
|---|---|
| Menambah tabel | Skema SQL (`CREATE TABLE`) + perintah migrate + seed data |
| Menambah route | Baris definisi route + cara mendaftarkannya |
| Menambah autentikasi | Cara hash password + cara cek password + regenerate session ID |
| Menambah form | Atribut `name`, `method`, `action`, token CSRF, dan Rules validasi |
| Menambah tampilan | Struktur folder aset (css/js) + potongan CSS yang dipakai |
| Menambah upload | Validasi MIME, batas ukuran, nama file aman, `move_uploaded_file` |

### 3.3 Komentar Wajib di Kode

Setiap file inti minimal punya 3 komentar yang menjelaskan **maksud**, bukan **apa yang tertulis**:

```php
// ✅ Bagus: menjelaskan alasan
// Pengecekan role dilakukan di sini, bukan di view, supaya URL aman walau diakses langsung.
if (!in_array($_SESSION['user']['role'], ['admin'], true)) {
    http_response_code(403);
    exit('Akses ditolak');
}

// ❌ Buruk: mengulang apa yang tertulis
// cek role
if ($role !== 'admin') { ... }
```

---

## 4. Bagian Wajib: Tracing Kode Step-by-Step

Tujuannya: pembaca melihat **persis apa yang terjadi** dari user menekan tombol sampai halaman tampil. Ini bedanya dengan materi konsep (yang tracing logika murni).

### 4.1 Aturan Penulisan Tracing

1. **Bahasa sederhana**, seperti menjelaskan ke teman. Tanpa jargon tanpa penjelasan.
2. **Tanpa analogi** di bagian ini (analogi ada di bagian 8).
3. Telusuri **urutan eksekusi nyata**, bukan urutan baris di file.
4. Setiap langkah menyebut **nilai yang berubah** (variabel, `$_SESSION`, isi database, isi `$params`).
5. Untuk loop/rekursi → **tabel iterasi**.
6. Untuk request database → tampilkan **SQL yang dijalankan** dan hasilnya.
7. Akhiri dengan **hasil akhir yang persis**: HTML yang tampil, JSON yang dikirim, atau baris database yang berubah.

### 4.2 Kerangka Tracing (WAJIB mengikuti)

````markdown
## 6. Tracing Kode Step-by-Step

Kita telusuri **skenario nyata** dari user menekan tombol sampai halaman tampil.

**Skenario**: Pembeli membuka `http://tokoku.test/login`, mengisi email `budi@mail.com` dan password `rahasia123`, lalu menekan tombol **Masuk**.

### Request dari browser

```http
POST /login HTTP/1.1
Host: tokoku.test
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=9f2a...

email=budi%40mail.com&password=rahasia123&csrf_token=7b1c...
```

### Langkah 1 — Front controller menerima request

`public/index.php` dijalankan...

### Langkah 2 — Router mencocokkan route

...

### Tabel ringkasan perubahan state

| Titik | `$_SESSION` | Tabel `users` | Halaman |
|---|---|---|---|

**Hasil akhir:** ...
````

### 4.3 Komponen Tracing yang Wajib Ada

| Komponen | Wajib? | Contoh |
|---|---|---|
| Request HTTP yang dikirim | ✅ | blok `http` berisi method, URL, body |
| Perjalanan file | ✅ | `public/index.php` → `src/Core/Router.php` → `src/Controllers/AuthController.php` |
| Perubahan nilai variabel | ✅ | "sekarang `$data['email']` berisi `budi@mail.com`" |
| SQL yang dijalankan | ✅ bila menyentuh DB | `SELECT * FROM users WHERE email = ?` |
| Perubahan `$_SESSION` | ✅ bila auth | sebelum/sesudah tabel |
| Tabel iterasi | ✅ bila ada loop | isi tabel iterasi |
| Hasil akhir persis | ✅ | potongan HTML/JSON yang benar-benar tampil |
| Penolakan / jalur gagal | ✅ minimal 1 | "kalau password salah, cabang mana yang diambil" |

### 4.4 Contoh Tracing Login (kerangka referensi)

````markdown
### Langkah 3 — Controller memvalidasi input

File `src/Controllers/AuthController.php` dipanggil. Isi `$_POST` sekarang:

| Key | Nilai | Keterangan |
|---|---|---|
| `email` | `budi@mail.com` | sudah di-decode dari `budi%40mail.com` |
| `password` | `rahasia123` | teks asli, **belum** di-hash |
| `csrf_token` | `7b1c...` | harus cocok dengan `$_SESSION['csrf_token']` |

Baris demi baris:

```php
$email    = trim($_POST['email'] ?? '');   // → "budi@mail.com"
$password = $_POST['password'] ?? '';       // → "rahasia123"

// Validasi CSRF lebih dulu: kalau tidak cocok, proses berhenti di sini
if (!hash_equals($_SESSION['csrf_token'], $_POST['csrf_token'] ?? '')) {
    http_response_code(403);
    exit('Token tidak valid');
}
```

Kalau tokennya salah, request berhenti di baris `exit()` — tidak ada query ke database sama sekali.

### Langkah 4 — Query ke database

SQL yang dijalankan:

```sql
SELECT id, name, email, password_hash, role, status
FROM users
WHERE email = 'budi@mail.com'
LIMIT 1;
```

Hasil: **1 baris**.

| Kolom | Nilai |
|---|---|
| `id` | `7` |
| `name` | `Budi Santoso` |
| `email` | `budi@mail.com` |
| `password_hash` | `$2y$12$8Kq1...` (60 karakter) |
| `role` | `customer` |

### Langkah 5 — Cek password

`password_verify('rahasia123', '$2y$12$8Kq1...')` → `true`.

> Password asli **tidak pernah** dibandingkan langsung dengan hash. Fungsi `password_verify` yang melakukan punching bcrypt di balik layar.

### Langkah 6 — Session diisi

Sebelum:

| `$_SESSION` | Isi |
|---|---|
| `csrf_token` | `7b1c...` |

Sesudah:

| `$_SESSION` | Isi |
|---|---|
| `csrf_token` | `7b1c...` (di-regenerate bersama session ID) |
| `user.id` | `7` |
| `user.name` | `Budi Santoso` |
| `user.role` | `customer` |
| `user.login_at` | `1763500800` |

### Tabel ringkasan perubahan state

| Titik | `$_SESSION` | Tabel `users` | Halaman |
|---|---|---|---|
| Sebelum login | `csrf_token` saja | 1 baris | `/login` (form) |
| Setelah query | `csrf_token` saja | 1 baris | `/login` (form) |
| Setelah verify | `csrf_token` saja | 1 baris | `/login` (form) |
| Setelah set session | + `user.*` | 1 baris | **redirect → `/dashboard`** |

**Hasil akhir:** user/browser diarahkan ke `http://tokoku.test/dashboard`, dan di pojok kanan atas tampil sapaan **"Halo, Budi"**. Password asli tidak pernah disimpan di mana pun.
````

---

## 5. Aturan Gaya Bahasa & Kode

- **Bahasa: Indonesia**, praktis dan jelas. Boleh "kamu", tidak kaku.
- Fokus **implementasi**, bukan teori panjang (teori ada di materi konsep).
- **Code comment berbahasa Indonesia.**
- **Konsisten** dengan aplikasi di roadmap: nama class/variabel/tabel/route nyambung antar-file.
- **Setiap materi menyentuh keamanan.**
- **Panjang wajar**: 120-300 baris per file. Code yang lengkap boleh lebih.
- **Selalu ada contoh pemakaian** + cara menguji, bukan cuma definisi.

---

## 6. Template Lengkap (copy-paste)

````markdown
# N. <Judul> — <Subjudul>

> **Tahap N · <Nama Tahap>** — <tagline>

---

## 1. Ringkasan & Konteks Tahap

Materi ini membangun **<fitur>** pada <nama aplikasi>.

**Benang Merah**: materi sebelumnya ([[<file sebelumnya>]]) sudah menyiapkan <dasar>; materi ini menambah <hasil>; materi berikutnya ([[<file berikutnya>]]) akan <manfaat>.

### Kriteria Selesai

```
✅ <criteria 1>
✅ <criteria 2>
```

## 2. Penjelasan Singkat & Konsep Dasar

<2-4 paragraf>

| Istilah | Arti |
|---|---|
| <istilah> | <penjelasan singkat> |

## 3. Fungsi & Kegunaan Utama

- <manfaat 1>
- <manfaat 2>

## 4. Daftar File yang Dibuat / Diubah

| Tipe | File | Peran |
|---|---|---|
| ✨ Buat | `<path>` | <peran> |
| ✏️ Ubah | `<path>` | <peran> |

## 5. Source Code Lengkap & Implementasi

### 📁 Struktur Folder yang Tersentuh

```
<pohon folder>
```

### 📄 File Inti — `<path>`

> File ini adalah tulang punggung <fitur>. Tulis **utuh**.

**File: `<path>`**
```<bahasa>
<kode lengkap>
```

### 📄 File Pendukung — `<path>`

**File: `<path>`**
```<bahasa>
<kode>
```

### Contoh Pemakaian

```<bahasa>
<contoh pemakaian>
```

## 6. Tracing Kode Step-by-Step

<Skenario nyata>

**Skenario**: <apa yang dilakukan user>

### Request yang Dikirim

```http
<request>
```

### Langkah 1 — <nama langkah>

<penjelasan>

### Langkah 2 — <nama langkah>

<penjelasan>

### Tabel Ringkasan Perubahan State

| Titik | <state 1> | <state 2> | Halaman |
|---|---|---|---|

**Hasil akhir**: <hasil persis>

## 7. Cara Menguji (Verifikasi Manual)

| # | Cara Uji | Hasil yang Diharapkan |
|---|---|---|
| 1 | <cara> | <hasil> |

## 8. Analogi Sederhana

<analogi>

## 9. Kapan Harus Digunakan & Kasus Penggunaan

- <kapan dipakai>
- <kasus nyata>

## 10. Aspek Keamanan & Best Practices (Critical)

- **Risiko**: <risiko spesifik fitur ini>

**Best Practices:**
- <praktik 1>
- <praktik 2>

## 11. Kesalahan Umum & Debugging

- **<gejala>** → <penyebab> → <solusi>

## 12. Soal Latihan & Kunci Jawaban

### Tantangan 1
<soal>

### Tantangan 2
<soal>

### Jawaban & Pembahasan
```<bahasa>
<solusi>
```
> **Pembahasan alur:** <penjelasan>

---
**Lanjut ke:** [[<materi berikutnya>]]
````

---

## 7. Checklist Kualitas Materi Tahap Project

- [ ] H1 **memakai nomor** (`# N. Judul`), sesuai nomor di roadmap.
- [ ] Ada blockquote `> **Tahap N · <Nama Tahap>** — <tagline>`.
- [ ] Ada **semua 12 bagian** sesuai urutan.
- [ ] Ada **Kriteria Selesai** di bagian 1.
- [ ] Ada **tabel Daftar File yang Dibuat / Diubah**.
- [ ] Ada **source code lengkap** — file inti ditulis utuh, tidak ada `...`.
- [ ] Ada **tracing end-to-end**: request HTTP → route → controller → query → response.
- [ ] Tracing memakai **bahasa sederhana**, tanpa analogi, dan menyebut **nilai yang berubah**.
- [ ] Tracing punya **tabel perubahan state** dan **hasil akhir yang persis**.
- [ ] Ada **Cara Menguji** minimal 3 baris, termasuk uji negatif (fitur tidak bisa ditembus).
- [ ] Ada **pembahasan keamanan** (bagian 10) dengan minimal 4 best practice.
- [ ] Ada **2 tantangan** + jawaban & pembahasan.
- [ ] Ada "Benang Merah" yang mengaitkan ke materi & tahap sebelumnya/sesudahnya.
- [ ] Diakhiri `**Lanjut ke:** [[...]]`.

---

**File terkait:**
- `Format Roadmap Pembuatan Project.md` — menyusun roadmap alur pembuatan project.
- `Format Pembuatan Project.md` — roadmap versi (materi → implementasi).
- `Format Penjelasan Materi Project.md` — format materi langkah project versi lama.
- `Format Penjelasan Materi.md` — menulis materi konsep.
