# 🗺️ Roadmap 3D Blender: Dari Kubus ke Karya 3D Utuh

## Filosofi Roadmap Ini

> **"Setiap master 3D artist pernah memulai dari sebuah kubus yang dipindah-pindah sampai bingung sendiri."** — Blender terlihat menakutkan karena tombolnya ratusan, tapi inti belajarnya cuma empat hal: **bentuk (modeling), permukaan (texturing), cahaya (lighting), dan gerak (animasi)**. Roadmap ini menata keempatnya secara bertahap, dari objek sederhana sampai scene 3D utuh yang bisa dipajang di portofolio.

### Prinsip Desain

- **Satu Artefak, Tumbuh Bersama**: membangun satu **Portofolio 3D Blender** — dari "meja mini" di Level 1, menjadi "scene lengkap dengan cahaya & render" di Level 7.
- **Aktif, Bukan Hafalan**: tiap level wajib **membuat objek nyata di Blender**, bukan sekadar menonton tutorial.
- **Benang Merah Eksplisit**: setiap level menyambung ke level sebelumnya — kamu tidak bisa texturing sebelum modeling, tidak bisa lighting sebelum ada objek.
- **Referensi di Atas Imajinasi**: setiap karya dimulai dari referensi gambar nyata, bukan dari ingatan — ini kebiasaan dasar semua 3D artist profesional.

### Prasyarat Sebelum Memulai

```
Sebelum roadmap ini, sebaiknya sudah:
├── Laptop/PC yang kuat untuk render (GPU dengan VRAM ≥ 4GB disarankan, minimal RAM 8GB)
├── Sudah install Blender versi terbaru (gratis, di blender.org)
├── Mouse dengan scroll wheel (wajib — sangat menyulitkan pakai trackpad)
└── Rasa sabar — kurva belajar Blender di awal cukup curam
```

### Spesifikasi Artefak

| Aspek | Keterangan |
|---|---|
| Nama Artefak | Portofolio 3D Blender |
| Bentuk | Kumpulan file `.blend` + render gambar (PNG/JPG) + animasi pendek (MP4) |
| Tujuan | Membuktikan kemampuan modeling → texturing → lighting → render → animasi secara bertahap |
| Yang Terkumpul | Objek hard surface, objek organic (sculpt), scene bertekstur, scene dengan cahaya, animasi sederhana, scene akhir utuh |
| Target Akhir | 1 scene 3D lengkap (minimal 3 objek, bertekstur, dengan cahaya & kamera) yang di-render jadi gambar final + animasi pendek + diunggah ke ArtStation/Sketchfab/Instagram |

---

## 📋 Gambaran Besar — Apa yang Akan Dibangun/Dikuasai

```
Level 1: Fondasi & Navigasi — "kenal medan perang" ———————————
  ↓ (bertambah: edit mesh & hard surface)
Level 2: Modeling Dasar (Hard Surface) — "bentuk pertama dari kubus"
  ↓ (bertambah: bentuk organik & sculpting)
Level 3: Modeling Lanjut & Sculpting — "bentuk bebas & manusiawi"
  ↓ (bertambah: permukaan & warna)
Level 4: UV & Texturing/Shading — "beri kulit pada bentuk"
  ↓ (bertambah: cahaya & kamera)
Level 5: Lighting & Rendering — "beri suasana & hasil akhir gambar"
  ↓ (bertambah: gerak)
Level 6: Animasi & Rigging Dasar — "beri kehidupan"
  ↓ (bertambah: menyatukan semua)
Level 7: Proyek Akhir — Scene Utuh & Portofolio
```

---

## 🟢 LEVEL 1: Fondasi & Navigasi Blender (Minggu 1-2)

> **Tema**: _Mengenal interface Blender dan bisa bergerak bebas di dunia 3D tanpa panik._  
> **Benang Merah**: (awal roadmap) → navigasi & objek dasar → modeling mesh (Level 2)  
> **Output**: Bisa membuat & menyusun objek primitif dasar jadi bentuk sederhana seperti meja mini.  
> **Praktik & Artefak**: Scene pertama berisi 3-5 objek primitif yang disusun jadi "meja + kursi sederhana".

---

### A. Mengenal Dunia 3D & Blender

> 💡 **Mengapa dimulai di sini?** Sebelum membuat apapun, kamu harus tahu "ruang" tempat kamu bekerja — sumbu X/Y/Z, viewport, dan bagaimana Blender berpikir dalam objek & mesh.

Benang Merah Bagian A:  
Konsep ruang 3D → interface Blender → siap bergerak di viewport

1. `[[1. Apa itu 3D dan Mengapa Blender — Dari Pixel ke Polygon]]`
    - Perbedaan 2D vs 3D, konsep ruang X/Y/Z, mesh, vertex, edge, face
    - **Istilah kunci**: mesh, vertex, edge, face, polygon, quad, viewport, Object Mode, Edit Mode
    - _Latihan/praktik_: buka Blender, identifikasi 5 bagian utama layar dan bongkar kubus default jadi vertex/edge/face
    - _Sumber_: Blender Official Documentation — "Introduction"; Blender Guru "Blender Beginner Tutorial"

2. `[[2. Interface Blender — Viewport, Outliner, Properties Panel]]`
    - Fungsi tiap panel, cara mengubah layout/workspace, hubungan seleksi
    - **Istilah kunci**: workspace, outliner, properties panel, N-panel, T-panel, header, scene
    - _Latihan/praktik_: pindah-pindah antar workspace bawaan (Layout, Modeling, Shading, Animation)
    - _Sumber_: Blender Manual — "Interface"

3. `[[3. Preferensi & Add-on Penting Pemula]]`
    - Setting dasar yang disarankan (unit, auto-save), add-on bawaan berguna
    - **Istilah kunci**: preferences, add-on, auto-save, unit system, Loop Tools, Node Wrangler
    - _Latihan/praktik_: aktifkan add-on "Loop Tools" dan "Node Wrangler", atur unit ke Metric
    - _Sumber_: Blender Guru "Blender Settings Every Beginner Should Know"

---

### B. Navigasi & Objek Dasar

> 💡 **Mengapa setelah interface?** Percuma paham panel kalau tidak bisa gerak di viewport — navigasi adalah "jalan kaki" sebelum "berlari" modeling.

Benang Merah Bagian B:  
Navigasi viewport → menambah objek primitif → transformasi objek → siap edit mesh (Level 2)

4. `[[4. Navigasi Viewport — Orbit, Pan, Zoom]]`
    - Menggunakan mouse & numpad untuk bergerak di ruang 3D
    - **Istilah kunci**: orbit, pan, zoom, numpad view, perspective vs orthographic, view to selected
    - _Latihan/praktik_: navigasi dari 6 sudut pandang berbeda (depan, atas, samping, kamera) tanpa melihat tutorial
    - _Sumber_: Blender Manual — "Navigating in the 3D Viewport"

5. `[[5. Objek Primitif & Transform Dasar — Grab, Rotate, Scale]]`
    - Menambah objek (mesh > cube/sphere/cylinder), shortcut G/R/S
    - **Istilah kunci**: primitive, transform, grab, rotate, scale, origin point, local vs global axis, axis constraint
    - _Latihan/praktik_: tambahkan 5 primitif berbeda, pindahkan & skalakan masing-masing dengan shortcut
    - _Sumber_: Blender Guru "Blender 2.9 Beginner Donut Tutorial" (bagian awal)

6. `[[6. Menyusun Objek — Parenting, Duplikasi, Snapping Dasar]]`
    - Menyusun banyak objek jadi satu komposisi
    - **Istilah kunci**: parenting, duplicate (Shift+D), snapping, snap element, child/parent
    - _Latihan/praktik_: susun kubus & silinder jadi bentuk "meja + 4 kaki kursi"
    - _Sumber_: Blender Manual — "Object Mode", "Parenting Objects", "Snapping"

---

### 🏗️ Artefak Level 1

```
ARTEFAK : "Scene Primitif Pertama"
────────────────────────────────────────
Komponen :
├── 1 meja sederhana dari kubus & silinder
└── 1-2 objek kursi dari primitif lain

Konsep yang dilatih :
Navigasi viewport, transform objek, komposisi dasar, duplikasi & parenting
```

---

### 🏗️ Checkpoint Level 1

```
✅ Checklist sebelum lanjut ke Level 2:

PEMAHAMAN:
├── Bisa jelaskan perbedaan Object Mode dan Edit Mode
├── Bisa jelaskan fungsi vertex, edge, face
└── Bisa jelaskan beda perspective dan orthographic view

PRAKTIK / ARTEFAK:
├── File .blend "Scene Primitif Pertama" tersimpan
└── Bisa navigasi viewport tanpa melihat panduan

REFLEKSI:
├── Tulis 1 paragraf: bagian interface Blender mana yang paling membingungkan & kenapa
└── Hubungkan: shortcut mana yang mulai terasa "otomatis" di tangan

SUMBER:
├── Catatan ringkasan shortcut dasar (G, R, S, Tab, Shift+D, numpad)
└── Daftar istilah: mesh, vertex, edge, face, origin, primitive
```

---

## 🟢 LEVEL 2: Modeling Dasar — Hard Surface (Minggu 3-5)

> **Tema**: _Mengubah objek primitif jadi bentuk baru lewat edit mesh dan modifier._  
> **Benang Merah**: navigasi & objek dasar (Level 1) → edit mesh & modifier → modeling organik (Level 3)  
> **Output**: Satu objek hard-surface utuh (mug/cangkir) dari referensi gambar.  
> **Praktik & Artefak**: Model "Mug/Cangkir" lengkap dengan rongga dalam & gagang.

---

### A. Mesh Editing Dasar

> 💡 **Mengapa dimulai di sini?** Objek primitif saja tidak cukup untuk membuat bentuk nyata — kamu perlu masuk ke Edit Mode dan memanipulasi vertex/edge/face satu per satu.

Benang Merah Bagian A:  
Masuk Edit Mode → seleksi & manipulasi mesh → extrude & inset untuk bentuk baru

7. `[[7. Edit Mode — Seleksi Vertex, Edge, Face]]`
    - Berpindah antar Object/Edit Mode, mode seleksi
    - **Istilah kunci**: Edit Mode, vertex select, edge select, face select, box select, circle select
    - _Latihan/praktik_: ubah sebuah kubus jadi bentuk L dengan hanya memindahkan vertex/face
    - _Sumber_: Blender Manual — "Mesh Selection"

8. `[[8. Extrude, Inset, dan Loop Cut]]`
    - Teknik dasar menambah geometri baru dari mesh yang ada
    - **Istilah kunci**: extrude (E), inset (I), loop cut (Ctrl+R), bevel (Ctrl+B), edge loop
    - _Latihan/praktik_: buat bentuk meja dengan 1 extrude untuk kaki, 1 loop cut untuk detail
    - _Sumber_: Blender Guru "Donut Tutorial" Part 1-2

9. `[[9. Modeling dari Referensi — Reference Image di Blender]]`
    - Memasukkan gambar referensi ke viewport sebagai panduan proporsi
    - **Istilah kunci**: reference image, empty image, silhouette, proportion, orthographic view
    - _Latihan/praktik_: masukkan foto mug nyata sebagai referensi, cocokkan siluet dengan cylinder
    - _Sumber_: Blender Manual — "Empty > Image"

---

### B. Modifier & Modeling Presisi

> 💡 **Mengapa setelah mesh editing manual?** Modifier membuat proses lebih cepat & rapi, tapi hanya berguna kalau kamu sudah paham dasar mesh-nya terlebih dulu.

Benang Merah Bagian B:  
Mesh editing manual → modifier untuk efisiensi → objek hard-surface selesai → modeling organik (Level 3)

10. `[[10. Modifier Dasar — Subdivision Surface & Mirror]]`
    - Membuat permukaan halus & simetris otomatis
    - **Istilah kunci**: modifier stack, Subdivision Surface, Mirror modifier, apply modifier, clipping, non-destructive
    - _Latihan/praktik_: gunakan Mirror modifier untuk membuat objek simetris, bandingkan dengan tanpa modifier
    - _Sumber_: Blender Manual — "Modifiers > Generate"

11. `[[11. Modeling Presisi — Snapping & Measurement]]`
    - Teknik membuat ukuran akurat sesuai referensi dunia nyata
    - **Istilah kunci**: snap to vertex, snap to increment, measure tool, dimensions, scale vs dimensions
    - _Latihan/praktik_: buat mug dengan diameter & tinggi sesuai ukuran mug asli (pakai cm)
    - _Sumber_: Blender Manual — "Snapping", "Measure Tool"

12. `[[12. Studi Kasus — Modeling Objek Hard Surface Lengkap]]`
    - Menggabungkan semua teknik jadi satu objek utuh dari nol sampai selesai
    - **Istilah kunci**: workflow modeling, non-destructive modeling, blokout, silhouette check
    - _Latihan/praktik_: selesaikan model "mug lengkap dengan gagang" dari referensi
    - _Sumber_: Blender Guru "Donut Tutorial" Part 2

---

### 🏗️ Artefak Level 2

```
ARTEFAK : "Objek Hard Surface Pertama (Mug/Kursi)"
─────────────────────────────────────────────────────
Komponen :
├── 1 model hard-surface lengkap dengan proporsi akurat
└── File referensi gambar yang dipakai

Konsep yang dilatih :
Edit mesh, extrude/inset/bevel/loop cut, modifier Mirror & Subdivision, modeling dari referensi
```

---

### 🏗️ Checkpoint Level 2

```
✅ Checklist sebelum lanjut ke Level 3:

PEMAHAMAN:
├── Bisa jelaskan beda Object Mode dan Edit Mode dalam konteks modifier
├── Bisa jelaskan kapan harus "Apply" modifier
└── Bisa jelaskan fungsi loop cut vs bevel

PRAKTIK / ARTEFAK:
├── File .blend "Mug Hard Surface" selesai & tersimpan
└── Objek disusun sesuai referensi gambar nyata

REFLEKSI:
├── Tulis 1 paragraf: teknik modeling mana yang paling sering salah dipakai & kenapa
└── Hubungkan: apakah workflow non-destructive (modifier) terasa lebih efisien dari edit manual

SUMBER:
├── Catatan shortcut modeling (E, I, Ctrl+R, Ctrl+B)
└── Ringkasan fungsi 2 modifier yang dipakai
```

---

## 🔵 LEVEL 3: Modeling Lanjut & Sculpting — Organic (Minggu 6-8)

> **Tema**: _Membuat bentuk bebas/organik yang tidak bisa dibuat dengan mesh editing kaku._  
> **Benang Merah**: modeling hard surface (Level 2) → sculpting organik → UV unwrap (Level 4)  
> **Output**: Satu objek organik hasil sculpting (batu/buah).  
> **Praktik & Artefak**: Model sculpt "buah/batu" lengkap dengan retopology dasar.

---

### A. Modeling Lanjut Hard Surface

> 💡 **Mengapa diulang sebelum sculpting?** Objek kompleks sering butuh gabungan hard-surface dan organic — perlu teknik lanjutan dulu.

Benang Merah Bagian A:  
Modeling dasar (Level 2) → teknik modeling lanjut → transisi ke sculpting

13. `[[13. Boolean Modifier — Menggabung & Memotong Objek]]`
    - Menggabungkan/memotong mesh dengan operasi boolean
    - **Istilah kunci**: Boolean modifier, union, difference, intersect, cutter object
    - _Latihan/praktik_: buat lubang pada objek menggunakan Boolean Difference
    - _Sumber_: Blender Manual — "Modifiers > Generate > Boolean"

14. `[[14. Edge Flow & Topology Dasar]]`
    - Pentingnya aliran edge yang rapi untuk deformasi/subdivision
    - **Istilah kunci**: topology, edge flow, n-gon, quad, triangle, pole
    - _Latihan/praktik_: perbaiki topology objek Level 2 agar lebih banyak quad
    - _Sumber_: Blender Guru "Topology for Beginners"

15. `[[15. Multi-object Editing & Join/Separate]]`
    - Mengelola banyak objek jadi satu kesatuan
    - **Istilah kunci**: join (Ctrl+J), separate (P), multi-object edit mode
    - _Latihan/praktik_: gabungkan beberapa part jadi satu mesh
    - _Sumber_: Blender Manual — "Mesh > Join/Separate"

---

### B. Sculpting Dasar (Organic)

> 💡 **Mengapa setelah hard surface?** Sculpting butuh "rasa" bentuk organik yang beda dari presisi hard-surface — lebih mirip memahat tanah liat digital.

Benang Merah Bagian B:  
Hard surface selesai → masuk mode sculpt → bentuk organik → siap di-UV unwrap (Level 4)

16. `[[16. Sculpt Mode — Brush Dasar (Draw, Clay, Smooth)]]`
    - Pengenalan Sculpt Mode & brush utama
    - **Istilah kunci**: Sculpt Mode, Draw brush, Clay Strips, Smooth brush, Dyntopo
    - _Latihan/praktik_: bentuk sebuah bola jadi batu dengan permukaan tidak rata
    - _Sumber_: Blender Guru "Sculpting for Beginners"

17. `[[17. Dynamic Topology & Multiresolution]]`
    - Teknik menambah detail resolusi saat sculpting
    - **Istilah kunci**: Dyntopo, Multiresolution modifier, subdivision level, remeshing
    - _Latihan/praktik_: tambahkan detail halus pada objek batu
    - _Sumber_: Blender Manual — "Sculpting"

18. `[[18. Retopology Dasar untuk Objek Sculpt]]`
    - Mengubah mesh sculpt (berat) jadi mesh ringan & rapi untuk texturing
    - **Istilah kunci**: retopology, low-poly, high-poly, baking
    - _Latihan/praktik_: buat versi retopology sederhana dari objek sculpt
    - _Sumber_: Blender Guru "Retopology Tutorial"

---

### 🏗️ Artefak Level 3

```
ARTEFAK : "Objek Organik Hasil Sculpt (Batu/Buah)"
───────────────────────────────────────────────────
Komponen :
├── 1 objek high-poly hasil sculpting
└── 1 versi low-poly hasil retopology dasar

Konsep yang dilatih :
Sculpt brush, dyntopo, topology, retopology dasar
```

---

### 🏗️ Checkpoint Level 3

```
✅ Checklist sebelum lanjut ke Level 4:

PEMAHAMAN:
├── Bisa jelaskan beda hard-surface modeling dan sculpting
├── Bisa jelaskan kenapa topology quad penting
└── Bisa jelaskan tujuan retopology

PRAKTIK / ARTEFAK:
├── File .blend "Objek Organik" selesai (high-poly & low-poly)
└── Minimal 3 brush sculpt berbeda sudah dicoba

REFLEKSI:
├── Tulis 1 paragraf: apa bedanya "rasa" modeling hard-surface vs sculpting
└── Hubungkan: bagian mana yang terasa lebih seperti "seni" dibanding "teknik"

SUMBER:
├── Catatan fungsi brush sculpt utama
└── Ringkasan proses retopology yang dilakukan
```

---

## 🔵 LEVEL 4: UV Unwrapping & Texturing/Shading (Minggu 9-11)

> **Tema**: _Memberi "kulit" — warna, material, dan tekstur — pada bentuk 3D yang sudah dibuat._  
> **Benang Merah**: modeling & sculpting (Level 2-3) → UV & material → lighting (Level 5)  
> **Output**: Objek dari Level 2 & 3 sudah bertekstur penuh (warna, roughness, bump).  
> **Praktik & Artefak**: Mug & objek organik yang sudah di-UV unwrap dan diberi material realistis.

---

### A. UV Unwrapping

> 💡 **Mengapa dimulai di sini?** Sebelum memberi tekstur gambar, mesh 3D harus "dibentangkan" jadi peta 2D.

Benang Merah Bagian A:  
Objek 3D selesai → UV unwrap → siap diberi tekstur gambar

19. `[[19. Konsep UV Map — Membentangkan Mesh 3D ke 2D]]`
    - Dasar pemikiran kenapa UV dibutuhkan
    - **Istilah kunci**: UV map, UV island, seam, unwrap, texel density
    - _Latihan/praktik_: tandai seam pada objek mug, lakukan unwrap pertama
    - _Sumber_: Blender Manual — "UV Editing"

20. `[[20. UV Editor & Mengatur Layout UV]]`
    - Mengecek dan merapikan hasil unwrap di UV Editor
    - **Istilah kunci**: UV Editor, UV layout, stretching, packing
    - _Latihan/praktik_: rapikan UV island agar tidak tumpang tindih & proporsional
    - _Sumber_: Blender Guru "UV Unwrapping Tutorial"

21. `[[21. Smart UV Project & Teknik Unwrap Cepat]]`
    - Metode unwrap otomatis untuk objek sederhana
    - **Istilah kunci**: Smart UV Project, Lightmap Pack, manual vs automatic
    - _Latihan/praktik_: bandingkan hasil manual unwrap vs Smart UV Project
    - _Sumber_: Blender Manual — "UV > Unwrapping"

---

### B. Texturing & Shading (Material Nodes)

> 💡 **Mengapa setelah UV?** Tekstur gambar hanya bisa "menempel" dengan benar kalau UV sudah rapi.

Benang Merah Bagian B:  
UV rapi → shading & material node → objek bertekstur realistis → siap diberi cahaya (Level 5)

22. `[[22. Shading Workspace & Material Dasar]]`
    - Pengenalan Shader Editor dan Principled BSDF
    - **Istilah kunci**: Shading workspace, Principled BSDF, base color, roughness, metallic, specular
    - _Latihan/praktik_: beri warna & roughness berbeda pada mug (keramik mengkilap)
    - _Sumber_: Blender Guru "Shading & Texturing"

23. `[[23. Texture Mapping — Image Texture & Node Dasar]]`
    - Menghubungkan gambar tekstur ke material lewat node
    - **Istilah kunci**: Image Texture node, UV node, normal map, bump map, Node Wrangler
    - _Latihan/praktik_: tempel tekstur permukaan batu pada objek sculpt
    - _Sumber_: Blender Manual — "Shader Nodes"

24. `[[24. Studi Kasus — Material Realistis (Kayu, Logam, Kain)]]`
    - Menggabungkan beberapa node untuk material kompleks
    - **Istilah kunci**: procedural texture, noise texture, mix shader, coordinate, mapping
    - _Latihan/praktik_: buat 1 material procedural untuk permukaan kayu
    - _Sumber_: Blender Guru "Procedural Texturing"

---

### 🏗️ Artefak Level 4

```
ARTEFAK : "Objek Bertekstur Penuh"
────────────────────────────────────
Komponen :
├── Mug dengan UV rapi + material keramik realistis
└── Objek organik dengan tekstur permukaan (batu/kulit buah)

Konsep yang dilatih :
UV unwrap, shader nodes, texture mapping, procedural texture
```

---

### 🏗️ Checkpoint Level 4

```
✅ Checklist sebelum lanjut ke Level 5:

PEMAHAMAN:
├── Bisa jelaskan kenapa UV unwrap dibutuhkan sebelum texturing
├── Bisa jelaskan fungsi Principled BSDF
└── Bisa jelaskan beda image texture dan procedural texture

PRAKTIK / ARTEFAK:
├── File .blend objek Level 2 & 3 sudah bertekstur penuh
└── Minimal 1 material procedural sudah dibuat sendiri

REFLEKSI:
├── Tulis 1 paragraf: kesalahan UV apa yang membuat tekstur terlihat rusak
└── Hubungkan: node shading mana yang paling sering dipakai ulang

SUMBER:
├── Catatan parameter Principled BSDF
└── Screenshot node setup material yang dibuat
```

---

## 🟠 LEVEL 5: Lighting & Rendering (Minggu 12-14)

> **Tema**: _Memberi suasana dan menghasilkan gambar akhir berkualitas lewat cahaya, kamera, dan render engine._  
> **Benang Merah**: objek bertekstur (Level 4) → lighting & kamera → render final → animasi (Level 6)  
> **Output**: Render gambar akhir berkualitas tinggi dari scene yang sudah dibangun.  
> **Praktik & Artefak**: Scene lengkap dengan lighting studio + 1 gambar render final.

---

### A. Lighting & Kamera

> 💡 **Mengapa dimulai di sini?** Objek dengan tekstur terbaik sekalipun akan terlihat datar tanpa cahaya yang tepat.

Benang Merah Bagian A:  
Objek bertekstur → penempatan cahaya → sudut kamera → siap di-render

25. `[[25. Jenis-jenis Lampu di Blender — Point, Sun, Area, Spot]]`
    - Karakteristik tiap jenis lampu dan kapan dipakai
    - **Istilah kunci**: Point light, Sun light, Area light, Spot light, light power, falloff
    - _Latihan/praktik_: coba 4 jenis lampu berbeda pada scene mug
    - _Sumber_: Blender Manual — "Lights"

26. `[[26. Three-Point Lighting — Teknik Studio Dasar]]`
    - Teknik pencahayaan standar fotografi yang dipakai di 3D
    - **Istilah kunci**: key light, fill light, rim light, catch light
    - _Latihan/praktik_: terapkan three-point lighting pada objek Level 4
    - _Sumber_: Blender Guru "Lighting Basics"

27. `[[27. Kamera & Komposisi — Rule of Thirds, Depth of Field]]`
    - Menyusun sudut pandang yang menarik secara visual
    - **Istilah kunci**: focal length, depth of field, rule of thirds, framing, composition
    - _Latihan/praktik_: atur 3 sudut kamera berbeda, pilih yang terbaik
    - _Sumber_: Blender Manual — "Cameras"

---

### B. Rendering & Komposisi

> 💡 **Mengapa setelah lighting?** Render engine menentukan bagaimana cahaya & material diterjemahkan jadi gambar pixel.

Benang Merah Bagian B:  
Lighting & kamera siap → pilih render engine → render final → siap diberi gerak (Level 6)

28. `[[28. Render Engine — Eevee vs Cycles]]`
    - Perbedaan render real-time (Eevee) dan path-tracing (Cycles)
    - **Istilah kunci**: Eevee, Cycles, samples, render time, noise, denoise
    - _Latihan/praktik_: render objek yang sama dengan kedua engine, bandingkan
    - _Sumber_: Blender Manual — "Render Engines"

29. `[[29. World & Environment Lighting — HDRI]]`
    - Menggunakan HDRI untuk pencahayaan latar yang realistis
    - **Istilah kunci**: HDRI, World shading, environment texture, exposure
    - _Latihan/praktik_: pasang HDRI gratis untuk latar belakang scene
    - _Sumber_: Blender Guru "HDRI Lighting Tutorial"

30. `[[30. Compositing Dasar — Color Grading di Blender]]`
    - Finishing gambar render lewat Compositor
    - **Istilah kunci**: Compositor, color grading, glare node, denoise, color balance
    - _Latihan/praktik_: tambahkan denoise & sedikit color grading pada render final
    - _Sumber_: Blender Manual — "Compositing"

---

### 🏗️ Artefak Level 5

```
ARTEFAK : "Render Final Studio"
────────────────────────────────
Komponen :
├── 1 scene dengan three-point lighting + HDRI
└── 1 gambar render final (PNG) sudah di-compositing

Konsep yang dilatih :
Lighting, kamera, render engine, compositing dasar
```

---

### 🏗️ Checkpoint Level 5

```
✅ Checklist sebelum lanjut ke Level 6:

PEMAHAMAN:
├── Bisa jelaskan kapan pakai Eevee vs Cycles
├── Bisa jelaskan konsep three-point lighting
└── Bisa jelaskan fungsi HDRI

PRAKTIK / ARTEFAK:
├── 1 gambar render final tersimpan (PNG, resolusi minimal 1920x1080)
└── Scene lighting sudah diuji dengan minimal 2 skema cahaya berbeda

REFLEKSI:
├── Tulis 1 paragraf: bagaimana lighting mengubah "mood" dari objek yang sama
└── Hubungkan: render engine mana yang lebih cocok untuk gaya kerjamu & kenapa

SUMBER:
├── Catatan setting render (samples, resolusi, engine)
└── Sumber HDRI yang dipakai
```

---

## 🟠 LEVEL 6: Animasi & Rigging Dasar (Minggu 15-17)

> **Tema**: _Memberi gerak sederhana pada objek — fondasi animasi 3D._  
> **Benang Merah**: render statis (Level 5) → animasi dasar & rigging → scene dinamis (Level 7)  
> **Output**: 1 animasi pendek (3-5 detik) dari objek yang sudah dibuat.  
> **Praktik & Artefak**: Animasi "objek berputar/bergerak" + rig sederhana pada objek organik.

---

### A. Dasar Animasi (Keyframe & Timeline)

> 💡 **Mengapa dimulai di sini?** Animasi paling dasar tidak butuh rigging rumit — cukup keyframe pada posisi/rotasi/skala objek.

Benang Merah Bagian A:  
Objek statis → keyframe dasar → gerak sederhana → siap untuk rigging

31. `[[31. Keyframe Dasar — Insert Keyframe pada Location/Rotation/Scale]]`
    - Konsep dasar animasi: posisi berbeda di waktu berbeda
    - **Istilah kunci**: keyframe, timeline, frame rate, interpolation, playhead
    - _Latihan/praktik_: animasikan objek mug berputar 360° dalam 2 detik
    - _Sumber_: Blender Manual — "Animation & Rigging > Keyframes"

32. `[[32. Graph Editor & Easing — Membuat Gerakan Natural]]`
    - Mengatur kurva animasi agar tidak terasa kaku/robotic
    - **Istilah kunci**: Graph Editor, ease in/out, bezier curve, linear interpolation
    - _Latihan/praktik_: perhalus animasi putaran objek dengan ease in-out
    - _Sumber_: Blender Guru "Animation Basics"

33. `[[33. Timeline & Playback — Menyusun Durasi Animasi]]`
    - Mengatur panjang animasi dan preview playback
    - **Istilah kunci**: frame range, playback, onion skinning, FPS
    - _Latihan/praktik_: atur animasi jadi loop sempurna (frame akhir = frame awal)
    - _Sumber_: Blender Manual — "Timeline"

---

### B. Rigging Sederhana

> 💡 **Mengapa setelah keyframe dasar?** Rigging dibutuhkan saat objek punya bagian yang harus bergerak independen.

Benang Merah Bagian B:  
Animasi objek tunggal → rigging sederhana → objek dengan bagian bergerak → siap jadi scene utuh (Level 7)

34. `[[34. Pengenalan Armature (Tulang Digital)]]`
    - Konsep dasar rig/tulang untuk menggerakkan mesh
    - **Istilah kunci**: armature, bone, parent bone, edit pose/object mode
    - _Latihan/praktik_: buat armature sederhana (1-2 tulang) pada objek organik
    - _Sumber_: Blender Manual — "Armatures"

35. `[[35. Weight Painting Dasar]]`
    - Mengatur seberapa besar pengaruh tulang terhadap mesh
    - **Istilah kunci**: weight paint, vertex group, skinning, automatic weights
    - _Latihan/praktik_: weight paint sederhana agar mesh mengikuti gerakan tulang
    - _Sumber_: Blender Guru "Rigging for Beginners"

36. `[[36. Studi Kasus — Animasi Objek Berarmature Sederhana]]`
    - Menggabungkan armature + keyframe untuk gerakan sederhana
    - **Istilah kunci**: pose mode, rig animation, keying set
    - _Latihan/praktik_: animasikan objek organik "melambai" sederhana
    - _Sumber_: Blender Guru "Simple Rig Animation Tutorial"

---

### 🏗️ Artefak Level 6

```
ARTEFAK : "Animasi Pendek Pertama"
────────────────────────────────────
Komponen :
├── 1 animasi objek tunggal (rotasi/translasi) 3-5 detik
└── 1 animasi objek berarmature sederhana

Konsep yang dilatih :
Keyframe, graph editor, armature, weight painting
```

---

### 🏗️ Checkpoint Level 6

```
✅ Checklist sebelum lanjut ke Level 7:

PEMAHAMAN:
├── Bisa jelaskan fungsi keyframe & interpolation
├── Bisa jelaskan kapan rigging dibutuhkan vs animasi objek biasa
└── Bisa jelaskan konsep weight painting secara sederhana

PRAKTIK / ARTEFAK:
├── 2 file animasi (objek tunggal & berarmature) tersimpan
└── Minimal 1 animasi sudah di-export jadi video (MP4)

REFLEKSI:
├── Tulis 1 paragraf: bagian animasi mana yang paling sulit dirasakan "natural"
└── Hubungkan: apakah kamu lebih tertarik ke modeling/texturing/lighting atau animasi

SUMBER:
├── Catatan shortcut animasi (I untuk insert keyframe)
└── Ringkasan proses rigging yang dilakukan
```

---

## 🔴 LEVEL 7: Proyek Akhir — Scene Utuh & Portofolio (Minggu 18-20)

> **Tema**: _Menggabungkan semua keterampilan jadi satu karya utuh yang siap dipamerkan._  
> **Benang Merah**: seluruh skill Level 1-6 → scene lengkap → portofolio publik  
> **Output**: Satu scene 3D lengkap (render + animasi pendek) yang diunggah ke platform publik.  
> **Praktik & Artefak**: Finalisasi Portofolio 3D Blender lengkap dengan deskripsi proses.

---

### A. Menyusun Scene Utuh

> 💡 **Mengapa dimulai di sini?** Saatnya seluruh potongan keterampilan disatukan jadi satu karya yang koheren.

Benang Merah Bagian A:  
Semua skill individual (Level 1-6) → direncanakan jadi satu scene → eksekusi scene utuh

37. `[[37. Perencanaan Scene — Moodboard & Referensi]]`
    - Menyusun konsep sebelum eksekusi: tema, referensi visual, mood
    - **Istilah kunci**: moodboard, concept art reference, scene planning, composition
    - _Latihan/praktik_: buat 1 moodboard untuk scene akhir
    - _Sumber_: ArtStation (contoh moodboard), Blender Guru "Planning a Scene"

38. `[[38. Eksekusi Scene — Menggabungkan Minimal 3 Objek]]`
    - Menggabungkan objek hard-surface, organik, dan tekstur jadi satu komposisi
    - **Istilah kunci**: scene composition, asset placement, blokout, set dressing
    - _Latihan/praktik_: susun scene dengan minimal 3 objek berbeda gaya
    - _Sumber_: catatan pribadi dari Level 1-5

39. `[[39. Lighting & Render Final Scene]]`
    - Menerapkan teknik lighting & render terbaik pada scene lengkap
    - **Istilah kunci**: final render, render settings, compositing, color grading
    - _Latihan/praktik_: render scene akhir dalam resolusi tinggi (minimal 1920x1080, Cycles)
    - _Sumber_: catatan pribadi dari Level 5

---

### B. Finishing Portofolio & Publikasi

> 💡 **Mengapa di akhir?** Karya terbaik tidak ada artinya kalau tidak pernah dilihat orang lain.

Benang Merah Bagian B:  
Scene final selesai → kumpulkan jadi portofolio → publikasikan & dapat umpan balik → spesialisasi lanjutan

40. `[[40. Menyusun Portofolio — Apa yang Dicari Orang]]`
    - Prinsip dasar menyusun portofolio 3D yang menarik
    - **Istilah kunci**: portfolio piece, breakdown shot, wireframe shot, hero render
    - _Latihan/praktik_: siapkan breakdown (tampilan wireframe + tekstur + render final)
    - _Sumber_: ArtStation Blog — "How to Build a 3D Portfolio"

41. `[[41. Publikasi Karya — ArtStation, Sketchfab, Instagram]]`
    - Cara mengunggah dan mempresentasikan karya ke komunitas
    - **Istilah kunci**: ArtStation, Sketchfab, portfolio platform, presentation
    - _Latihan/praktik_: unggah scene final ke minimal 1 platform publik
    - _Sumber_: dokumentasi resmi ArtStation/Sketchfab

42. `[[42. Menerima Kritik & Rencana Belajar Lanjutan]]`
    - Cara menerima feedback komunitas secara konstruktif
    - **Istilah kunci**: constructive feedback, specialization path, growth mindset
    - _Latihan/praktik_: minta feedback dari komunitas, catat masukannya
    - _Sumber_: komunitas Blender Indonesia / r/blender

---

### 🏗️ Artefak Level 7 (Artefak Final)

```
ARTEFAK : "Portofolio 3D Blender — Karya Akhir"
──────────────────────────────────────────────────
Komponen :
├── 1 scene 3D lengkap (≥3 objek, bertekstur, dengan lighting)
├── 1 render final resolusi tinggi (1920x1080)
├── 1 animasi pendek (3-5 detik) dari scene/objek terkait
├── 1 breakdown (wireframe + tekstur + final) untuk presentasi
└── Link publikasi di ArtStation/Sketchfab/Instagram

Konsep yang dilatih :
Integrasi seluruh skill, presentasi karya, menerima feedback
```

---

### 🏗️ Checkpoint Level 7 (Akhir Roadmap)

```
✅ Checklist penyelesaian roadmap:

PEMAHAMAN:
├── Bisa jelaskan keseluruhan workflow 3D dari modeling sampai render
├── Bisa jelaskan kapan pakai hard-surface vs sculpting
└── Bisa jelaskan pentingnya referensi & moodboard

PRAKTIK / ARTEFAK:
├── Scene final selesai & sudah di-render
├── Animasi pendek selesai & di-export
└── Karya sudah diunggah ke minimal 1 platform publik

REFLEKSI:
├── Tulis 1 paragraf: dari semua level, bagian mana yang paling ingin didalami
└── Hubungkan: bagaimana cara belajarmu berubah dari Level 1 sampai Level 7

SUMBER:
├── Daftar lengkap tutorial/sumber yang dipakai sepanjang roadmap
└── Catatan feedback dari komunitas terkait karya akhir
```

---

## 🧭 Setelah Roadmap Ini — Jalur Spesialisasi

Setelah selesai, pilih salah satu jalur pendalaman sesuai minat:

```
├── Character Art — anatomi, sculpting wajah/tubuh, rigging karakter kompleks
├── Environment/Hard Surface Art — modeling arsitektur, props game, texturing PBR lanjutan
├── Motion Graphics/Animasi — animasi karakter, principle of animation, rendering sinematik
└── Game Asset Pipeline — low-poly modeling, baking normal map, optimasi untuk game engine
```

**File terkait:**
- `Format Roadmap Non-Programming.md` — format roadmap bidang non-pemrograman
- `Format Penjelasan Materi Non-Programming.md` — format penulisan materi
- `Belajar/Desain/3D Blender/` — folder untuk file materi
