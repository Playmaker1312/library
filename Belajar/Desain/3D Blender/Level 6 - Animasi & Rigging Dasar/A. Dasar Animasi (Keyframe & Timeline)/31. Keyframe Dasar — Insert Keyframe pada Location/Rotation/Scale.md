# Keyframe Dasar — Insert Keyframe pada Location/Rotation/Scale

## Penjelasan
**Keyframe** = "foto" posisi/rotasi/skala di frame tertentu. Blender bakal interpolate di antaranya jadi animasi.

- **Timeline** — garis waktu
- **Dope Sheet/Timeline** — ngatur keyframe
- **I Key** — insert keyframe (Location/Rotation/Scale/All)
- **Frame** — satuan waktu
- **FPS** — frame per second

Cara kerja: atur objek di frame 1, insert keyframe. Pindah ke frame 30, ubah posisi, insert keyframe lagi. Otomatis ada gerakan.

## Latar & Konteks
Animasi 3D dasar = keyframing. Mirip animasi tradisional (pose kunci).

## Istilah Kunci
- **Keyframe** — pose kunci
- **Interpolation** — transisi antar keyframe
- **Timeline** — editor waktu
- **Playhead** — posisi frame saat ini
- **Frame Range** — durasi animasi

## Penerapan / Contoh
Animasi mug berputar 360° dalam 60 frame (2 detik @30fps).

## Bedah Contoh (Step-by-Step)
**Langkah 1** — Pilih objek, frame 1  
**Langkah 2** — Tekan `I` > Location/Rotation/Scale  
**Langkah 3** — Pindah ke frame 60  
**Langkah 4** — Putar objek 360° (`R Z 360`)  
**Langkah 5** — Tekan `I` lagi, play animasi

## Analogi
Kayak flipbook — kamu gambar bingkai kunci, sisanya diisi transisi.

## Dipakai untuk Apa
- Rotasi produk
- Gerakan simpel
- Animasi logo
- Pondasi rigging

## Kesalahpahaman Umum
- Keyframe semua properti biar aman
- Interpolation default bisa kaku
- FPS konsisten

## Hubungan dengan Materi Sebelumnya
Setelah render statis, transisi ke animasi

## Sumber & Rujukan
- Blender Manual: Animation (2024)
- Blender Guru: Animation Basics (2020-2023)

## Soal Latihan & Jawaban
### Soal
Bikin animasi kubus pindah dari kiri ke kanan dalam 30 frame. Langkah?
### Jawaban
Frame 1: posisi awal, `I > Location`. Frame 30: geser ke kanan (`G X`), `I > Location`. Tekan Space/Play buat liat.
