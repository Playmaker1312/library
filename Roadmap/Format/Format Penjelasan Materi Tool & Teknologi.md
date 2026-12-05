# Format Penjelasan Materi Tool & Teknologi — Ketentuan Penulisan Isi Materi Alat/Teknologi

> **Dokumen ini adalah KETENTUAN untuk AI.** Dipakai saat menulis **satu file materi** yang menjadi isi dari satu poin roadmap **Tool/Teknologi**.
> **Berlaku untuk:** alat/teknologi non-bahasa pemrograman dan non-framework. Contoh: Git, Docker, Terminal/Linux, SQL/MySQL/PostgreSQL, Regex, Postman, GitHub Actions, Nginx.
> **Pasangan:** cara menyusun roadmap-nya ada di `Format Roadmap Tool & Teknologi.md`.
> **Untuk materi pemrograman → `Format Penjelasan Materi.md`. Untuk materi framework → `Format Roadmap Framework.md`. Untuk materi non-pemrograman (Bahasa, Filsafat, dll) → `Format Penjelasan Materi Non-Programming.md`. Untuk materi project → `Format Penjelasan Materi Project.md`.**

---

## 0. Tujuan & Kapan Dipakai

Setiap poin di roadmap Tool & Teknologi (mis. `3. Konfigurasi Git — user.name & user.email`) wajib punya **satu file materi** yang menjelaskan cara **memakai alat** tersebut, bukan sekadar hafalan.

File materi ditulis ketika:

- AI diminta "buatkan materi nomor N dari roadmap <Tool>", atau
- Melengkapi poin roadmap yang belum punya file materi.

### Contoh Lokasi & Nama File

```text
Belajar/IT/Tool & Teknologi/Version Control/Git/
├── Level 1 - Fondasi & Setup/
│   └── A. Pengenalan VCS & Instalasi/
│       ├── 1. Apa itu Version Control System — Masalah yang Dipecahkan.md
│       ├── 2. Instalasi Git & Cek Versi.md
│       └── 3. Konfigurasi Awal Git — user.name & user.email.md
```

**Pola path:**

`Belajar/IT/Tool & Teknologi/<Kategori>/<Tool>/Level N - <Nama Level>/<Bagian>. <Nama Bagian>/<N. Judul — Subjudul>.md`

- **Nomor file** (`1.`, `2.`, ...) = nomor global yang sama persis dengan nomor di roadmap.
- **Judul file** = sama persis dengan judul poin di roadmap, dengan pemisah ` — ` (em dash).
- **Nomor tidak ditulis di dalam H1.** Hanya ada di nama file dan link roadmap.

---

## 1. Struktur Baku File Materi (Urutan Heading Wajib)

Ikuti urutan ini **persis**. Jangan diacak, jangan dihilangkan.

| Urutan | Heading | Isi Singkat |
| --- | --- | --- |
| 1 | `# <Judul Materi>` | Judul saja (tanpa nomor) |
| 2 | `## Tujuan Pembelajaran` | Apa yang bisa dilakukan setelah mempelajari materi ini |
| 3 | `## Penjelasan` | Apa itu, masalah yang dipecahkan, kapan dipakai, alternatifnya |
| 4 | `## Instalasi & Persiapan` | Langkah instalasi, pengecekan versi, persiapan file/folder yang dipakai |
| 5 | `## Konsep & Istilah Kunci` | Istilah penting + penjelasan singkat (bisa berbentuk tabel) |
| 6 | `## Perintah / Konfigurasi Inti` | **Cheatsheet** perintah, opsi penting, file konfigurasi (`.gitconfig`, `Dockerfile`, `docker-compose.yml`, dll) |
| 7 | `## Cara Penggunaan Langsung (Hands-On)` | Praktik langsung dari nol. Tunjukkan perintah, file yang dibuat/diubah, dan hasil yang diharapkan |
| 8 | `## Bedah Alur Kerja (Step-by-Step)` | Telusuri alur kerja perintah demi perintah (lihat Bagian 3). Fokus pada efek, bukan hanya sintaks |
| 9 | `## Analogi` | Satu analogi dunia nyata yang relevan dengan cara kerja alat ini |
| 10 | `## Kapan Dipakai` | Kapan harus pakai, kapan bisa dilewat, dan kapan lebih baik pakai cara lain |
| 11 | `## Integrasi ke Alur Kerja Developer` | Hubungkan ke skenario nyata (Git + GitHub, Docker + lokal dev, SQL ke aplikasi, dll) |
| 12 | `## Kesalahan Umum & Solusinya` | Minimal 3, disertai gejala, penyebab, cara perbaiki |
| 13 | `## Troubleshooting Cepat` | Kumpulan error umum + perintah/cek cepat untuk diagnosa |
| 14 | `## Hubungan dengan Materi Sebelumnya` | Benang merah dengan materi sebelum & sesudah |
| 15 | `## Latihan Mandiri` | Tugas tanpa solusi penuh (mendorong eksplorasi) |
| 16 | `## Soal Latihan & Jawaban` | `### Soal` + `### Jawaban` (solusi bisa dijalankan langsung) |
| 17 | `## Referensi` | Sumber resmi/relevan (dokumentasi resmi lebih diutamakan) |

---

## 2. Aturan Isi Tiap Bagian

### `## Tujuan Pembelajaran`
- Tulis 2–4 poin dengan awalan bisa/bisa melakukannya. Contoh: *"Setelah materi ini, kamu bisa membuat repository Git lokal dan melakukan commit pertama."*

### `## Penjelasan`
- Mulai dari **masalah** yang dipecahkan alat ini, bukan langsung fitur.
- Jelaskan **apa itu**, **cara kerjanya secara ringkas**, dan **kapan sebaiknya dipakai**.
- Bedakan dengan alternatif yang umum dipakai.
- Gunakan bahasa praktis, hindari definisi berputar-putar.

### `## Instalasi & Persiapan`
- Sesuai OS yang umum (Windows/Linux/macOS). Prioritaskan cara yang paling aman & gampang.
- Wajib ada cara **cek versi**: `git --version`, `docker --version`, `mysql --version`, dll.
- Jika butuh file/folder latihan, sebutkan struktur foldernya: `latihan-git/`, `belajar-docker/`, dsb.
- Jika pakai tools GUI, tetap ajak praktik via **terminal/CLI** terlebih dahulu.

### `## Konsep & Istilah Kunci`
Bentuk tabel biar ringkas:

| Istilah | Penjelasan |
| --- | --- |
| `Repository` | Tempat menyimpan seluruh riwayat perubahan proyek |
| `Image` | Template read-only untuk membuat container (khusus Docker) |
| `Table` | Struktur data berbentuk baris & kolom (khusus SQL) |

### `## Perintah / Konfigurasi Inti`
- Buat **cheatsheet** yang fokus ke perintah yang **benar-benar dipakai di level ini**.
- Untuk konfigurasi, tampilkan isi file utuh + penjelasan tiap baris penting.
- Tambahkan **keterangan singkat**: `git add .` → *Menambahkan seluruh perubahan ke staging area*.
- Jika ada flag penting, sebutkan (`-m`, `-p`, `--name-only`, dll) dengan penjelasan.

### `## Cara Penggunaan Langsung (Hands-On)`
- Buat skenario mini yang relevan dengan **skenario nyata** di roadmap.
- Tampilkan **urutan perintah** + **output yang diharapkan** (bisa cuplikan terminal).
- Tunjukkan **file yang berubah/bertambah** (`.git/`, `Dockerfile`, `schema.sql`, dll).
- Gunakan nama folder/file realistis, konsisten antar materi.
- Akhiri dengan **cek hasil**: "Lihat hasilnya dengan perintah `...`"

### `## Bedah Alur Kerja (Step-by-Step)`
Ini pengganti `Tracing Code`. Fokus pada **efek perintah terhadap sistem/alat**.

Aturannya:

1. **Berbasis perintah, bukan baris kode logika.** Telusuri apa yang terjadi saat `git commit`, `docker run`, `psql`, dll dijalankan.
2. **Tunjukkan sebab-akibat.** *"Perintah ini membuat objek baru di `.git/objects/`"* atau *"Container langsung berjalan di background"*.
3. **Sebut state sebelum & sesudah.** Mis. sebelum `git add` ada file untracked, setelahnya masuk staged.
4. **Pakai tabel bila ada proses berulang.** Cocok untuk alur remote (`fetch` → `merge`/`pull`) atau multi-container.
5. **Jangan pakai analogi di sini.** Analogi ada di bagiannya sendiri.
6. **Tutup dengan ringkasan alur.** Jelaskan benang merah dari seluruh langkah.

**Contoh pola:**

```markdown
## Bedah Alur Kerja (Step-by-Step)

Kita telusuri alur `git add` → `git commit` pada repo latihan.

**Langkah 1 — `git status` (cek kondisi awal)**
Sebelum aksi, Git mendeteksi file baru sebagai *untracked*. Artinya Git belum melacak perubahannya.

**Langkah 2 — `git add index.html`**
Git menyalin isi file ke *staging area*. File kini siap dicatat ke riwayat.

**Langkah 3 — `git commit -m "feat: tambah halaman utama"`
Git mengambil snapshot isi staging area, menambahkan metadata (author, waktu, hash), lalu menyimpannya ke objek commit di folder `.git/`.

**State akhir:** Riwayat repo bertambah 1 commit baru dan file sudah tercatat.
```

### `## Analogi`
- **Satu analogi saja** yang benar-benar menggambarkan cara kerja inti.
- Cocok untuk Tool & Teknologi: 
  - *Git* → "Album foto & snapshot" atau "Arsip revisi dokumen"
  - *Docker* → "Kontainer pengiriman barang" (standar, bisa dipindah kemana-mana)
  - *Terminal* → "Pintu langsung ke jantung sistem"
  - *SQL* → "Katalog perpustakaan dengan lemari berlabel"
- Hindari analogi yang terlalu jauh dari fungsi alat.

### `## Kapan Dipakai`
- Jelaskan **kapan ideal dipakai**, **kapan cukup cara manual/lainnya**, dan **potensi salah pemakaian**.
- Fokus ke konteks developer nyata, bukan "bisa dipakai untuk semua".

### `## Integrasi ke Alur Kerja Developer`
Wajib ada. Tunjukkan minimal **satu integrasi nyata**.

Contoh:

- **Git:** Integrasi dengan GitHub (remote, push, pull) biar bisa kolaborasi & backup
- **Docker:** Jalankan app + DB bareng pakai `docker compose up` tanpa install langsung di mesin
- **SQL:** Gunakan query buat kebutuhan API sederhana atau laporan
- **Terminal/Linux:** Otomasi hal kecil dengan perintah berantai & script sederhana
- **GitHub Actions:** Jalankan test otomatis tiap ada push ke branch `main`

### `## Kesalahan Umum & Solusinya`
Format ketat:

- **Nama Kesalahan** – *Gejala:* ... | *Penyebab:* ... | *Solusi:* ...
- Fokus ke kesalahan yang **benar-benar dialami pemula** saat praktik, bukan teori.
- Sertakan perintah perbaikan bila ada.

### `## Troubleshooting Cepat`
Buat tabel cek cepat:

| Gejala | Cek | Solusi |
| --- | --- | --- |
| `Permission denied (publickey)` (Git/SSH) | `ssh -T git@github.com` | Cek SSH key terdaftar di agent & GitHub |
| `port is already allocated` (Docker) | `netstat -ano \| findstr :8080` / `lsof -i :8080` | Hentikan proses atau ganti port |
| `Access denied for user` (MySQL) | Cek user/host/password | Perbaiki kredensial atau grant ulang |

### `## Hubungan dengan Materi Sebelumnya`
- Sebut **nomor & judul materi** yang berkaitan.
- Jelaskan **benang merah**: *"Materi ini melanjutkan konsep repo lokal (materi 2) ke tahap kolaborasi via remote (materi 4)."*
- Singkat tapi jelas.

### `## Latihan Mandiri`
Beri **1–2 tugas praktis** tanpa kode jawaban utuh.

Contoh:

- Buat repo baru, inisialisasi, buat `README.md`, commit dengan pesan yang deskriptif.
- Ubah konfigurasi agar `git log` lebih ringkas, lalu bandingkan hasilnya.
- Buat `Dockerfile` sendiri untuk file HTML statis dan jalankan via `docker run`.

### `## Soal Latihan & Jawaban`
- **`### Soal`**: Berbentuk skenario nyata. Bisa minta urutan perintah, perbaiki error, atau selesaikan alur kerja.
- **`### Jawaban`**: Berupa **urutan perintah lengkap**, file yang dibuat/diedit, penjelasan singkat kenapa urutannya begitu, dan cara verifikasinya.
- Jawaban harus **bisa langsung dicoba** di terminal tanpa asumsi berlebihan.

### `## Referensi`
Utamakan sumber resmi:

- [Git Documentation](https://git-scm.com/doc)
- [Docker Docs](https://docs.docker.com/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [MDN Web Docs](https://developer.mozilla.org/) (untuk konteks CLI/HTTP bila relevan)

Boleh tambahkan sumber belajar terpercaya lain, tapi **dokumentasi resmi wajib diprioritaskan**.

---

## 3. Aturan Khusus untuk Tool & Teknologi

| Aturan | Keterangan |
| --- | --- |
| **Fokus "Belajar Pakai"** | Lebih banyak praktik perintah & konfigurasi ketimbang sejarah panjang alat. Sejarah cukup 1–2 kalimat di `## Penjelasan`. |
| **Tampilkan Efek Nyata** | Selalu tunjukkan apa yang berubah: file baru, folder `.git/`, container aktif, tabel baru di DB, dll. |
| **Gunakan Terminal** | Ajak pakai CLI dulu. Jika ada GUI, sebutkan perbedaan & kapan lebih efisien pakai CLI. |
| **Cheatsheet Wajib** | Setiap materi yang ada perintah harus punya ringkasan perintah kunci di `## Perintah / Konfigurasi Inti`. |
| **Troubleshooting Wajib** | Minimal 2–3 error nyata + solusinya. Terutama yang sering bikin macet saat pertama kali praktik. |
| **Skenario Terkoneksi** | Usahakan latihan di materi ini mengarah ke **skenario utuh** yang disebut di roadmap (Repo + GitHub, App + Docker, dll). |
| **Versi Alat** | Sebutkan versi yang dipakai saat menulis (mis. *Git 2.47.x*, *Docker Engine 27.x*). Cukup di `## Instalasi & Persiapan`. |
| **Config vs Perintah** | Bedakan jelas: *perintah CLI* vs *file konfigurasi*. Jelaskan fungsi masing-masing. |
| **Aman & Praktis** | Hindari perintah berbahaya tanpa peringatan (`rm -rf /`, menghapus volume tanpa backup). Kalau terpaksa disebut, beri **peringatan tegas**. |

---

## 4. Template Lengkap (Copy-Paste)

```markdown
# <Judul Materi — Subjudul>

## Tujuan Pembelajaran

- Setelah mempelajari materi ini, kamu bisa ...
- Setelah mempelajari materi ini, kamu bisa ...
- Setelah mempelajari materi ini, kamu bisa ...

## Penjelasan

<Masalah yang dipecahkan + definisi + cara kerja ringkas + kapan dipakai>

## Instalasi & Persiapan

- **Alat yang dibutuhkan:** <nama alat + versi>
- **Instalasi:** <langkah singkat per OS>
- **Cek versi:** 
  ```bash
  <perintah cek versi>
  ```
- **Folder latihan:** Buat folder `latihan-<tool>/` untuk praktik

## Konsep & Istilah Kunci

| Istilah | Penjelasan |
| --- | --- |
| <istilah> | <penjelasan> |
| <istilah> | <penjelasan> |

## Perintah / Konfigurasi Inti

### Cheatsheet Perintah
| Perintah | Fungsi | Catatan |
| --- | --- | --- |
| `<cmd>` | <fungsi> | <opsi penting> |

### Konfigurasi (jika ada)
```<format>
<isi file config>
```
> Penjelasan: <baris penting dijelaskan>

## Cara Penggunaan Langsung (Hands-On)

**Skenario mini:** <deskripsi singkat>

1. <langkah 1>
   ```bash
   <perintah>
   ```
   *Hasil yang diharapkan:* <output/deskripsi>

2. <langkah 2>
   ...

**Cek hasil:**
```bash
<perintah verifikasi>
```

## Bedah Alur Kerja (Step-by-Step)

Kita telusuri alur kerja di atas untuk melihat efek tiap perintah.

**Langkah 1 — <nama perintah>**
<Sebelum → aksi → sesudah + efek>

**Langkah 2 — <nama perintah>**
<...>

**Ringkasan Alur:** <benang merah singkat>

## Analogi

Bayangkan <analogi nyata>. Sama seperti <penjelasan keterkaitan dengan alat ini>.

## Kapan Dipakai

- **Cocok dipakai:** <kasus>
- **Kurang cocok:** <kasus>
- **Alternatif:** <opsi lain>

## Integrasi ke Alur Kerja Developer

<Contoh integrasi nyata ke skenario yang dipakai sehari-hari>

## Kesalahan Umum & Solusinya

- **<Nama Kesalahan>** – *Gejala:* <...> | *Penyebab:* <...> | *Solusi:* <...>
- **<Nama Kesalahan>** – *Gejala:* <...> | *Penyebab:* <...> | *Solusi:* <...>
- **<Nama Kesalahan>** – *Gejala:* <...> | *Penyebab:* <...> | *Solusi:* <...>

## Troubleshooting Cepat

| Gejala | Cek | Solusi |
| --- | --- | --- |
| <gejala> | `<perintah cek>` | <solusi> |
| <gejala> | `<perintah cek>` | <solusi> |

## Hubungan dengan Materi Sebelumnya

Materi ini berkaitan dengan **[N. Judul Sebelumnya]** karena <penjelasan benang merah>. Nantinya akan berlanjut ke **[M. Judul Selanjutnya]** untuk <kaitan>.

## Latihan Mandiri

1. <tugas 1 tanpa solusi>
2. <tugas 2 tanpa solusi>

## Soal Latihan & Jawaban

### Soal

<Skenario kontekstual: minta selesaikan masalah pakai alat ini>

### Jawaban

**Urutan perintah:**
```bash
<perintah 1>
<perintah 2>
<perintah 3>
```

**Penjelasan:**
- <alasan urutan>
- <verifikasi hasil>

**Verifikasi:**
```bash
<perintah untuk membuktikan berhasil>
```

## Referensi

- [Nama Dokumentasi Resmi](<url>) — <keterangan singkat>
- [Sumber Pendukung Relevan](<url>) — <keterangan singkat>
```

---

## 5. Checklist Kualitas Materi Tool & Teknologi

- [ ] **Judul konsisten** – H1 sama dengan judul di roadmap, tanpa nomor
- [ ] **Tujuan pembelajaran jelas** – Bisa diukur (bisa melakukan apa)
- [ ] **Fokus pada praktik** – Ada `## Cara Penggunaan Langsung (Hands-On)`
- [ ] **Bedah alur kerja ada** – Pakai `## Bedah Alur Kerja (Step-by-Step)`, tunjukkan efek perintah
- [ ] **Cheatsheet lengkap** – Perintah kunci + penjelasan
- [ ] **Troubleshooting nyata** – Minimal 2–3 kasus + cara diagnosa
- [ ] **Integrasi nyata** – Terkait ke alur kerja developer
- [ ] **Kesalahan Umum & Solusinya** – Minimal 3
- [ ] **Latihan Mandiri** – Ada tanpa solusi penuh
- [ ] **Soal & Jawaban bisa dijalankan** – Langsung dicoba di terminal
- [ ] **Hubungan dengan materi lain** – Sebut nomor & judul
- [ ] **Versi alat disebut** – Di bagian instalasi/persiapan
- [ ] **Bedakan tool vs framework** – Sudah sesuai konteks roadmap tool
- [ ] **Aman** – Tidak ada perintah destruktif tanpa peringatan

---

**File terkait:**

- `Format Roadmap Tool & Teknologi.md` — Induk roadmap untuk tool/teknologi
- `Format Penjelasan Materi.md` — Untuk materi bahasa pemrograman
- `Format Penjelasan Materi Non-Programming.md` — Untuk bidang non-pemrograman
- `Format Penjelasan Materi Project.md` — Untuk materi berbasis project terapan
- `Format Pembuatan Project.md` — Panduan menyusun latihan project
