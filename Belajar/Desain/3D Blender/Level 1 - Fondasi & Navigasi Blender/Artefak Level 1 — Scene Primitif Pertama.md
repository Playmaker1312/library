# Artefak Level 1 — Scene Primitif Pertama

## Tujuan
Menyatukan semua yang dipelajari di Level 1 jadi satu scene kecil: "meja + kursi sederhana" yang disusun dari objek primitif, bisa dinavigasi, dan bisa dimanipulasi dengan nyaman.

## Konsep yang Dilatih
- **Navigasi**: Orbit, Pan, Zoom, View aksial, Perspective/Orthographic
- **Interface**: Viewport, Outliner, Properties Panel, Workspace
- **Transform**: Grab (G), Rotate (R), Scale (S) + batasan sumbu
- **Menyusun**: Duplicate (Shift+D), Snapping, Parenting
- **Fundamental 3D**: Vertex/Edge/Face, Object Mode

## Langkah Pengerjaan
1. **Buka Layout workspace** — mulai dari default, rapikan dulu kalau perlu.
2. **Buat meja** — Cube untuk permukaan atas (skala tipis & lebar), Cylinder/Cube untuk kaki. Susun dengan `G` dan cek dari berbagai sudut.
3. **Duplikasi kaki** — pakai `Shift+D` + snapping ke vertex sudut biar presisi.
4. **Buat kursi sederhana** — dudukan + sandaran + 4 kaki dari primitif. Bisa disederhanakan jadi kubus doang.
5. **Susun komposisi** — letakkan kursi di sekitar meja biar ada hubungan ruang.
6. **Bersihin organisasi** — beri nama objek di Outliner (klik dua kali nama) biar mudah dikenali (Tabletop, Leg_01, dst.).
7. **Cek dari 3-4 sudut** — putar viewport, pastiin nggak ada kaki mengambang atau proporsi aneh.
8. **Simpan file** — simpan sebagai `Scene Primitif Pertama.blend` di folder latihan kamu.

## Checklist Penyelesaian
### Pemahaman
- [ ] Bisa jelasin perbedaan Object Mode dan Edit Mode
- [ ] Bisa jelasin fungsi vertex, edge, face
- [ ] Bisa jelasin beda perspective dan orthographic view

### Praktik / Artefak
- [ ] File `.blend` "Scene Primitif Pertama" tersimpan
- [ ] Berisi minimal meja + 1 kursi dari primitif
- [ ] Bisa navigasi viewport tanpa melihat panduan
- [ ] Bisa pakai G/R/S dan duplikasi dengan nyaman

### Refleksi
- [ ] Tulis 1 paragraf: bagian interface Blender mana yang paling membingungkan & kenapa
- [ ] Hubungkan: shortcut mana yang mulai terasa "otomatis" di tangan

### Sumber
- [ ] Catatan ringkasan shortcut dasar (G, R, S, Tab, Shift+D, Numpad 1/3/7/0/.)
- [ ] Daftar istilah: mesh, vertex, edge, face, origin, primitive

## Catatan Belajar
Fokus ke **kontrol**, bukan ke keindahan. Kalau meja kamu masih kotak-kotak, itu justru tanda kamu udah belajar fondasi dengan benar. Yang penting: kamu bisa bikin, pindahin, susun, dan cek dari berbagai sudut tanpa panik. Pondasi ini yang bakal dipakai terus di Level 2 saat mulai "mengukir" dari primitif jadi bentuk nyata.
