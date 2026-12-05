# Multi-object Editing & Join/Separate

## Penjelasan

Saat membangun scene atau objek yang terdiri dari banyak bagian, kita nggak harus selalu bikin semuanya jadi satu mesh dari awal. Kita bisa mengelola beberapa objek terpisah, lalu menggabungkannya atau memisahkannya sesuai kebutuhan.

Ada dua perintah utama yang wajib dikuasai:

- **Join (`Ctrl+J`)** — Menggabungkan beberapa objek terpisah jadi **satu objek**. Setelah digabung, semua bagian jadi satu mesh dan bisa diedit barengan di Edit Mode.
- **Separate (`P`)** — Memisahkan bagian terpilih di Edit Mode jadi objek baru. Berguna buat memisahkan komponen yang tadinya satu, atau mengatur ulang bagian tertentu.
- **Multi-object Edit Mode** — Memungkinkan kita mengedit beberapa objek bersamaan di Edit Mode tanpa harus meng-join-nya dulu. Sangat praktis buat merapikan atau menghubungkan bagian-bagian dengan cepat.

Aturannya simpel: **Pisah buat mengelola, gabung (Join) cuma kalau emang mau jadi satu kesatuan mesh.**

## Latar & Konteks

Di awal belajar, kita cenderung bikin semua objek terpisah biar gampang diatur (seperti kaki meja di Level 1). Namun saat mau UV Unwrap, memberi material, atau merapikan topology, lebih praktis kalau beberapa bagian yang **secara fisik menyatu** jadi satu mesh. Di sinilah `Join` dan `Separate` berperan.

## Istilah Kunci

- **Join (`Ctrl+J`)** — Menggabungkan beberapa objek menjadi satu objek.
- **Separate (`P`)** — Memisahkan seleksi di Edit Mode menjadi objek baru.
- **Multi-object Edit Mode** — Mengedit lebih dari satu objek bersamaan di Edit Mode.
- **Object Mode** — Mode untuk mengelola objek secara keseluruhan.
- **Edit Mode** — Mode untuk mengedit vertex, edge, face di dalam mesh.

## Penerapan / Contoh

Konteks: Kita bikin prop mekanik sederhana, misalnya "wadah + tutup" atau "handle + badan".

- **Sebelum digabung**: Badan dan pegangan dibuat terpisah biar lebih mudah dibentuk dan diposisikan.
- **Saat siap UV/Material**: Kedua bagian yang saling bersentuhan bisa di-*join* jadi satu mesh biar proses UV Unwrap jadi lebih terkontrol.
- **Butuh perbaikan terpisah**: Jika ada bagian yang salah bentuk, kita bisa *separate* lagi untuk diedit dengan lebih leluasa.

## Bedah Contoh (Step-by-Step)

Kita praktik menggabungkan dan memisahkan objek sederhana.

**Langkah 1 — Buat dua objek terpisah**

Buat `Cube` dan `Cylinder` dengan `Shift+A > Mesh`. Posisikan Cylinder menempel di sisi Cube, layaknya gagang yang bakal kita satukan.

**Langkah 2 — Coba Multi-object Edit Mode**

Pilih Cube, lalu `Shift+Klik` Cylinder. Tekan `Tab` untuk masuk Edit Mode. Sekarang kita bisa milih vertex/edge/face dari **kedua objek** bersamaan tanpa meng-join mereka. Ini cocok buat merapikan sambungan secara cepat.

**Langkah 3 — Join jadi satu objek**

Keluar ke Object Mode (`Tab`). Pilih kedua objek lagi (`Shift+Klik`). Tekan `Ctrl+J`. Sekarang hanya ada **satu objek** di Outliner. Nama yang dipakai adalah nama objek yang kita klik terakhir (*active object*).

**Langkah 4 — Separate kembali**

Masuk Edit Mode (`Tab`), pilih beberapa face/vertex yang ingin dipisahkan. Tekan `P` > `Selection`. Keluar ke Object Mode, bagian yang dipilih tadi akan menjadi objek baru terpisah.

**Langkah 5 — Cek di Outliner**

Perhatikan perbedaan sebelum dan sesudah. Sebelum join, ada 2 entri terpisah. Sesudah join, jadi 1 entri. Sesudah separate, kembali jadi objek terpisah dengan nama baru.

| Langkah | Yang diamati | Alasan/kesimpulan |
|---|---|---|
| 1 | Dua objek terpisah | Lebih mudah diposisikan & dibentuk |
| 2 | Bisa diedit barengan | Multi-object Edit Mode hemat langkah |
| 3 | Jadi satu objek di Outliner | Siap di-manage sebagai satu kesatuan |
| 4 | Bisa dipisahkan lagi | Fleksibel, nggak permanen |
| 5 | Hirarki objek berubah | Penting buat organisasi scene |

**Kesimpulan:**

Gunakan **Multi-object Edit Mode** untuk koreksi cepat. Gunakan **Join (`Ctrl+J`)** hanya saat bagian-bagian benar-benar ingin menjadi **satu mesh**. Gunakan **Separate (`P`)** kalau butuh memisahkan kembali untuk perbaikan.

## Analogi

Seperti merakit mainan LEGO. Kamu bisa menyusun potongannya terpisah dulu biar gampang dipasang. Kalau potongan-potongan itu udah benar-benar menyatu jadi satu bagian utama, kamu bisa "merekatkannya" jadi satu unit. Tapi kalau ada kesalahan, kamu tetap bisa melepasnya lagi buat diperbaiki.

## Dipakai untuk Apa

- **Mengelola komponen rumit** — Pisahkan gagang, badan, tutup biar nggak bingung.
- **Persiapan UV Unwrap** — Menggabungkan bagian yang ingin di-UV barengan biar lebih efisien.
- **Koreksi sambungan** — Pakai Multi-object Edit Mode buat rapihin lekukan tanpa meng-join dulu.
- **Organisasi scene** — Memisahkan atau menggabungkan sesuai kebutuhan produksi.
- **Optimasi kerja** — Hindari meng-join terlalu awal sebelum bentuk final fix.

## Kesalahpahaman Umum

- **"Join itu sama kayak Parent"** → Beda. *Parenting* cuma hubungan, objek tetap terpisah. *Join* menggabungkan jadi **satu mesh**.
- **"Setelah Join nggak bisa dipisahkan"** → Bisa, pakai *Separate* di Edit Mode dengan seleksi yang tepat.
- **"Harus selalu Join semua"** → Justru lebih aman biarin terpisah sampai benar-benar butuh jadi satu kesatuan.
- **"Salah urutan pilih objek pas Join"** → Objek terakhir yang dipilih jadi *active object*, namanya yang akan dipakai. Ini bisa mempengaruhi *origin*.
- **"Multi-object Edit Mode bikin bingung"** → Awalnya iya, tapi sangat berguna buat merapikan tanpa mengubah struktur objek.

## Hubungan dengan Materi Sebelumnya

Berkaitan dengan **materi 6 (Menyusun Objek — Parenting, Duplikasi, Snapping Dasar)**. Kalau *Parenting* fokus ke "bergerak barengan", *Join/Separate* fokus ke "menjadi satu mesh". Langsung dipakai di **materi 18 (Retopology Dasar untuk Objek Sculpt)** dan persiapan **UV Unwrapping** di Level 4.

## Sumber & Rujukan

- **Blender Foundation** — *Blender Manual: Joining and Separating* (2024). Penjelasan resmi Join & Separate.
- **Blender Foundation** — *Blender Manual: Edit Mode* (2024). Multi-object editing.
- **Andrew Price (Blender Guru)** — *Blender Beginner Tutorial Series* (2020–2023). Praktik pengelolaan objek.
- **Grant Abbitt** — *Blender Modeling Fundamentals* (2019–2023). Contoh penggunaan Join/Separate di workflow nyata.

## Soal Latihan & Jawaban

### Soal

Kamu punya dua objek terpisah: "Body" dan "Handle". Kamu pengen merapihin transisi antara keduanya tanpa menggabungkan jadi satu mesh dulu. Lalu setelah rapi, kamu pengen menggabungkannya biar bisa di-UV barengan. Apa yang kamu lakukan?

### Jawaban

Pertama, pilih **Body** lalu `Shift+Klik` **Handle**, tekan `Tab` masuk **Multi-object Edit Mode**. Dari sini kamu bisa milih vertex/edge di kedua objek barengan dan merapihin transisinya dengan `G`, `Scale`, dll tanpa `Ctrl+J`.

Setelah bentuk transisinya udah rapi dan fix, keluar ke Object Mode, pilih keduanya (`Shift+Klik`), lalu tekan `Ctrl+J`. Sekarang jadi **satu objek** dan siap untuk di-UV Unwrap di Level 4.
