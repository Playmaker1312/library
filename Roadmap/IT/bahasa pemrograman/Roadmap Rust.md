
# 🗺 Roadmap Rust: Dari Hello World ke Layanan Pustaka yang Aman dan Cepat

## Filosofi Roadmap Ini

> **"Rust tidak membuatmu lebih pintar dengan menghilangkan kesulitan, melainkan dengan memindahkan kesulitan ke saat kompilasi."** — Kompilator Rust menolak kode yang berpotensi memakai memori yang sudah dibebaskan, data race, atau nilai kosong yang tidak ditangani. Penolakan ini terasa menyebalkan di awal, tetapi justru itu yang membuat program Rust aman tanpa garbage collector. Roadmap ini sengaja menunda konsep berat seperti ownership sampai fondasi sintaks sudah kuat, supaya pembaca tidak tenggelam dalam error kompilator yang belum bisa dibaca.

### Prinsip Desain

- **Satu Project, Tumbuh Bersama**: membangun **Pustaka** (sistem perpustakaan) dari CLI sederhana → katalog dengan struct dan enum → penyimpanan file dengan error handling → abstraksi dengan trait → konkurensi → layanan web API yang diuji dan siap dirilis.
- **Kompilator Sebagai Mentor**: pesan error Rust dibaca sebagai bagian dari materi, bukan halangan. Level 1 sudah melatih kebiasaan ini.
- **Konsep Berat Bertahap**: di Level 1 hanya dipakai tipe yang disalin nilainya (Copy) agar ownership belum muncul. Ownership baru diajarkan di Level 3 setelah sintaks dan tipe data kokoh.
- **Aman Tanpa Null dan Tanpa Exception**: `Option` dan `Result` diperkenalkan sebagai pengganti null dan exception, dan dipakai konsisten sampai level terakhir.
- **Benang Merah Eksplisit**: setiap langkah terhubung ke langkah sebelum dan sesudahnya.
- **Ekosistem Sejak Awal**: Cargo, rustfmt, clippy, dan cargo test dipakai sejak Level 1, bukan dipelajari di akhir.

### Prasyarat Sebelum Memulai

Sebelum roadmap ini, pastikan sudah memahami:
├── Penggunaan terminal dasar (pindah folder, membuat folder, menjalankan perintah)
├── Logika dasar: variabel, percabangan, perulangan, dan fungsi
├── Pernah menulis program sederhana di bahasa apa pun (disarankan sudah menyelesaikan Roadmap Python AI Engineering)
└── Git dasar (init, add, commit)

---

## 📋 Gambaran Besar — Apa yang Akan Dibangun

Level 1: "Fondasi Rust" — sintaks, tipe, kontrol alur, fungsi, dan I/O → CLI menu Pustaka (data di memori)
↓ (enhance)
Level 2: "Data Terstruktur" — Vec, HashMap, String, struct, enum, dan Option → katalog dengan model buku yang rapi
↓ (enhance)
Level 3: "Ownership & Memori" — kepemilikan, borrowing, lifetime, dan smart pointer → fungsi analisis katalog tanpa menyalin data
↓ (enhance)
Level 4: "Error, Modul & File" — Result, ?, modul, crate, dan serde → katalog tersimpan di JSON dengan error handling
↓ (enhance)
Level 5: "Abstraksi & Fungsional" — generics, trait, closure, iterator, dan macro → penyimpanan berbasis trait (JSON dan memori)
↓ (enhance)
Level 6: "Konkurensi & Async" — thread, channel, Arc/Mutex, tokio, dan tracing → pencarian paralel dan pengecekan stok di latar belakang
↓ (enhance)
Level 7: "Layanan & Produksi" — testing, Axum, sqlx, release, Docker, dan CI → API Pustaka yang siap dirilis

> **Catatan**: semua link `[[...]]` pada roadmap ini berstatus **belum dibuat**. Buat file materinya dengan **Format Penjelasan Materi.md** sesuai urutan nomor.

---

## 🟢 LEVEL 1: FONDASI RUST (Minggu 1-4)

> **Tema**: _Menulis, mengompilasi, dan menjalankan program Rust dengan sintaks, tipe, dan kontrol alur yang benar._
> **Benang Merah**: Awal roadmap → Level 1 (sintaks dan fungsi) → Level 2 (Vec dan struct menyimpan data katalog)
> **Output**: CLI `pustaka` yang menampilkan menu, menerima input, dan dapat menambah serta menampilkan buku (data masih di memori).

---

### A. Instalasi dan Variabel

> 💡 **Mengapa dimulai di sini?** Sebelum menulis logika, kamu perlu tahu bagaimana Rust dipasang, dibangun, dan dijalankan. Cargo adalah pusat kerja setiap proyek Rust, mulai dari compile, dependensi, test, hingga rilis.

Benang Merah Bagian A: Instalasi & Cargo → variabel yang aman secara default (immutable) → tipe data.

1. [[1. Instalasi & Cargo — Toolchain, rustup, dan Proyek Pertama]]
   - `rustup` memasang toolchain. `cargo new`, `cargo build`, `cargo run`, dan `cargo check` yang lebih cepat.
   - Struktur proyek: `Cargo.toml`, `src/main.rs`, dan folder `target/`.
   - _Langkah konkret_: buat proyek `pustaka` dengan `cargo new pustaka` dan jalankan `cargo run`.

2. [[2. Variabel — Immutable secara Default, Mutable dengan mut]]
   - `let`, `let mut`, shadowing, dan `const` dengan tipe wajib. Variabel immutable adalah default.
   - Mengapa Rust memilih immutable: perubahan data yang tidak disadari menjadi sumber bug.
   - _Langkah konkret_: buat konstanta `MAKS_BUKU` dan tunjukkan perbedaan shadowing dengan `mut`.

---

### B. Tipe Data dan Operator

> 💡 **Mengapa?** Rust adalah bahasa bertipe statis dengan inferensi tipe. Ukuran setiap tipe diketahui saat kompilasi, dan inilah yang memungkinkan Rust tanpa garbage collector tetap efisien.

Benang Merah Bagian B: Variabel (A) → tipe primitif dan tuple → operator dan konversi tipe.

3. [[3. Tipe Data Primitif — Integer, Float, bool, char, dan Tuple]]
   - `i32`, `u8`, `usize`, `f64`, `bool`, `char` (Unicode), dan tuple. Tipe unit `()`.
   - Inferensi tipe dan anotasi `let x: u32 = 5`. Literal dengan sufiks seperti `10u8`.
   - _Langkah konkret_: simpan tahun terbit (`u16`), harga (`f64`), dan status tersedia (`bool`) dalam satu tuple.

4. [[4. Operator — Aritmetika, Logika, Perbandingan, dan Bitwise]]
   - `+ - * / %`, `&& || !`, `== != < >`, operator bitwise, dan perilaku overflow (panic di debug, wrapping di release).
   - Method `checked_add`, `wrapping_add`, dan `saturating_add` untuk mengontrol overflow secara eksplisit.
   - _Langkah konkret_: hitung total stok buku dengan `checked_add` dan tangani kasus overflow.

5. [[5. Type Casting — as, From/Into, dan TryFrom]]
   - `as` untuk konversi numerik yang bisa kehilangan data. `From` dan `Into` untuk konversi yang selalu aman. `TryFrom` untuk konversi yang bisa gagal.
   - Mengapa Rust tidak melakukan konversi implisit antar tipe numerik.
   - _Langkah konkret_: ubah input tahun dari `String` ke `u16` dengan `TryFrom` atau `parse`, dan tangani kegagalannya.

---

### C. Kontrol Alur

> 💡 **Mengapa?** Di Rust, `if` dan `loop` adalah ekspresi yang menghasilkan nilai. Cara berpikir ini membuat kode lebih ringkas dan mengurangi variabel sementara.

Benang Merah Bagian C: Tipe & operator (B) → `if` sebagai ekspresi → loop yang bisa mengembalikan nilai → fungsi (D).

6. [[6. Condition — if sebagai Ekspresi dan Batasan Tipe]]
   - `if` harus menghasilkan tipe yang sama di semua cabang. Tidak ada truthy/falsy: kondisi harus `bool`.
   - `match` akan dibahas penuh di Level 2 setelah enum dikenal.
   - _Langkah konkret_: tentukan label "Tersedia" atau "Dipinjam" dengan `if` sebagai ekspresi.

7. [[7. Looping — loop, while, for, Range, dan Label]]
   - `loop` yang bisa mengembalikan nilai lewat `break value`. `for` dengan range `0..n` dan `0..=n`. Label `'luar: loop` untuk keluar dari loop bersarang.
   - _Langkah konkret_: jalankan menu CLI dengan `loop` sampai pengguna memilih keluar.

---

### D. Fungsi, I/O, dan Membaca Error

> 💡 **Mengapa?** Program mulai panjang, dan fungsi adalah unit pertama untuk memecah logika. Membaca pesan kompilator juga harus dikuasai sekarang, karena akan dipakai di setiap level berikutnya.

Benang Merah Bagian D: Loop menu (C) → fungsi dengan tipe parameter wajib → input/output → pesan kompilator sebagai panduan perbaikan.

8. [[8. Function — Parameter Bertipe, Return, dan Expression]]
   - `fn nama(param: Tipe) -> Tipe`. Parameter wajib bertipe. Return terakhir tanpa titik koma. `return` eksplisit untuk early return.
   - Perbedaan statement dan expression, dengan titik koma sebagai pemisah.
   - _Langkah konkret_: pecah menu menjadi `tampilkan_menu()`, `tambah_buku()`, dan `hitung_rata_rata()`.

9. [[9. Input/Output — println!, Macro Format, dan stdin]]
   - `println!`, `print!`, `eprintln!` untuk stderr. `format!` menghasilkan `String`. Placeholder `{}` dan `{:?}` (Debug).
   - Membaca input dengan `std::io::stdin().read_line(&mut buffer)`.
   - Sebagian `String` dipakai di sini sebagai alat. Konsep kepemilikannya dibahas di Level 3.
   - _Langkah konkret_: baca judul dan tahun dari terminal, lalu tampilkan dengan format yang rapi.

10. [[10. Membaca Compiler Error — Peta Perbaikan dari Kompilator]]
    - Anatomi pesan error: kode `E0xxx`, lokasi, label, dan saran `help:`. Gunakan `rustc --explain E0308`.
    - Kebiasaan: perbaiki error pertama dulu, lalu jalankan `cargo check` lagi.
    - _Langkah konkret_: buat lima kesalahan sengaja (tipe salah, variabel immutable diubah, typo nama), lalu catat pesan dan perbaikannya di `CATATAN_ERROR.md`.

---

### 🏁 Checkpoint Level 1

✅ Checklist sebelum lanjut ke Level 2:

PEMAHAMAN:
├── Bisa menjelaskan mengapa variabel Rust immutable secara default
├── Bisa menjelaskan perbedaan statement dan expression
├── Bisa menjelaskan perbedaan `as`, `From`, dan `TryFrom`
└── Bisa membaca pesan error kompilator dan mengambil saran perbaikannya

PROYEK:
├── CLI `pustaka` dengan menu: tambah, lihat, keluar
├── Logika utama dibagi minimal ke 3 fungsi
└── Data masih di memori (belum disimpan)

KEBIASAAN (HABIT):
├── Jalankan `cargo check` sebelum `cargo run`
└── Jalankan `cargo fmt` sebelum commit

Commit: `feat: cli pustaka dasar dengan menu dan fungsi`

---

## 🟢 LEVEL 2: DATA TERSTRUKTUR (Minggu 5-8)

> **Tema**: _Menyimpan dan memodelkan data secara terstruktur dengan koleksi, teks, struct, dan enum, tanpa kehadiran null._
> **Benang Merah**: Level 1 (fungsi dan menu) → Level 2 (koleksi, struct, enum) → Level 3 (kepemilikan data yang dibuat di sini)
> **Output**: Katalog buku dengan model `Buku` berbasis struct, status berbasis enum, pencarian dengan `HashMap`, dan tidak ada `unwrap()` yang berisiko.

---

### A. Koleksi

> 💡 **Mengapa?** Katalog berisi banyak item. Di Rust, pilihan koleksi memengaruhi performa dan keamanan. `Vec` untuk urutan, `HashMap` untuk pencarian cepat, dan `VecDeque` untuk antrean.

Benang Merah Bagian A: Fungsi (L1) → `Vec` menyimpan katalog → `HashMap` untuk pencarian → struktur data khusus.

11. [[11. Array & Vec — Indexed Collection dan Operasi Dasarnya]]
    - Array `[T; N]` berukuran tetap. `Vec<T>` berukuran dinamis: `push`, `pop`, `len`, `iter`, dan akses `get` yang mengembalikan `Option`.
    - Vec dua dimensi `Vec<Vec<T>>` sebagai matriks sederhana (persiapan untuk pengolahan data).
    - _Langkah konkret_: simpan katalog dalam `Vec<String>` lalu cetak buku ke-2 dengan `get(1)`.

12. [[12. Data Structures — HashMap, HashSet, BTreeMap, dan VecDeque]]
    - `HashMap<K, V>` untuk pencarian berdasarkan ISBN. `HashSet<T>` untuk kategori unik. `BTreeMap` untuk data terurut. `VecDeque` untuk antrean peminjaman (FIFO). Stack cukup dengan `Vec` (`push` dan `pop`).
    - _Langkah konkret_: ubah katalog menjadi `HashMap<String, String>` dengan ISBN sebagai key, dan simpan kategori unik dalam `HashSet`.

---

### B. Teks

> 💡 **Mengapa?** Teks di Rust berbasis UTF-8, dan ada dua jenis utama: `String` dan `&str`. Memahami perbedaannya sangat penting sebelum masuk ke ownership.

Benang Merah Bagian B: Koleksi (A) → memproses teks dari input pengguna → struct (C) akan menyimpan teks yang sudah bersih.

13. [[13. String Manipulation — String, &str, UTF-8, dan Method Teks]]
    - `String` (dapat diubah dan dimiliki) vs `&str` (slice teks). Indexing byte tidak langsung: gunakan `chars()` untuk karakter.
    - `trim`, `split_whitespace`, `to_lowercase`, `replace`, `starts_with`, `parse::<T>()`, dan `format!`.
    - _Langkah konkret_: normalisasi judul buku (trim dan huruf kapital di awal kata), lalu uji dengan judul berbahasa Indonesia yang memakai karakter non-ASCII.

---

### C. Tipe Kustom: Struct, Enum, dan Option

> 💡 **Mengapa?** Buku bukan sekadar tupel atau string. Struct memberi nama pada data, enum memodelkan kemungkinan yang terbatas, dan `Option` menggantikan null. Inilah dasar pemodelan domain di Rust.

Benang Merah Bagian C: String (B) → struct menyatukan data buku → enum menyatakan status → `Option` menangani data yang mungkin tidak ada.

14. [[14. Struct — Named Struct, Tuple Struct, dan impl]]
    - `struct Buku { judul: String, ... }`, inisialisasi, field access, `impl` block, method `&self`, dan associated function `new()`.
    - Struct update syntax `..` dan `#[derive(Debug, Clone)]`.
    - _Langkah konkret_: ganti tuple buku dengan `struct Buku` dan tambahkan method `ringkasan(&self) -> String`.

15. [[15. Enum & match — Pattern Matching yang Exhaustive]]
    - `enum StatusBuku { Tersedia, Dipinjam { oleh: String }, Hilang }`. `match` harus menangani semua varian (exhaustive).
    - `if let` dan `while let` untuk pola yang hanya menangani satu varian.
    - _Langkah konkret_: modelkan status buku dengan enum dan tampilkan pesan berbeda untuk setiap varian lewat `match`.

16. [[16. Option — Mengganti null dengan Tipe yang Eksplisit]]
    - `Option<T>` dengan `Some(T)` dan `None`. Method `unwrap_or`, `map`, `and_then`, dan operator `?` (dibahas lagi di Level 4).
    - Hindari `unwrap()` pada input pengguna. Gunakan `match` atau `unwrap_or`.
    - _Langkah konkret_: fungsi `cari_buku(isbn) -> Option<&Buku>` yang menampilkan pesan ramah ketika buku tidak ditemukan.

---

### 🏁 Checkpoint Level 2

✅ Checklist sebelum lanjut ke Level 3:

PEMAHAMAN:
├── Bisa menjelaskan perbedaan `String` dan `&str`
├── Bisa memilih koleksi yang tepat: Vec, HashMap, HashSet, VecDeque
├── Bisa menjelaskan mengapa `match` harus exhaustive
└── Bisa menjelaskan mengapa Option lebih aman daripada null

PROYEK:
├── Model `Buku` berbasis struct dengan method
├── Status buku berbasis enum
├── Pencarian dengan `HashMap` berdasarkan ISBN
└── Katalog masih di memori, tetapi tidak ada `unwrap()` pada input pengguna

KEBIASAAN (HABIT):
├── Jalankan `cargo clippy` dan perbaiki peringatan yang muncul
└── Tulis unit test sederhana untuk fungsi normalisasi teks

Commit: `refactor: model buku dengan struct, enum, dan option`

---

## 🔵 LEVEL 3: OWNERSHIP & MEMORI (Minggu 9-12)

> **Tema**: _Memahami bagaimana Rust mengelola memori tanpa garbage collector melalui ownership, borrowing, dan lifetime._
> **Benang Merah**: Level 2 (struct dan koleksi) → Level 3 (kepemilikan dan peminjaman) → Level 4 (error dan file yang memakai pola peminjaman)
> **Output**: Fungsi analisis katalog yang meminjam data (`&[Buku]`) tanpa menyalin, smart pointer untuk struktur rekursif, dan penjelasan tertulis mengapa borrow checker menolak kode tertentu.

---

### A. Kepemilikan dan Peminjaman

> 💡 **Mengapa dimulai di sini?** Ini inti Rust. Setelah struct dan koleksi dikuasai, pertanyaan "siapa yang memiliki data ini?" menjadi relevan. Hampir semua error kompilator di Rust berasal dari konsep di bagian ini.

Benang Merah Bagian A: Struct dan `Vec` (L2) → ownership saat data dipindah → borrowing saat data dipinjam → lifetime saat peminjaman harus dijamin.

17. [[17. Ownership — Move, Drop, Copy, dan Clone]]
    - Setiap nilai punya satu pemilik. Saat dipindah (`move`), pemilik lama tidak bisa dipakai lagi. Tipe `Copy` (integer, bool) disalin, tipe `String` dipindah.
    - `clone()` untuk menyalin data yang dimiliki secara eksplisit. `Drop` terjadi otomatis saat pemilik keluar scope.
    - _Langkah konkret_: buat kode yang gagal karena `String` dipindah, lalu perbaiki dengan `clone()` dan jelaskan biayanya.

18. [[18. Reference & Borrowing — &T, &mut T, dan Aturan Borrow Checker]]
    - `&T` banyak peminjam immutable, atau `&mut T` satu peminjam mutable, tetapi tidak keduanya bersamaan.
    - Borrow checker memastikan referensi tidak pernah menunjuk ke data yang sudah tidak ada (dangling reference).
    - _Langkah konkret_: tulis fungsi `hitung_buku(katalog: &[Buku]) -> usize` dan fungsi `tambah_stok(katalog: &mut Vec<Buku>)`.

19. [[19. Scope & Lifetime — Masa Hidup Referensi dan Anotasi 'a]]
    - Scope menentukan kapan data di-drop. Lifetime adalah label untuk memastikan referensi tidak hidup lebih lama daripada datanya.
    - Anotasi `fn judul_terpanjang<'a>(a: &'a str, b: &'a str) -> &'a str`. Lifetime elision membuat anotasi sering tidak perlu ditulis.
    - _Langkah konkret_: buat fungsi yang mengembalikan referensi ke buku dalam katalog, lalu tambahkan anotasi lifetime dan pahami mengapa diperlukan.

---

### B. Smart Pointer dan Memori

> 💡 **Mengapa?** Tidak semua data cukup disimpan di stack. Struktur rekursif, data yang dibagi banyak pemilik, dan data yang perlu diubah lewat referensi immutable memerlukan smart pointer.

Benang Merah Bagian B: Ownership dan borrowing (A) → heap dan `Box` → `Rc` dan `RefCell` → Drop dan RAII.

20. [[20. Smart Pointer — Box, Rc, dan RefCell]]
    - `Box<T>` untuk data di heap dan tipe rekursif (`enum Daftar { Node(Box<Daftar>) }`). `Rc<T>` untuk banyak pemilik (single-thread). `RefCell<T>` untuk mutasi interior dengan pengecekan saat runtime.
    - Peringatan: `Rc` dan `RefCell` di single-thread. Untuk multi-thread, gunakan `Arc` dan `Mutex` di Level 6.
    - _Langkah konkret_: buat linked list sederhana dengan `Box` untuk riwayat aktivitas pustaka.

21. [[21. Memori tanpa GC — Stack, Heap, dan Trait Drop]]
    - Ukuran tipe diketahui saat kompilasi (stack). Data dinamis di heap. `Drop` menjalankan pembersihan saat nilai keluar scope (RAII). Tidak ada garbage collector dan tidak ada `free` manual.
    - Perbandingan dengan bahasa yang memakai GC (seperti Python dari roadmap sebelumnya): kapan memori dibebaskan dan mengapa latensinya bisa lebih terprediksi.
    - _Langkah konkret_: implementasi `Drop` untuk `KoneksiBasisData` dan tunjukkan urutan pembersihan dengan `println!`.

---

### 🏁 Checkpoint Level 3

✅ Checklist sebelum lanjut ke Level 4:

PEMAHAMAN:
├── Bisa menjelaskan aturan ownership dan kapan terjadi move
├── Bisa menjelaskan aturan `&T` dan `&mut T` secara bersamaan
├── Bisa membaca anotasi lifetime pada fungsi sederhana
└── Bisa menjelaskan kapan memakai Box, Rc, atau RefCell

PROYEK:
├── Fungsi analisis katalog memakai `&[Buku]` tanpa clone yang tidak perlu
├── Riwayat aktivitas memakai struktur rekursif dengan Box
└── Minimal satu tipe mengimplementasikan Drop

KEBIASAAN (HABIT):
├── Sebelum memakai `clone()`, tanyakan apakah referensi cukup
└── Tulis catatan singkat untuk setiap error borrow checker yang berhasil diperbaiki

Commit: `feat: analisis katalog dengan borrowing dan smart pointer`

---

## 🔵 LEVEL 4: ERROR, MODUL, & FILE (Minggu 13-15)

> **Tema**: _Menangani kegagalan secara eksplisit, memecah proyek menjadi modul dan crate, serta menyimpan data ke file._
> **Benang Merah**: Level 3 (peminjaman dan kepemilikan) → Level 4 (Result dan modul) → Level 5 (abstraksi untuk penyimpanan)
> **Output**: Katalog tersimpan di `data/buku.json` dengan serde, kode terbagi ke modul, dan semua kegagalan I/O ditangani lewat `Result`.

---

### A. Error Handling

> 💡 **Mengapa?** Rust tidak punya exception. Kegagalan yang bisa diprediksi, seperti file tidak ada atau JSON rusak, direpresentasikan sebagai nilai `Result`. Kamu dipaksa menanganinya, dan inilah yang membuat program lebih andal.

Benang Merah Bagian A: Option (L2) → Result untuk kegagalan → operator `?` untuk meneruskan error → tipe error sendiri.

22. [[22. Error Handling — Result, panic!, unwrap, expect, dan Operator ?]]
    - `Result<T, E>` dengan `Ok` dan `Err`. `panic!` hanya untuk bug, bukan untuk kegagalan yang bisa diprediksi. Operator `?` meneruskan error ke pemanggil.
    - Perbedaan `unwrap` dan `expect`, serta kapan keduanya boleh dipakai (contoh: di test atau prototipe).
    - _Langkah konkret_: ubah fungsi `muat_katalog` agar mengembalikan `Result` dan gunakan `?` di pemanggilnya.

23. [[23. Custom Error — Enum Error, Trait std::error::Error, thiserror, dan anyhow]]
    - Enum error sendiri yang mewakili kegagalan domain: `NotFound`, `FileRusak`, `IoError`. Implementasi `Display` dan `std::error::Error`. `From` untuk konversi otomatis dengan `?`.
    - `thiserror` untuk library dan `anyhow` untuk aplikasi.
    - _Langkah konkret_: buat `PustakaError` dengan minimal tiga varian dan konversi `From<std::io::Error>`.

---

### B. Modularitas dan Ekosistem Crate

> 💡 **Mengapa?** Proyek yang tumbuh membutuhkan batas yang jelas antara bagian-bagiannya. Modul mengatur visibilitas, dan Cargo mengatur dependensi dan versi.

Benang Merah Bagian B: Error yang jelas (A) → modul memisahkan tanggung jawab → crate eksternal untuk JSON dan error.

24. [[24. Modularitas — mod, pub, use, dan Struktur Crate]]
    - `mod buku;` dengan file `buku.rs` atau folder `buku/mod.rs`. `pub` untuk visibilitas. `use crate::...` untuk impor. Perbedaan library crate (`lib.rs`) dan binary crate (`main.rs`).
    - _Langkah konkret_: pecah kode menjadi `src/lib.rs`, `src/model.rs`, `src/storage.rs`, dan `src/main.rs`.

25. [[25. Crate & Cargo — Dependensi, Versi, dan Feature]]
    - `Cargo.toml` `[dependencies]`, versi semantik, `cargo add`, `cargo update`, dan `Cargo.lock`. Feature flags (contoh: `serde` dengan `derive`).
    - Cek crate di crates.io dan baca dokumentasinya sebelum menambah dependensi.
    - _Langkah konkret_: tambahkan `serde`, `serde_json`, `thiserror`, dan jelaskan fungsi masing-masing di `CATATAN_DEPENDENSI.md`.

---

### C. File Handling

> 💡 **Mengapa?** Data yang hilang saat program ditutup tidak berguna. Di Rust, serialisasi data dengan serde dilakukan secara compile-time, sehingga banyak kesalahan format terdeteksi sebelum program berjalan.

Benang Merah Bagian C: Modul dan crate (B) → file I/O dengan `std::fs` → serialisasi JSON dengan serde.

26. [[26. File Handling & Serde — Membaca dan Menulis JSON]]
    - `std::fs::read_to_string`, `std::fs::write`, `BufReader`, dan `#[derive(Serialize, Deserialize)]`. Jalur file relatif dan `std::path::Path`.
    - Pengujian: file tidak ada, file kosong, dan JSON rusak harus menghasilkan `Err`, bukan panic.
    - _Langkah konkret_: simpan dan muat katalog dari `data/buku.json`, lalu uji ketiga kasus error di atas.

---

### 🏁 Checkpoint Level 4

✅ Checklist sebelum lanjut ke Level 5:

PEMAHAMAN:
├── Bisa menjelaskan perbedaan `panic!` dan `Result`
├── Bisa menjelaskan fungsi operator `?`
├── Bisa menjelaskan cara `pub` dan `use` mengatur visibilitas
└── Bisa menjelaskan peran Cargo.lock

PROYEK:
├── Katalog tersimpan dan termuat dari `data/buku.json`
├── Kode terbagi minimal menjadi 3 modul
├── Error domain memakai enum sendiri
└── Tidak ada `unwrap()` di jalur I/O

KEBIASAAN (HABIT):
├── Jalankan `cargo test` setelah setiap perubahan modul
└── Jangan commit `target/` (pastikan ada di `.gitignore`)

Commit: `feat: penyimpanan json dengan error handling dan modul`

---

## 🟡 LEVEL 5: ABSTRAKSI & FUNGSIONAL (Minggu 16-19)

> **Tema**: _Membangun kode yang fleksibel lewat generics dan trait, serta menulis logika yang ringkas dengan closure dan iterator._
> **Benang Merah**: Level 4 (penyimpanan konkret JSON) → Level 5 (trait untuk penyimpanan apa pun) → Level 6 (konkurensi pada abstraksi yang sama)
> **Output**: Trait `Penyimpanan` dengan dua implementasi (JSON dan memori), pipeline pencarian dengan iterator, dan macro sederhana untuk membuat katalog awal.

---

### A. Generics dan Trait

> 💡 **Mengapa dimulai di sini?** Setelah modul dan error siap, kebutuhan berikutnya adalah menulis kode yang bekerja untuk banyak tipe tanpa menduplikasi logika. Trait adalah mekanisme abstraksi utama Rust, pengganti interface dan inheritance.

Benang Merah Bagian A: Modul (L4) → generics untuk fungsi dan struct → trait sebagai kontrak perilaku.

27. [[27. Generics — Fungsi dan Struct Generik, Trait Bound, dan where]]
    - `fn cari<T: PartialEq>(...)`, `struct Pasangan<T>`, dan `where` untuk bound yang panjang. Monomorphization: kompilator membuat versi konkret untuk setiap tipe.
    - _Langkah konkret_: buat fungsi `cari_terbesar<T: PartialOrd>(items: &[T]) -> Option<&T>`.

28. [[28. Trait — Definisi, Implementasi, Default Method, dan dyn]]
    - `trait Penyimpanan { fn simpan(&self, ...) -> Result<...>; }`. Implementasi `impl Trait for Tipe`. Default method. Static dispatch (`impl Trait`) vs dynamic dispatch (`Box<dyn Trait>`).
    - Trait dari standar yang sering dipakai: `Display`, `Debug`, `Clone`, `PartialEq`, `From`, `Iterator`.
    - _Langkah konkret_: definisikan trait `Penyimpanan` dan buat implementasi `PenyimpananJson` serta `PenyimpananMemori`.

29. [[29. OOP di Rust — Struct, impl, Trait, dan Komposisi tanpa Inheritance]]
    - Encapsulation lewat visibilitas field (`pub` dan privat). Polymorphism lewat trait. Rust sengaja tidak punya inheritance; gantinya adalah komposisi dan default method.
    - Perbandingan dengan OOP di Python: tidak ada `class`, `self` menjadi `&self` atau `&mut self`, dan kontrak dibuat lewat trait.
    - _Langkah konkret_: ubah `Perpustakaan` agar menyimpan `Box<dyn Penyimpanan>`, lalu tukar implementasinya tanpa mengubah logika utama.

---

### B. Fungsional: Closure dan Iterator

> 💡 **Mengapa?** Rust punya iterator yang lazy dan zero-cost. Kode fungsional yang ringkas di Rust biasanya tidak lebih lambat dari loop manual, dan sering lebih mudah dibaca.

Benang Merah Bagian B: Trait (A) → closure menangkap lingkungan → iterator chain untuk memproses katalog.

30. [[30. Closure — Fn, FnMut, FnOnce, dan Capture]]
    - Closure `|x| x + 1` menangkap variabel dari lingkungan. Trait `Fn`, `FnMut`, dan `FnOnce` menentukan cara closure menangkap. `move` memindahkan kepemilikan ke closure.
    - _Langkah konkret_: buat closure untuk filter buku berdasarkan tahun dan kirim sebagai parameter ke fungsi.

31. [[31. Iterator & Functional Programming — map, filter, fold, dan collect]]
    - `iter()`, `iter_mut()`, `into_iter()`. Adaptor lazy: `map`, `filter`, `enumerate`, `zip`, `take`. Konsumen: `collect`, `fold`, `sum`, `any`, `all`. Fungsi sebagai argumen (higher-order function). Fungsi murni vs efek samping.
    - _Langkah konkret_: hitung rata-rata tahun terbit dengan `filter`, `map`, dan `sum`, lalu bandingkan dengan loop manual.

32. [[32. Recursion — Fungsi yang Memanggil Dirinya Sendiri]]
    - Base case, recursive case, dan batas stack. Rust tidak menjamin tail call optimization, sehingga rekursi dalam bisa menyebabkan stack overflow.
    - _Langkah konkret_: hitung total buku dalam struktur kategori bertingkat secara rekursif, lalu bandingkan dengan versi iteratif.

---

### C. Macro

> 💡 **Mengapa?** `println!`, `vec!`, dan `#[derive(Debug)]` adalah macro. Memahami macro membuat kamu tahu apa yang sebenarnya dilakukan kode di balik tanda seru atau atribut.

Benang Merah Bagian C: Iterator dan closure (B) → macro menghasilkan kode saat kompilasi → metaprogramming ringan.

33. [[33. Macro — macro_rules!, Pola Pengulangan, dan derive]]
    - `macro_rules!` dengan pola matching dan `$( ... ),*`. Macro bersifat hygienic. Perbedaan macro deklaratif dan procedural (`derive`).
    - Kapan memakai macro dan kapan cukup fungsi atau generics.
    - _Langkah konkret_: buat macro `buku!("Judul", 2020)` yang membuat struct `Buku` dengan nilai default.

---

### 🏁 Checkpoint Level 5

✅ Checklist sebelum lanjut ke Level 6:

PEMAHAMAN:
├── Bisa menjelaskan perbedaan static dispatch dan dynamic dispatch
├── Bisa menjelaskan mengapa Rust memakai komposisi dan bukan inheritance
├── Bisa menjelaskan perbedaan `Fn`, `FnMut`, dan `FnOnce`
└── Bisa menjelaskan bagaimana macro dikembangkan saat kompilasi

PROYEK:
├── Trait `Penyimpanan` dengan minimal dua implementasi
├── Pipeline pencarian memakai iterator chain
└── Satu macro sederhana berfungsi dan memiliki test

KEBIASAAN (HABIT):
├── Gunakan trait bound seminimal mungkin
└── Hindari `dyn` jika `impl Trait` atau generics sudah cukup

Commit: `feat: abstraksi penyimpanan dengan trait dan iterator`

---

## 🟠 LEVEL 6: KONKURENSI & ASYNC (Minggu 20-23)

> **Tema**: _Menjalankan pekerjaan secara paralel dan asinkron dengan aman, dengan jaminan dari sistem tipe Rust._
> **Benang Merah**: Level 5 (trait dan iterator) → Level 6 (thread, Send/Sync, async) → Level 7 (layanan web yang melayani banyak request)
> **Output**: Pencarian buku paralel dengan thread, pengecekan stok bersama dengan `Arc<Mutex<...>>`, dan pemanggilan API eksternal asinkron dengan tokio, lengkap dengan logging terstruktur.

---

### A. Konkurensi dengan Thread dan Channel

> 💡 **Mengapa?** Rust membuat data race menjadi error kompilasi. Sistem tipe dengan `Send` dan `Sync` memastikan data hanya dibagikan antar-thread dengan cara yang aman.

Benang Merah Bagian A: Closure dan `move` (L5) → thread → channel untuk mengirim pesan → berbagi state dengan `Arc` dan `Mutex`.

34. [[34. Thread & Message Passing — thread::spawn dan mpsc Channel]]
    - `std::thread::spawn` dengan closure `move`. `join()` untuk menunggu hasil. `mpsc::channel` untuk mengirim pesan antar-thread. Prinsip "berbagi memori dengan berkomunikasi".
    - _Langkah konkret_: jalankan pencarian pada tiga bagian katalog secara paralel, dan kumpulkan hasilnya lewat channel.

35. [[35. Shared State — Arc, Mutex, RwLock, dan Send & Sync]]
    - `Arc<T>` untuk kepemilikan bersama antar-thread. `Mutex<T>` untuk akses eksklusif. `RwLock<T>` untuk banyak pembaca. Trait `Send` (boleh dipindah ke thread lain) dan `Sync` (boleh dibagi referensinya).
    - _Langkah konkret_: buat counter peminjaman bersama dengan `Arc<Mutex<u32>>` dan tunjukkan kode yang ditolak jika `Rc` dipakai di thread.

---

### B. Asynchronous Programming

> 💡 **Mengapa?** Layanan web menunggu banyak operasi I/O, seperti database dan HTTP. Async memungkinkan satu thread melayani banyak tugas yang sedang menunggu, tanpa membuat satu thread per koneksi.

Benang Merah Bagian B: Konkurensi dasar (A) → `Future` dan `async/await` → runtime tokio untuk menjalankan task.

36. [[36. Asynchronous Programming — async, await, Future, dan tokio]]
    - `async fn` menghasilkan `Future`. `await` menunggu hasilnya. Rust tidak menyertakan runtime di standar library, sehingga butuh runtime seperti `tokio`. `tokio::join!` dan `tokio::spawn`.
    - Perbedaan dengan async di Python dan JavaScript: Rust tidak punya event loop bawaan dalam bahasa, dan `Future` bersifat lazy.
    - _Langkah konkret_: ambil data dari dua sumber secara paralel dengan `tokio::join!` dan bandingkan waktunya dengan pemanggilan berurutan.

---

### C. Debugging dan Observabilitas

> 💡 **Mengapa?** Bug konkurensi sulit direproduksi. Debugger dan logging terstruktur membantu melihat urutan kejadian dan keadaan data saat program berjalan.

Benang Merah Bagian C: Konkurensi dan async (A dan B) → debugger untuk menelusuri state → tracing untuk mencatat alur.

37. [[37. Debugging — dbg!, Debugger, dan RUST_BACKTRACE]]
    - `dbg!` untuk mencetak nilai beserta lokasinya. `RUST_BACKTRACE=1` untuk melihat jejak panic. Debugger dengan `rust-gdb` atau `rust-lldb`, atau extension CodeLLDB di VS Code.
    - _Langkah konkret_: pasang breakpoint di fungsi pencarian paralel, lalu telusuri nilai variabel saat thread berjalan.

38. [[38. Logging & Tracing — Log Terstruktur dengan tracing]]
    - Crate `tracing` dengan level `trace`, `debug`, `info`, `warn`, dan `error`. Span untuk mengelompokkan konteks. `tracing_subscriber` untuk menampilkan log.
    - _Langkah konkret_: tambahkan span pada setiap operasi peminjaman dan catat durasinya.

---

### 🏁 Checkpoint Level 6

✅ Checklist sebelum lanjut ke Level 7:

PEMAHAMAN:
├── Bisa menjelaskan arti trait `Send` dan `Sync`
├── Bisa memilih antara thread dan async untuk sebuah kasus
├── Bisa menjelaskan mengapa `Rc` tidak boleh dipakai lintas thread
└── Bisa menjelaskan mengapa Future bersifat lazy

PROYEK:
├── Pencarian paralel memakai thread dan channel
├── Counter atau state bersama memakai `Arc<Mutex<...>>`
├── Pemanggilan API eksternal memakai tokio
└── Log terstruktur tersedia untuk operasi utama

KEBIASAAN (HABIT):
├── Pegang `Mutex` selama waktu sesingkat mungkin
└── Jangan memanggil operasi blocking di dalam task async tanpa `spawn_blocking`

Commit: `feat: pencarian paralel dan async dengan tokio dan tracing`

---

## 🔴 LEVEL 7: LAYANAN & PRODUKSI (Minggu 24-28)

> **Tema**: _Mengubah prototipe menjadi layanan web yang diuji, didokumentasikan, dijalankan dalam container, dan dirilis otomatis._
> **Benang Merah**: Level 6 (async dan konkurensi) → Level 7 (API, database, testing, rilis) → Pustaka siap digunakan
> **Output**: API Pustaka dengan endpoint `GET /buku` dan `POST /pinjam`, data disimpan di SQLite lewat sqlx, lulus `cargo test`, `clippy`, dan CI, serta berjalan sebagai image Docker kecil.

---

### A. Testing dan Kualitas Kode

> 💡 **Mengapa dimulai di sini?** Sebelum layanan dirilis, kamu harus yakin setiap bagian bekerja. Rust punya test bawaan, doc test, dan linter yang kuat, sehingga kebiasaan ini mudah dibentuk.

Benang Merah Bagian A: Seluruh kode dari Level 1–6 → unit test dan integration test → alat kualitas (fmt, clippy, doc).

39. [[39. Testing — Unit Test, Integration Test, Doc Test, dan Mock dengan Trait]]
    - `#[test]`, `assert!`, `assert_eq!`, `#[should_panic]`, dan `Result` di test. Unit test di dalam modul, integration test di folder `tests/`. Doc test di komentar `///`.
    - Mock dengan membuat implementasi trait palsu, misalnya `PenyimpananMemori` untuk test tanpa file.
    - _Langkah konkret_: tulis minimal 10 test, termasuk integration test untuk alur pinjam buku.

40. [[40. Tooling — rustfmt, clippy, dan cargo doc]]
    - `cargo fmt` untuk format standar. `cargo clippy -- -D warnings` untuk lint yang dianggap error. `cargo doc --open` untuk dokumentasi dari komentar `///`.
    - _Langkah konkret_: jalankan clippy dengan `-D warnings` dan perbaiki seluruh peringatan.

---

### B. Web API, Database, dan Keamanan Memori

> 💡 **Mengapa?** Layanan nyata membutuhkan routing, validasi request, dan penyimpanan yang konsisten. Bagian ini juga menjelaskan batas `unsafe` agar kamu tahu kapan Rust memberi kebebasan lebih dan konsekuensinya.

Benang Merah Bagian B: Testing dan kualitas (A) → web API dengan axum → database dengan sqlx → `unsafe` sebagai batas akhir.

41. [[41. Web API dengan Axum — Router, Handler, Extractor, dan State]]
    - `Router`, `get` dan `post`, extractor `Json<T>`, `Path`, dan `Query`. Berbagi state dengan `State<Arc<...>>`. Error response dengan `IntoResponse`.
    - _Langkah konkret_: buat endpoint `GET /buku` dan `POST /pinjam` yang memakai trait `Penyimpanan` dari Level 5.

42. [[42. Database dengan sqlx — Query Terverifikasi dan Migrasi]]
    - `sqlx` dengan fitur SQLite, pool koneksi, query parameter, dan migrasi. Pemeriksaan query pada waktu compile dengan macro `query!`.
    - _Langkah konkret_: implementasikan `PenyimpananSqlite` untuk trait `Penyimpanan` dan jalankan migrasi tabel `buku`.

43. [[43. Unsafe & FFI Pengantar — Batas Keamanan Rust]]
    - Lima kemampuan `unsafe`: dereferensi raw pointer, memanggil fungsi unsafe, mengakses static mutable, implementasi trait unsafe, dan membaca union. `unsafe` tidak mematikan borrow checker. Tanggung jawab dipindahkan ke programmer.
    - FFI untuk memanggil library C dengan `extern "C"`.
    - _Langkah konkret_: tulis fungsi kecil dengan `unsafe` yang diberi komentar `// SAFETY:` dan jelaskan invariant yang dijaga.

---

### C. Rilis dan Otomatisasi

> 💡 **Mengapa?** Rust menghasilkan binary tunggal tanpa runtime terpisah, sehingga deployment sangat sederhana. Namun, setiap rilis tetap perlu dibangun dan diuji secara otomatis.

Benang Merah Bagian C: API dan database (B) → build release → container kecil → CI memastikan setiap commit aman.

44. [[44. Release & Docker — cargo build --release dan Image Multi-Stage]]
    - `cargo build --release`, profil release, dan binary tunggal. Dockerfile multi-stage: tahap build dengan image `rust`, tahap runtime dengan image kecil seperti `debian-slim` atau `distroless`.
    - _Langkah konkret_: bangun image Docker dan pastikan ukuran image jauh lebih kecil daripada image tahap build.

45. [[45. CI — GitHub Actions dengan fmt, clippy, dan test]]
    - Workflow yang menjalankan `cargo fmt --check`, `cargo clippy -- -D warnings`, dan `cargo test` setiap push. Cache `~/.cargo` untuk mempercepat build. Pinning versi toolchain.
    - _Langkah konkret_: buat workflow CI yang gagal jika ada satu pun langkah yang gagal.

---

### 🏁 Checkpoint Level 7

✅ Checklist sebelum menyelesaikan roadmap:

PEMAHAMAN:
├── Bisa menjelaskan perbedaan unit test dan integration test
├── Bisa menjelaskan kapan `unsafe` dibutuhkan dan apa tanggung jawabnya
├── Bisa menjelaskan manfaat multi-stage Dockerfile untuk binary Rust
└── Bisa menjelaskan fungsi setiap langkah dalam workflow CI

PROYEK:
├── API berjalan dan dapat diuji dengan curl atau HTTP client
├── Data tersimpan di SQLite lewat sqlx dan migrasi
├── Lulus `cargo test`, `cargo fmt --check`, dan `cargo clippy -- -D warnings`
└── Image Docker berjalan dan CI hijau

KEBIASAAN (HABIT):
├── Tulis doc comment untuk setiap fungsi publik
└── Perbarui README setiap kali cara menjalankan proyek berubah

Commit: `feat: api pustaka rust dengan sqlx, docker, dan ci`

---

## 🧭 Pemetaan 21 Materi Fundamental

| No | Materi | Sintaks Rust (kamus konsep → sintaks) | Level | Nomor di Roadmap |
|----|--------|---------------------------------------|-------|------------------|
| 1 | Variabel | `let`, `let mut`, `const` | 1 | 2 |
| 2 | Tipe Data | `i32`, `f64`, `bool`, `char`, `Option<T>` | 1, 2 | 3, 16 |
| 3 | Operator | `+ - * /`, `&& \|\| !`, `checked_add` | 1 | 4 |
| 4 | Condition | `if` sebagai ekspresi, `match`, `if let` | 1, 2 | 6, 15 |
| 5 | Looping | `loop`, `while`, `for x in 0..n` | 1 | 7 |
| 6 | Array | `[T; N]`, `Vec<T>`, `Vec<Vec<T>>` | 2 | 11 |
| 7 | Function | `fn nama(x: T) -> U` | 1 | 8 |
| 8 | OOP | `struct`, `impl`, `trait` (tanpa inheritance) | 5 | 29 |
| 9 | Input/Output | `println!`, `stdin().read_line` | 1 | 9 |
| 10 | String Manipulation | `String`, `&str`, `chars()`, `split_whitespace` | 2 | 13 |
| 11 | Type Casting | `as`, `From/Into`, `TryFrom` | 1 | 5 |
| 12 | Scope & Lifetime | scope, `'a`, lifetime elision | 3 | 19 |
| 13 | Error Handling | `Result`, `?`, `thiserror`, `anyhow` | 4 | 22, 23 |
| 14 | Data Structures | `HashMap`, `HashSet`, `BTreeMap`, `VecDeque` | 2 | 12 |
| 15 | Recursion | fungsi rekursif, `Box` untuk tipe rekursif | 5 | 20, 32 |
| 16 | Reference vs Value | move, `Copy`, `Clone`, `&T`, `&mut T` | 3 | 17, 18 |
| 17 | Modularitas | `mod`, `pub`, `use`, crate | 4 | 24, 25 |
| 18 | File Handling | `std::fs`, `BufReader`, serde JSON | 4 | 26 |
| 19 | Asynchronous Programming | `async`, `await`, `tokio`, `thread::spawn` | 6 | 34, 35, 36 |
| 20 | Functional Programming | closure, `map`, `filter`, `fold`, `collect` | 5 | 30, 31 |
| 21 | Debugging | `dbg!`, `RUST_BACKTRACE`, debugger, `tracing` | 1, 6 | 10, 37, 38 |

---

## 🧩 Fitur Khas Rust yang Tercakup

| Fitur | Nomor di Roadmap |
|-------|------------------|
| Ownership | 17, 21 |
| Borrowing dan borrow checker | 18 |
| Lifetime | 19 |
| Smart pointer (Box, Rc, RefCell, Arc) | 20, 35 |
| Trait sebagai pengganti inheritance | 28, 29 |
| Enum dan pattern matching yang exhaustive | 15 |
| `Result` dan `Option` (tanpa exception dan null) | 16, 22, 23 |
| Tanpa garbage collector (RAII dan Drop) | 21 |
| Cargo, crate, dan feature | 1, 25, 40 |
| Macro (`macro_rules!` dan derive) | 33 |
| Send dan Sync (keamanan konkurensi) | 35 |
| Iterator yang lazy dan zero-cost | 31 |
| Unsafe dan batas keamanan | 43 |
| Binary tunggal untuk deployment | 44 |

---

Beberapa catatan:

- **Lokasi file**: saya menempatkannya di `Roadmap/Backend/` agar sejajar dengan roadmap PHP dan Python. Jika kamu ingin kategori bahasa tersendiri, misalnya `Roadmap/Bahasa/`, cukup pindahkan file.
- **Status materi**: semua link `[[...]]` masih berstatus belum dibuat. Setiap materi perlu dibuat dengan **Format Penjelasan Materi.md**, mengikuti urutan nomor.
- **Jumlah materi**: ada 45 materi, di bawah jumlah roadmap Python. Materi seperti 43 (unsafe) bisa dipindah ke roadmap lanjutan jika terasa terlalu padat.
- **Konsistensi dengan Python**: nama project (Pustaka), pola level, dan istilah checkpoint dibuat sama, sehingga kamu bisa membandingkan dua bahasa dengan mudah.
