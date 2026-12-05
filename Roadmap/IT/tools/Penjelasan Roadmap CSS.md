# Penjelasan Roadmap CSS

> Companion dari `Roadmap CSS.md`. Dokumen ini menjelaskan **apa** roadmap itu,
> **kenapa** disusun seperti itu, dan **bagaimana** caraKerja mengikutinya.
> Semua 75 poin roadmap punya file materi pendamping di
> `Belajar/IT/Pemrograman/Website/Fundamental/CSS/`.

---

## 1. Ringkasan Singkat

Roadmap CSS ini **bukan** daftar lengkap property CSS. Yang ada di sini adalah
**urutan belajar yang masuk akal** — 75 titik, dibagi jadi 7 level, yang saling
sambung satu sama lain.

Bedanya dengan daftar properti:

| Daftar Properti (Wikipedia) | Roadmap Ini |
|---|---|
| Alfabetis: `align-content`, `animation`, `background`... | Alur belajar: warna → tipografi → box model → layout → responsif |
| Tidak ada urutan | Setiap level jadi fondasi level berikutnya |
| Contoh statis | Satu project nyata yang terus tumbuh |
| Berhenti di "sudah tahu" | Berhenti di "bisa dipakai untuk produksi" |

**Prinsip tunggal roadmap ini:** setiap properti yang kamu pakai harus punya
alasan. Tidak ada CSS yang ditulis karena "coba-coba dulu, nanti lihat sendiri".

---

## 2. Filosofi: Tiga Pilar Pemikiran

### Pilar 1 — CSS adalah bahasa, bukan kumpulan trik

CSS punya aturan main: cascading, specificity, inheritance, dan urutan cascade.
Begitu kamu paham empat hal itu, kamu bisa menebak 90% masalah
"kenapa CSS saya tidak jalan?" tanpa perlu hafalan.

Karena itu, **Level 3 (Cascade & Specificity)** posisinya sengaja lebih
awal daripada yang biasa diajarkan. Di banyak tutorial, cascade baru dibahas di
penghujung. Di sini baru di poin 26 — setelah kamu sudah pakai CSS cukup lama
sehingga sekarang kamu perlu tahu "kenapa ini tidak jalan?".

### Pilar 2 — Satu project, tumbuh bersama

Tidak ada 75 latihan terpisah yang berantakan. Ada **satu website katalog
perpustakaan** ("Pustaka Nusantara") yang dibangun dari nol:

```
Level 1  →  warna, font, selector        →  halaman berasa "bukan HTML polos"
Level 2  →  box model, spacing, background →  elemen punya ruang & kartu
Level 3  →  hover, form, pseudo-element   →  halaman terasa hidup
Level 4  →  flexbox, grid, positioning     →  layout sungguhan
Level 5  →  responsif, animasi, transform  →  jalan di HP dan terlihat polished
Level 6  →  design token, BEM, arsitektur  →  siap dirawat & ditulis tim
Level 7  →  SASS, Tailwind, audit, deploy  →  tayang di internet
```

Setiap level **enhance**, bukan replace. File `styles.css` yang kamu buat di
Level 1 masih hidup dan dipakai sampai Level 7.

### Pilar 3 — Visual progress + benang merah eksplisit

Dua hal yang membedakan roadmap ini dari materi lain:

- **Visual progress** — setiap poin menghasilkan perubahan yang bisa langsung
  dilihat di browser. Tidak ada poin yang abstract tanpa output.
- **Benang merah eksplisit** — tiap poin menyebut kokentryang terkait poin
  sebelumnya & sesudahnya. Contoh: Poin 54 (*transition*) adalah kelanjutan
  dari Poin 30 (*hover*), bukan materi terpisah yang random.

---

## 3. Gambaran Besar: Tujuh Level

```
Level 1  Fondasi — CSS pertama & tipografi          (Minggu 1-2)   Poin 1-15
   ↓
Level 2  Box Model & layout dasar                    (Minggu 2-4)   Poin 16-25
   ↓
Level 3  Cascade, pseudo-class & tipografi lanjutan  (Minggu 4-6)   Poin 26-35
   ↓
Level 4  Flexbox, CSS Grid & positioning             (Minggu 6-10)  Poin 36-49
   ↓
Level 5  Responsive design, animasi & transform      (Minggu 10-15) Poin 50-57
   ↓
Level 6  CSS lanjutan & arsitektur                    (Minggu 15-20) Poin 58-65
   ↓
Level 7  SASS, framework & publishing                 (Minggu 20+)   Poin 66-75
```

---

## 4. Penjelasan Per Level

### 🟢 Level 1 — Fondasi: CSS Pertama & Tipografi (Poin 1-15)

**Tema:** dari halaman HTML polos → halaman dengan warna, font, dan tampilan enak dibaca.

**Isi level ini:**

| Bagian | Poin | Isi |
|---|---|---|
| A. Cara CSS Bekerja & Setup | 1-4 | Cara browser memproses CSS, tiga cara menulis CSS, anatomi aturan, DevTools |
| B. Selector CSS | 5-8 | Type/universal, class & ID, selector relasional, grouping |
| C. Warna | 9-11 | Format hex/rgb/hsl, CSS Custom Properties, `color` & `background-color` |
| D. Tipografi | 12-15 | `font-family` + Google Fonts, skala `font-size`, `font-weight`, `line-height` |

**Benang merah:** HTML sudah ada → CSS menyambungkan → selector memilih →
warna & font → halaman mulai "terasa seperti desain".

**Output:** website dengan warna brand, font pilihan, dan tipografi yang nyaman dibaca.

**Checkpoint:** ada reset global, `:root` berisi token warna + font + skala teks,
semua class di HTML punya definisi CSS.

> **Kenapa reset CSS ditulis di awal?** Karena setiap browser punya default
> berbeda (margin body 8px di Chrome, 1em di Firefox). Tanpa reset, "seperti
> desain" jadi subjektif.

---

### 🔵 Level 2 — Box Model & Layout Dasar (Poin 16-25)

**Tema:** dari teks mengalir → elemen punya ruang, border, dan layout terkontrol.

**Isi level ini:**

| Bagian | Poin | Isi |
|---|---|---|
| E. Box Model | 16-20 | Empat lapis kotak, `box-sizing`, `padding`, `margin` + collapsing, container |
| F. Border & Background | 21-25 | `border`, `border-radius`, `outline` vs `border`, background + gradien, `display`, `visibility` vs `opacity` |

**Benang merah:** elemen punya teks tapi belum punya "ruang" → Box Model →
spacing system → background → card & tombol terdefinisi.

**Output:** website dengan spacing konsisten, card yang punya bentuk, hero dengan gradien.

**Checkpoint:** spacing scale (`--space-*`), radius scale, `.container` terpusat,
`:focus-visible` terlihat.

> **Kenapa Box Model di level ini?** Karena **semua** layout CSS bermula dari
> sini. Flexbox, Grid, positioning — semuanya bekerja di dalam kotak.

---

### 🟡 Level 3 — Cascade, Pseudo-Class & Tipografi Lanjutan (Poin 26-35)

**Tema:** memahami mengapa CSS bekerja seperti itu — dan memakainya untuk interaksi.

**Isi level ini:**

| Bagian | Poin | Isi |
|---|---|---|
| G. Cascade & Specificity | 26-29 | Urutan cascade, hitung specificity, `!important`, inheritance |
| H. Pseudo-Class | 30-33 | State interaksi, selector struktural, `:not()` & `:is()`, pseudo-class form |
| I. Pseudo-Element | 34-35 | `::before`/`::after`, `::placeholder`/`::selection`/`::first-letter` |

**Benang merah:** "CSS saya tidak mau jalan" → cascade & specificity → pseudo-class
untuk state → pseudo-element untuk konten virtual.

**Output:** hover effect, focus ring, form yang bert(validasi) dan Styled.

**Checkpoint:** semua elemen interaktif punya state (hover/active/focus-visible),
form punya feedback valid/invalid.

> **Kenapa pseudo-class disebut "interaksi tanpa JavaScript"?** Karena `:hover`,
> `:focus`, `:checked` adalah bahasa CSS untuk merespons kondisi elemen — browser yang
> menambah/melepas class state-nya, tanpa satu baris JS pun.

---

### 🟠 Level 4 — Flexbox, CSS Grid & Positioning (Poin 36-49)

**Tema:** dari elemen mengalir → layout dua dimensi yang sepenuhnya terkontrol.

**Isi level ini:**

| Bagian | Poin | Isi |
|---|---|---|
| J. Flexbox | 36-41 | Aktivasi, direction & wrap, `justify-content`, `align-items` & `gap`, `flex-*`, centering |
| K. CSS Grid | 42-46 | Definisi kolom, `minmax` & `auto-fill/auto-fit`, `grid-template-areas`, item placement, Flexbox vs Grid |
| L. Positioning | 47-49 | `relative` & `absolute`, `fixed` & `sticky`, `z-index` & stacking context |

**Benang merah:** navigasi masih seadanya → Flexbox untuk satu dimensi → Grid
untuk dua dimensi → positioning untuk yang keluar dari aliran.

**Output:** header proper, grid proyek rapi, footer terpusat, header sticky.

**Checkpoint:** Flexbox dipakai untuk nav & card, Grid dipakai untuk galeri &
layout halaman, positioning + z-index scale konsisten.

> **Aturan praktis Flexbox vs Grid:** *Grid untuk macro, Flexbox untuk micro.*
> Layout halaman → Grid. Komponen di dalamnya (tombol, baris nav) → Flexbox.

---

### 🔴 Level 5 — Responsive Design, Animasi & Transform (Poin 50-57)

**Tema:** website yang bekerja di semua ukuran layar, dengan gerakan yang smooth.

**Isi level ini:**

| Bagian | Poin | Isi |
|---|---|---|
| M. Responsive | 50-53 | Mobile-first & media query, navigasi hamburger, `clamp()`, `prefers-color-scheme` & `prefers-reduced-motion` |
| N. Transisi & Animasi | 54-55 | `transition`, `@keyframes` |
| O. Transform | 56-57 | `translate`/`scale`/`rotate`, `transform-origin` & efek 3D |

**Benang merah:** layout desktop sudah bagus → responsif → feedback animasi →
efek visual tanpa menggeser layout.

**Output:** website responsif 320px-1920px, dark mode otomatis, animasi halus.

**Checkpoint:** mobile-first, hamburger, fluid typography, dark mode,
`prefers-reduced-motion` dihormati, transform dipakai untuk hover effect.

> **Kenapa `transform` dan bukan `top`/`left` untuk animasi?**
> `transform` hanya mengubah tampilan — elemen tetap menempati space aslinya,
> jadi elemen lain tidak ikut bergeser. `top`/`left` justru mendorong layout
> dan bikin halaman "bergoyang".

---

### ⚫ Level 6 — CSS Lanjutan & Arsitektur (Poin 58-65)

**Tema:** CSS yang efisien, maintainable, dan memakai fitur modern.

**Isi level ini:**

| Bagian | Poin | Isi |
|---|---|---|
| P. Custom Properties Lanjutan | 58-62 | Design token system, dark mode dengan variables, `aspect-ratio`/`object-fit`/`scroll-behavior`, `filter` & `backdrop-filter`, `clip-path` & `mix-blend-mode` |
| Q. Arsitektur CSS | 63-65 | BEM, organisasi file, `@supports` |

**Benang merah:** CSS makin besar → mungkin berantakan → token system →
fitur modern → BEM → arsitektur yang skalabel.

**Output:** CSS terorganisasi, siap dirawat, siap ditulis bareng tim.

**Checkpoint:** design token berlapis (primitive → semantic → component), dark
mode toggle, BEM di semua komponen, file CSS terfolderisasi, tanpa
`!important` yang tidak perlu.

> **Kenapa BEM ada di sini, bukan di awal?** BEM paling masuk akal kalau kamu
> sudah punya komponen nyata. Di Level 6 kamu sudah punya 7 level komponen
> yang cukup banyak untuk butuh sistem penamaan.

---

### 🟣 Level 7 — SASS, Framework & Publishing (Poin 66-75)

**Tema:** dari CSS manual → workflow profesional → website yang tayang.

**Isi level ini:**

| Bagian | Poin | Isi |
|---|---|---|
| R. SASS/SCSS | 66-68 | Setup & nesting, variables/mixin/function, partials & `@use` |
| S. Tailwind CSS | 69-70 | Setup & filosofi utility-first, konfigurasi design system |
| T. Audit, Optimasi & Publishing | 71-75 | Audit aksesibilitas, performa & Coverage, Lighthouse, style guide, deploy |

**Benang merah:** CSS terorganisasi → SASS untuk preprocessing → Tailwind
sebagai perbandingan approach → audit → deploy.

**Output:** website katalog perpustakaan yang live, dengan CSS kualitas produksi.

**Checkpoint:** semua file terorganisasi, tanpa selectorunused, semua animasi
respek `prefers-reduced-motion`, Lighthouse minimal 90/95/90/95, style guide
dokumentasi.

> **Kenapa Tailwind masuk di level akhir, bukan sebagai pengganti?**
> Karena Tailwind cuma bisa dihargai kalau kamu paham CSS "klasik". Orang yang
> belum paham cascade & specificity akan tersesat di utility class.

---

## 5. Benang Merah Utama (Tabel Koneksi)

| Poin | Kunci | Terhubung ke |
|---|---|---|
| 2 | External stylesheet | Satu file CSS untuk semua halaman |
| 5 | Reset CSS | Fondasi layout yang konsisten |
| 10 | CSS Variables | Dipakai di semua poin berikutnya |
| 18 | Spacing system | `gap`, `padding`, `margin` via `var()` |
| 20 | Container | Semua section dibungkus `.container` |
| 26 | Cascade | Jawab "kenapa style tidak jalan?" |
| 30 | Hover + transition | Semua interaksi memakai ini |
| 36 | Flexbox | Navigasi & komponen satu baris |
| 42 | CSS Grid | Layout galeri & halaman |
| 50 | Mobile-first | Semua layout direvisi mobile-first |
| 54 | Transition | Melanjutkan hover dari Poin 30 |
| 58 | Design tokens | Evolusi dari CSS Variables (Poin 10) |
| 59 | Dark mode | Memakai design tokens (Poin 58) |
| 63 | BEM | Dipakai untuk nesting SASS (Poin 66) |

---

## 6. Aturan Emas (Tidak Boleh Dilanggar)

1. **Selalu buka DevTools.** Setiap CSS yang ditulis, verifikasi hasilnya di
   DevTools (Computed + Styles).CSS yang "kelihatan benar" belum tentu benar.
2. **Tidak ada hardcoded color atau spacing.** Pakai `var(--color-primary)`,
   `var(--space-4)`. Hardcoded = bom waktu.
3. **Mobile-first setelah Level 4.** Resize browser setelah tiap perubahan layout.
4. **Test dark mode setelah Level 5.** Aktifkan dark mode di OS, verifikasi.
5. **Commit setelah tiap checkpoint.** Git history = progress tracker.
6. **Jangan copy-paste tanpa paham.** Tulis ulang manual untuk membangun
   muscle memory.

---

## 7. Peta Lengkap 75 Materi

| # | Judul | Level | Output utama |
|---|---|---|---|
| 1 | Apa itu CSS & Cara Browser Memprosesnya | 1 | Paham DOM → CSSOM → render |
| 2 | Tiga Cara Menulis CSS | 1 | `styles.css` eksternal terhubung |
| 3 | Anatomi Aturan CSS | 1 | Selector/property/value dikuasai |
| 4 | Browser DevTools | 1 | Bisa debug CSS real-time |
| 5 | Type & Universal Selector | 1 | Reset global aktif |
| 6 | Class & ID Selector | 1 | Class untuk styling, ID untuk identitas |
| 7 | Selector Relasional | 1 | Descendant/child/sibling |
| 8 | Grouping Selector | 1 | Heading berbagi satu aturan |
| 9 | Format Warna CSS | 1 | Pahami hex/rgb/hsl |
| 10 | CSS Custom Properties | 1 | Sistem warna terpusat di `:root` |
| 11 | `color` & `background-color` | 1 | Warna diterapkan konsisten |
| 12 | `font-family` & Google Fonts | 1 | Inter terpasang di seluruh halaman |
| 13 | `font-size` | 1 | Skala tipografi harmonis |
| 14 | `font-weight`, `font-style`, `text-decoration` | 1 | Hierarki ketebalan teks |
| 15 | `line-height`, `text-align`, `text-transform` | 1 | Teks nyaman dibaca |
| 16 | Konsep Box Model | 2 | Paham 4 lapis kotak |
| 17 | `box-sizing: border-box` | 2 | Reset logis aktif |
| 18 | `padding` | 2 | Spacing scale (`--space-*`) |
| 19 | `margin` + Margin Collapsing | 2 | Jarak antar elemen benar |
| 20 | Container & Centering | 2 | `.container` terpusat |
| 21 | `border` & `border-radius` | 2 | Card & badge berbentuk |
| 22 | `outline` vs `border` | 2 | Fokus keyboard tetap terlihat |
| 23 | Background & Gradien | 2 | Hero bergradien |
| 24 | `display` | 2 | Block/inline/inline-block dikuasai |
| 25 | `visibility` & `opacity` | 2 | Perbedaan semantik keduanya |
| 26 | Cascade | 3 | Urutan Pemenang dipahami |
| 27 | Specificity | 3 | Hitung prioritas selector |
| 28 | `!important` | 3 | Strategi menghindarinya |
| 29 | Inheritance | 3 | `inherit`/`initial`/`unset` |
| 30 | Pseudo-class Interaksi | 3 | Hover/active/focus di semua elemen |
| 31 | Pseudo-class Structural | 3 | `nth-child`, `first-child`, `last-child` |
| 32 | `:not()` & `:is()` | 3 | Selector lebih cerdas |
| 33 | Pseudo-class Form | 3 | Validasi visual tanpa JS |
| 34 | `::before` & `::after` | 3 | Dekorasi konten virtual |
| 35 | `::placeholder`, `::selection`, `::first-letter` | 3 | Detail tipografi |
| 36 | Aktivasi Flexbox | 4 | Nav jadi flex container |
| 37 | `flex-direction` & `flex-wrap` | 4 | Arah & pembungkusan |
| 38 | `justify-content` | 4 | Distribusi sumbu utama |
| 39 | `align-items` & `gap` | 4 | Penyelarasan sumbu silang |
| 40 | `flex-grow`/`shrink`/`basis` | 4 | Sidebar fixed + konten fluid |
| 41 | Centering dengan Flexbox | 4 | Hero terpusat, footer card rata bawah |
| 42 | Aktivasi Grid | 4 | Grid 3 kolom |
| 43 | `minmax` & `auto-fill/auto-fit` | 4 | Grid responsif tanpa media query |
| 44 | `grid-template-areas` | 4 | Layout halaman visual |
| 45 | Grid Item Placement | 4 | Proyek unggulan `span 2` |
| 46 | Flexbox vs Grid | 4 | Aturan praktis |
| 47 | `relative` & `absolute` | 4 | Badge di sudut card |
| 48 | `fixed` & `sticky` | 4 | Header menempel saat scroll |
| 49 | `z-index` & Stacking Context | 4 | Skala z-index di `:root` |
| 50 | Mobile-First & Media Queries | 5 | Layout 1→2→3 kolom |
| 51 | Navigasi Hamburger | 5 | Menu mobile tanpa JS |
| 52 | Fluid Typography `clamp()` | 5 | Font ikut resize |
| 53 | `prefers-color-scheme` & `prefers-reduced-motion` | 5 | Dark mode + aksesibilitas gerak |
| 54 | `transition` | 5 | Semua interaksi halus |
| 55 | `@keyframes` | 5 | Spinner, fadeInUp, pulse |
| 56 | `translate`, `scale`, `rotate` | 5 | Hover lift effect |
| 57 | `transform-origin` & 3D | 5 | Flip card |
| 58 | Design Token System | 6 | Primitive → semantic → component |
| 59 | Dark Mode dengan Variables | 6 | Toggle + localStorage |
| 60 | `aspect-ratio`, `object-fit`, `scroll-behavior` | 6 | Gambar rapi |
| 61 | `filter` & `backdrop-filter` | 6 | Glass morphism header |
| 62 | `clip-path` & `mix-blend-mode` | 6 | Bentuk & pencampuran |
| 63 | BEM | 6 | Semua class konsisten |
| 64 | Organisasi File CSS | 6 | Folder base/components/layout/pages |
| 65 | `@supports` | 6 | Fallback untuk browser lama |
| 66 | Setup SASS & Nesting | 7 | SCSS dengan nesting BEM |
| 67 | SASS Variables, Mixin & Function | 7 | Mixin reusable |
| 68 | SASS Partials & `@use` | 7 | Modularisasi benar |
| 69 | Setup Tailwind | 7 | Paham pendekatan utility-first |
| 70 | Tailwind Configuration | 7 | Design system kustom |
| 71 | Audit Aksesibilitas | 7 | Kontras & fokus lolos WCAG AA |
| 72 | Performa CSS | 7 | Coverage + minification |
| 73 | Lighthouse | 7 | Skor 90/95/90/95 |
| 74 | Style Guide | 7 | `styleguide.html` |
| 75 | Deploy & Publikasi | 7 | Website live di internet |

---

## 8. Struktur File Materi di Vault

```
Belajar/IT/Pemrograman/Website/Fundamental/CSS/
├── Level 1 - Fondasi CSS dan Tipografi/
│   ├── A. Cara CSS Bekerja & Setup/
│   │   ├── 1. Apa itu CSS & Cara Browser Memprosesnya.md
│   │   ├── 2. Tiga Cara Menulis CSS — Mana yang Tepat & Kapan.md
│   │   └── ...
│   ├── B. Selector CSS/
│   ├── C. Warna/
│   └── D. Tipografi/
├── Level 2 - Box Model dan Layout Dasar/
├── Level 3 - Cascade, Pseudo-Class dan Tipografi Lanjutan/
├── Level 4 - Flexbox dan CSS Grid/
├── Level 5 - Responsive Design, Animasi dan Transform/
├── Level 6 - CSS Lanjutan dan Arsitektur/
└── Level 7 - SASS, Framework dan Publikasi/
```

Setiap file materi mengikuti `Roadmap/Format/Format Penjelasan Materi.md`:

```
# <Judul Materi>
## Penjelasan
## Fungsi
## Cara Pengimplementasian / Code
## Tracing Code (Step-by-Step)
## Analogi
## Dipakai untuk Apa
## Kesalahan Umum yang Sering Terjadi
## Hubungan dengan Materi Sebelumnya
## Soal Latihan & Jawaban
```

> **Catatan nama file.** Karakter yang dilarang Windows (`:` dan `/`) disanitasi
> di **nama file** saja (`: ` → ` - `, `/` → ` dan `). Isi **H1** di dalam file
> tetap memakai judul roadmap asli, jadi pembacaan tidak berubah.

**Konteks semua materi:** perpustakaan. Contoh kode memakai website katalog
perpustakaan "Pustaka Nusantara" — satu project yang sama dari poin 1 sampai 75.

---

## 9. Cara Mengikuti Roadmap Ini

1. **Siapkan project HTML** dari `Roadmap HTML.md` (atau buat ulang 3 halaman
   sederhana: beranda, katalog, peminjaman).
2. **Baca materi sesuai urutan.** Jangan lompat — benang merahnya berurutan.
3. **Kerjakan "Langkah konkret"** di tiap poin, lalu cek hasilnya di browser.
4. **Jalankan checkpoint** di akhir tiap level, commit dengan pesan yang
   disarankan.
5. Kalau mentok di satu poin, buka DevTools (materi 4) — hampir selalu penyebabnya
   cascade/specificity atau salah ketik nama class.

---

## 10. File Terkait

- `Roadmap/Web/Roadmap CSS.md` — roadmap induk (75 poin)
- `Roadmap/Format/Format Penjelasan Materi.md` — format isi file materi
- `Roadmap/Web/Roadmap HTML.md` — fondasi HTML untuk project ini
- `Belajar/IT/Pemrograman/Website/Fundamental/CSS/` — 75 file materi
