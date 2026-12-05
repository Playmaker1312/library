# 🗺 Roadmap Roblox Studio: Dari Nol Membangun & Mempublikasikan Game

## Filosofi Roadmap Ini

> **"Game bukan dibayangkan, tapi dibangun part demi part, script demi script."** — Roblox Studio hanya bisa dikuasai dengan tangan kotor: menaruh part, menulis script, menekan Play, dan memperbaiki yang rusak berulang kali.

### Prinsip Desain

- **Satu Skenario, Tuntas**: Membangun game _"Tower Obby"_ (game obstacle course) dari map kosong sampai dipublikasikan online lengkap dengan checkpoint, leaderboard, dan sistem coin.
- **Praktik, Bukan Teori**: Setiap konsep (part, script, event, UI) langsung dipraktikkan di Studio, bukan sekadar dibaca.
- **Benang Merah Eksplisit**: Part kosong → dunia game → script yang menghidupkan dunia → sistem data pemain → game online yang bisa dimainkan orang lain.

### Prasyarat Sebelum Memulai

text

```
Sebelum roadmap ini, pastikan sudah:
├── Punya akun Roblox aktif (sudah verifikasi email)
├── Komputer memenuhi spesifikasi minimum Roblox Studio (Windows 10+/macOS, GPU DirectX 10+)
├── Roblox Studio ter-install — cek versi via menu Help → About Roblox Studio
└── (Opsional) paham logika dasar pemrograman — mempercepat Level 3 ke atas
```

### Spesifikasi Skenario

|Aspek|Keterangan|
|---|---|
|Nama Skenario|**Tower Obby** — Game Obstacle Course dari Nol sampai Publish|
|Deskripsi|Game obby bertingkat dengan sistem checkpoint, leaderboard waktu/stage, coin, dan shop sederhana, dipublikasikan ke Roblox dan bisa dimainkan publik|
|Yang Dibangun/Dilakukan|Map obby bertingkat → sistem checkpoint & respawn → leaderstats → DataStore → shop GUI → Game Pass & Developer Product → publish game|
|Alat Pendukung|Roblox Studio (versi terbaru 2024), Roblox Player, akun Roblox (Developer)|
|Target Akhir|Game obby online di profil Roblox, bisa dimainkan multiplayer, punya checkpoint, leaderboard, dan sistem coin + shop berjalan|

---

## 📋 Gambaran Besar — Apa yang Akan Dikuasai

text

```
Level 1: Konsep & Setup — interface Studio, part pertama, workspace
    ↓
Level 2: Building & Desain Dunia — part, material, terrain, lighting
    ↓
Level 3: Scripting Dasar (Luau) — Script/LocalScript/ModuleScript, logika dasar
    ↓
Level 4: Interaksi & Sistem Game — checkpoint, leaderstats, DataStore
    ↓
Level 5: UI & Monetisasi — GUI shop, RemoteEvent, Game Pass, Developer Product
    ↓
Level 6: Optimasi, Publish & Analytics — performa, publish, update, monitoring
```

---

## 🟢 LEVEL 1: Konsep & Setup (Minggu 1-2)

> **Tema**: _Mengenal Roblox Studio sebagai mesin pembuat dunia_  
> **Benang Merah**: Instal Studio → kenali interface → taruh part pertama → ini adalah "Hello World"-nya game development  
> **Output**: Workspace kosong dengan beberapa part & model dasar tersusun rapi  
> **Praktik Nyata**: Membuat platform dasar "lantai awal" game obby  
> **Perintah Kunci**: `Insert Part`, `Group`, `F (Focus)`, `Ctrl+Shift+F (Freeze)`

---

### A. Mengenal Roblox Studio

> 💡 **Mengapa dimulai di sini?** Sebelum membangun apa pun, harus kenal dulu "kanvas"-nya — interface dan ekosistem Roblox.

1. `[[1. Apa itu Roblox Studio & Ekosistem Roblox]]`
    
    - Roblox Studio = IDE visual untuk membuat game di platform Roblox; dibedakan dari Roblox Player (untuk main)
    - **Cheatsheet**: Studio = buat game; Player = main game; Roblox.com = marketplace & profil
    - **Error umum**: Bingung install Player vs Studio → solusi: Studio diunduh dari create.roblox.com
    - _Langkah konkret_: Buka create.roblox.com, buat "Experience" baru dari template kosong (Baseplate)
2. `[[2. Instalasi & Login Roblox Studio]]`
    
    - Download, install, login dengan akun Roblox
    - **Cheatsheet**: Help → About Roblox Studio → cek versi
    - **Error umum**: Studio tidak bisa dibuka setelah update Windows → solusi: reinstall via roblox.com/download
    - _Langkah konkret_: Buka Studio, pilih template "Baseplate", klik Create
3. `[[3. Mengenal Interface Studio (Explorer, Properties, Toolbox, Viewport)]]`
    
    - Explorer = struktur objek game; Properties = atribut objek terpilih; Toolbox = asset gratis; Viewport = area 3D
    - **Cheatsheet**: `View` tab → aktifkan Explorer & Properties jika hilang
    - **Error umum**: Panel Explorer/Properties hilang → solusi: tab View → centang ulang
    - _Langkah konkret_: Klik Baseplate di Explorer, lihat propertinya di Properties panel

### B. Workspace & Objek Pertama

4. `[[4. Part — Objek Dasar Dunia Roblox]]`
    
    - Part = blok bangunan dasar (kubus, bola, wedge, dsb.)
    - **Cheatsheet**: `Home → Part` → insert; drag handle untuk resize
    - **Error umum**: Part tembus lantai saat Play → solusi: pastikan `Anchored = true` untuk objek statis
    - _Langkah konkret_: Insert 5 part berbeda ukuran sebagai "lantai bertingkat"
5. `[[5. Model & Grouping]]`
    
    - Mengelompokkan beberapa part jadi satu Model agar mudah dikelola
    - **Cheatsheet**: Select multiple (Ctrl+klik) → Ctrl+G untuk Group
    - **Error umum**: Model bergerak aneh saat di-rotate → solusi: pastikan PrimaryPart sudah diset
    - _Langkah konkret_: Group 5 part lantai jadi Model bernama "Stage1"
6. `[[6. Navigasi Viewport & Camera Control]]`
    
    - Navigasi 3D: pan, zoom, rotate, focus ke objek
    - **Cheatsheet**: `F` → focus ke objek terpilih; Scroll → zoom; Klik kanan+drag → rotate camera
    - **Error umum**: Kamera "tersesat" jauh dari map → solusi: select objek di Explorer lalu tekan `F`
    - _Langkah konkret_: Latihan navigasi sampai lancar berpindah antar bagian map

---

### 🏗 Checkpoint Level 1

✅ Checklist sebelum lanjut ke Level 2:

text

```
PEMAHAMAN:
├── Bisa jelaskan beda Roblox Studio vs Roblox Player
└── Bisa jelaskan fungsi Explorer, Properties, Toolbox, Viewport

PRAKTIK:
├── Berhasil install & login Studio
├── Berhasil membuat & mengelompokkan part jadi Model
└── Lancar bernavigasi di Viewport (zoom, rotate, focus)

TROUBLESHOOTING:
├── Bisa mengatasi part yang "jatuh tembus" (Anchored)
└── Bisa mengatasi panel UI yang hilang
```

---

## 🟢 LEVEL 2: Building & Desain Dunia (Minggu 3-4)

> **Tema**: _Membangun map obby yang terlihat seperti game sungguhan_  
> **Benang Merah**: Part polos → diberi material & warna → ditambah terrain & lighting → map terasa hidup  
> **Output**: Map obby 5-10 stage dengan terrain, lighting, dan dekorasi dasar  
> **Praktik Nyata**: Membangun seluruh jalur obby dari start sampai finish  
> **Perintah Kunci**: `Union`, `Negate`, `Terrain Editor`, `Material`

---

### A. Building Tools

> 💡 **Mengapa dimulai di sini?** Sebelum scripting, dunia fisiknya harus selesai dulu — tidak ada yang bisa dimainkan tanpa map.

7. `[[7. Move, Scale, Rotate Tool]]`
    
    - Tiga tool dasar manipulasi objek
    - **Cheatsheet**: `R` → Rotate; `T` → Move; `Ctrl+R` toggle local/global axis
    - **Error umum**: Objek miring tak sengaja → solusi: klik kanan → Reset posisi/rotasi di Properties (CFrame)
    - _Langkah konkret_: Susun 10 part sebagai jalur obby melingkar
8. `[[8. Material & Color (Properties)]]`
    
    - Properti `Material` dan `Color`/`BrickColor` mengubah tampilan permukaan
    - **Cheatsheet**: Properties → Material (dropdown); Color3 untuk warna custom
    - **Error umum**: Warna tidak berubah → solusi: pastikan edit di `Color`, bukan `BrickColor` yang overlap
    - _Langkah konkret_: Beri setiap stage material & warna berbeda sebagai penanda level
9. `[[9. Union, Negate, Mesh Part (CSG Dasar)]]`
    
    - Menggabungkan (Union) atau melubangi (Negate) part untuk bentuk kompleks
    - **Cheatsheet**: Select 2+ part → Model tab → Union/Negate
    - **Error umum**: Union gagal/error "too complex" → solusi: sederhanakan jumlah part sebelum union
    - _Langkah konkret_: Buat 1 obstacle unik dengan Union (misal: gerbang berlubang)

### B. Terrain & Environment

10. `[[10. Terrain Editor (Generate, Sculpt)]]`
    
    - Membuat medan alami (bukit, air, pasir) dengan tool Terrain
    - **Cheatsheet**: Home → Terrain Editor → Generate/Sculpt/Paint/Erode
    - **Error umum**: Terrain lag berat → solusi: kecilkan brush size, hindari generate area raksasa
    - _Langkah konkret_: Tambahkan background terrain (gunung/air) di sekitar map obby
11. `[[11. Lighting & Atmosphere]]`
    
    - Mengatur pencahayaan global via `Lighting` service
    - **Cheatsheet**: Explorer → Lighting → atur `Brightness`, `ClockTime`, `Atmosphere`
    - **Error umum**: Map terlalu gelap/terang → solusi: sesuaikan `Brightness` & `ClockTime`
    - _Langkah konkret_: Set waktu jadi sore hari & tambah efek Atmosphere ringan
12. `[[12. Decal, Texture, SpecialMesh]]`
    
    - Menambahkan gambar/tekstur pada permukaan part
    - **Cheatsheet**: Insert → Decal → set `Texture` dengan asset ID
    - **Error umum**: Decal tidak muncul → solusi: pastikan ID gambar valid & sudah di-approve Roblox
    - _Langkah konkret_: Tambahkan papan nama "START" dan "FINISH" dengan Decal

### C. Toolbox & Asset

13. `[[13. Toolbox — Model & Asset Bawaan/Komunitas]]`
    
    - Mengambil asset gratis dari marketplace Roblox
    - **Cheatsheet**: View → Toolbox → cari model → drag ke Viewport
    - **Error umum**: Model dari Toolbox berisi script berbahaya → solusi: cek Explorer isi model sebelum pakai, hapus script mencurigakan
    - _Langkah konkret_: Ambil 1 model dekorasi (pohon/batu) dari Toolbox
14. `[[14. Mengorganisir Explorer (Folder, Naming Convention)]]`
    
    - Menjaga struktur project tetap rapi dengan Folder dan penamaan konsisten
    - **Cheatsheet**: Insert → Folder; rename dengan `F2`
    - **Error umum**: Explorer berantakan, sulit cari objek → solusi: kelompokkan per Folder (Stages, Decor, Scripts)
    - _Langkah konkret_: Buat Folder "Stages" berisi semua Model Stage1-Stage5

---

### 🏗 Checkpoint Level 2

✅ Checklist sebelum lanjut ke Level 3:

text

```
PEMAHAMAN:
├── Bisa jelaskan beda Union vs Negate
└── Bisa jelaskan fungsi service Lighting & Terrain

PRAKTIK:
├── Map obby 5-10 stage selesai dibangun & dirapikan di Explorer
├── Terrain & lighting dasar sudah diterapkan
└── Minimal 1 obstacle hasil Union/Negate ada di map

TROUBLESHOOTING:
├── Bisa mengatasi lag akibat terrain berlebihan
└── Bisa mengatasi asset Toolbox yang mengandung script tak dikenal
```

---

## 🟢 LEVEL 3: Scripting Dasar (Luau) (Minggu 5-7)

> **Tema**: _Menghidupkan dunia statis dengan logika Luau_  
> **Benang Merah**: Part diam → diberi script → part bisa bergerak, bereaksi, berubah  
> **Output**: Beberapa part interaktif (platform bergerak, pintu, trap sederhana)  
> **Praktik Nyata**: Membuat obstacle bergerak menggunakan script  
> **Perintah Kunci**: `print()`, `wait()`/`task.wait()`, `.Touched`, `:FindFirstChild()`

---

### A. Pengenalan Scripting

> 💡 **Mengapa dimulai di sini?** Setelah dunia fisik jadi, game butuh "otak" — Luau adalah bahasa yang menghidupkannya.

15. `[[15. Apa itu Luau & Script Editor]]`
    
    - Luau = dialek Lua milik Roblox; Script Editor = tempat menulis kode
    - **Cheatsheet**: Insert Script lewat klik kanan objek → Insert Object → Script
    - **Error umum**: Script tidak jalan → solusi: cek lokasi script (harus di ServerScriptService/objek yang tepat)
    - _Langkah konkret_: Buat Script pertama berisi `print("Halo Obby!")`
16. `[[16. Script vs LocalScript vs ModuleScript]]`
    
    - Script = jalan di server; LocalScript = jalan di client; ModuleScript = kode yang bisa dipakai bersama
    - **Cheatsheet**: Script → ServerScriptService; LocalScript → StarterPlayerScripts/GUI; ModuleScript → ReplicatedStorage
    - **Error umum**: LocalScript diletakkan di ServerScriptService → tidak jalan → solusi: pindahkan ke StarterPlayerScripts
    - _Langkah konkret_: Buat 1 Script dan 1 LocalScript, bandingkan output di Output panel
17. `[[17. Variabel, Tipe Data, Operator Dasar Luau]]`
    
    - `local`, string, number, boolean, table; operator aritmatika & logika
    - **Cheatsheet**: `local nama = "obby"`, `..` untuk concat string
    - **Error umum**: Lupa `local` → variabel jadi global, berisiko bug → solusi: selalu deklarasi `local`
    - _Langkah konkret_: Buat variabel skor awal pemain `local score = 0`

### B. Dasar Logika & Struktur

18. `[[18. If-Else, Loop (for, while) di Luau]]`
    
    - Struktur kontrol dasar
    - **Cheatsheet**: `if ... then ... else ... end`; `for i=1,10 do ... end`
    - **Error umum**: Lupa `end` → error syntax → solusi: selalu pasangkan `end` di setiap blok
    - _Langkah konkret_: Buat loop yang mengubah warna part setiap 1 detik
19. `[[19. Function & Scope]]`
    
    - Mendefinisikan fungsi untuk kode yang bisa dipakai ulang
    - **Cheatsheet**: `local function namaFungsi(param) ... end`
    - **Error umum**: Memanggil fungsi sebelum didefinisikan → solusi: definisikan function di atas pemanggilan
    - _Langkah konkret_: Buat function `resetStage()` untuk reset posisi obstacle
20. `[[20. Referensi Objek — game, workspace, FindFirstChild, WaitForChild]]`
    
    - Cara script "menunjuk" ke objek lain di game
    - **Cheatsheet**: `workspace.Stage1`, `:WaitForChild("Part")`, `:FindFirstChild("Part")`
    - **Error umum**: `attempt to index nil` → solusi: gunakan `WaitForChild` untuk objek yang mungkin belum ter-load
    - _Langkah konkret_: Script mengambil referensi ke semua Stage via `workspace.Stages`

### C. Properti via Script

21. `[[21. Mengubah Properti Part via Script (CFrame, Position, Transparency)]]`
    
    - Menggerakkan dan mengubah tampilan part lewat kode
    - **Cheatsheet**: `part.Position = Vector3.new(x,y,z)`, `part.CFrame = part.CFrame * CFrame.new(0,5,0)`
    - **Error umum**: Platform "menembus" part lain saat digerakkan → solusi: gunakan CFrame bertahap dengan `task.wait()`
    - _Langkah konkret_: Buat 1 platform bolak-balik otomatis (moving platform)
22. `[[22. Event Dasar (Touched, MouseClick via ClickDetector)]]`
    
    - Merespons interaksi pemain
    - **Cheatsheet**: `part.Touched:Connect(function(hit) ... end)`; ClickDetector untuk klik
    - **Error umum**: Event terpicu berkali-kali tak terkendali → solusi: akan dibahas debounce di Level 4
    - _Langkah konkret_: Buat trap sederhana — part yang membuat karakter jatuh saat disentuh

---

### 🏗 Checkpoint Level 3

✅ Checklist sebelum lanjut ke Level 4:

text

```
PEMAHAMAN:
├── Bisa jelaskan beda Script, LocalScript, ModuleScript
└── Bisa jelaskan kapan pakai FindFirstChild vs WaitForChild

PRAKTIK:
├── Berhasil membuat platform bergerak dengan script
├── Berhasil membuat event Touched yang berfungsi
└── Bisa membaca & memperbaiki error dari Output panel

TROUBLESHOOTING:
├── Bisa mengatasi error "attempt to index nil"
└── Bisa mengatasi script yang salah ditempatkan (Script vs LocalScript)
```

---

## 🟢 LEVEL 4: Interaksi & Sistem Game (Minggu 8-10)

> **Tema**: _Membangun sistem inti game: checkpoint, leaderboard, dan data pemain_  
> **Benang Merah**: Pemain menyentuh checkpoint → progress tersimpan → leaderboard terupdate → data persisten antar sesi  
> **Output**: Sistem checkpoint lengkap + leaderstats + DataStore berfungsi  
> **Praktik Nyata**: Implementasi sistem checkpoint & penyimpanan stage pemain  
> **Perintah Kunci**: `leaderstats`, `DataStoreService`, `pcall`, `debounce`

---

### A. Interaksi Pemain

> 💡 **Mengapa dimulai di sini?** Map dan script dasar sudah ada; sekarang game butuh "aturan main" yang melibatkan pemain sungguhan.

23. `[[23. Player & Character — game.Players, LocalPlayer, Humanoid]]`
    
    - Mengakses data pemain yang sedang bermain
    - **Cheatsheet**: `game.Players.PlayerAdded`, `player.Character`, `humanoid.Health`
    - **Error umum**: Script jalan sebelum Character spawn → solusi: gunakan `CharacterAdded:Wait()`
    - _Langkah konkret_: Script print nama pemain saat join
24. `[[24. Touched Event untuk Checkpoint]]`
    
    - Mendeteksi pemain menyentuh checkpoint tertentu
    - **Cheatsheet**: `checkpoint.Touched:Connect(function(hit) local player = game.Players:GetPlayerFromCharacter(hit.Parent) end)`
    - **Error umum**: Event terpicu oleh bukan karakter (misal bola) → solusi: validasi `hit.Parent:FindFirstChild("Humanoid")`
    - _Langkah konkret_: Buat 5 checkpoint yang menyimpan stage terakhir pemain
25. `[[25. SpawnLocation & Respawn System]]`
    
    - Mengatur titik respawn dinamis sesuai progress
    - **Cheatsheet**: Insert → SpawnLocation; `player:LoadCharacter()` untuk respawn manual
    - **Error umum**: Pemain selalu respawn di titik awal → solusi: ubah posisi spawn via script sesuai checkpoint tersimpan
    - _Langkah konkret_: Pemain yang mati akan respawn di checkpoint terakhir, bukan dari awal

### B. Leaderboard & Data

26. `[[26. Leaderstats — Membuat Leaderboard Sederhana]]`
    
    - Menampilkan data pemain (stage, coin) di leaderboard bawaan Roblox
    - **Cheatsheet**: Folder bernama `"leaderstats"` di dalam Player, isi IntValue/StringValue
    - **Error umum**: Leaderboard tidak muncul → solusi: pastikan nama folder persis `"leaderstats"`
    - _Langkah konkret_: Tambahkan value "Stage" dan "Coins" ke leaderstats tiap pemain
27. `[[27. DataStoreService — Menyimpan Data Pemain]]`
    
    - Menyimpan progress pemain agar tidak hilang saat keluar game
    - **Cheatsheet**: `DataStoreService:GetDataStore("PlayerData")`, `:SetAsync()`, `:GetAsync()`
    - **Error umum**: Data tidak tersimpan di Studio → solusi: aktifkan "Enable Studio Access to API Services" di Game Settings
    - _Langkah konkret_: Simpan stage & coin pemain saat `PlayerRemoving`
28. `[[28. Pcall & Error Handling pada DataStore]]`
    
    - Menangani kegagalan request DataStore dengan aman
    - **Cheatsheet**: `local success, err = pcall(function() ... end)`
    - **Error umum**: Game crash saat DataStore API down → solusi: selalu bungkus panggilan DataStore dengan `pcall`
    - _Langkah konkret_: Bungkus semua kode SetAsync/GetAsync dengan pcall + retry sederhana

### C. Sistem Game Dasar

29. `[[29. Debounce — Mencegah Event Terpicu Berkali-kali]]`
    
    - Teknik membatasi frekuensi eksekusi event
    - **Cheatsheet**: pola `if debounce then return end debounce = true ... task.wait(1) debounce = false`
    - **Error umum**: Coin bertambah berkali-kali dalam sekali sentuh → solusi: terapkan debounce per objek
    - _Langkah konkret_: Terapkan debounce pada checkpoint agar tidak trigger berulang
30. `[[30. Membuat Sistem Checkpoint Stage Lengkap]]`
    
    - Menggabungkan semua konsep di atas jadi satu sistem utuh
    - **Cheatsheet**: Checkpoint → cek stage tersimpan → update leaderstats → simpan ke DataStore
    - **Error umum**: Stage pemain reset ke 1 setelah rejoin → solusi: pastikan GetAsync dipanggil saat `PlayerAdded`
    - _Langkah konkret_: Uji end-to-end: main → sentuh checkpoint → keluar game → masuk lagi → stage tetap tersimpan

---

### 🏗 Checkpoint Level 4

✅ Checklist sebelum lanjut ke Level 5:

text

```
PEMAHAMAN:
├── Bisa jelaskan alur data: Touched → leaderstats → DataStore
└── Bisa jelaskan kenapa DataStore butuh pcall

PRAKTIK:
├── Leaderboard menampilkan Stage & Coins secara real-time
├── Progress pemain tersimpan dan ter-load ulang saat rejoin
└── Checkpoint tidak ter-trigger berulang (debounce bekerja)

TROUBLESHOOTING:
├── Bisa mengatasi "Enable Studio Access to API Services" belum aktif
└── Bisa mengatasi leaderstats yang tidak muncul di Player
```

---

## 🟢 LEVEL 5: UI & Monetisasi (Minggu 11-13)

> **Tema**: _Menambahkan antarmuka & cara game menghasilkan pendapatan_  
> **Benang Merah**: Data server → ditampilkan di GUI client → pemain beli item → transaksi tervalidasi di server  
> **Output**: Shop GUI fungsional + Game Pass + Developer Product terintegrasi  
> **Praktik Nyata**: Membangun shop sederhana tempat pemain membeli skin/boost dengan coin  
> **Perintah Kunci**: `RemoteEvent`, `RemoteFunction`, `MarketplaceService`

---

### A. UI Dasar

> 💡 **Mengapa dimulai di sini?** Sistem backend sudah solid; sekarang pemain butuh cara visual untuk berinteraksi dengannya.

31. `[[31. ScreenGui, Frame, TextLabel, TextButton]]`
    
    - Elemen dasar antarmuka Roblox
    - **Cheatsheet**: Insert ScreenGui di StarterGui → tambah Frame → TextButton
    - **Error umum**: GUI hanya tampil di Studio, hilang saat Play nyata → solusi: pastikan diletakkan di StarterGui, bukan langsung di PlayerGui
    - _Langkah konkret_: Buat panel GUI menampilkan jumlah Coin pemain
32. `[[32. UI Layout (UIListLayout, UIGridLayout) & Responsive (Scale vs Offset)]]`
    
    - Mengatur tata letak otomatis & responsif di berbagai ukuran layar
    - **Cheatsheet**: Gunakan `Scale` untuk ukuran relatif, hindari `Offset` murni agar responsif
    - **Error umum**: GUI berantakan di layar mobile → solusi: gunakan UIListLayout + Scale, uji dengan Device Emulator
    - _Langkah konkret_: Susun daftar item shop dengan UIListLayout

### B. Komunikasi Client-Server

33. `[[33. RemoteEvent — Client ke Server]]`
    
    - Mengirim permintaan dari client (klik tombol) ke server (proses transaksi)
    - **Cheatsheet**: `RemoteEvent:FireServer(args)` di client, `:OnServerEvent:Connect()` di server
    - **Error umum**: Memvalidasi harga/logika di client (bisa di-exploit) → solusi: validasi selalu di server
    - _Langkah konkret_: Tombol "Beli" di GUI memicu RemoteEvent ke server
34. `[[34. RemoteFunction — Request Data dari Server]]`
    
    - Meminta data dan menunggu balasan (misal: cek saldo coin)
    - **Cheatsheet**: `RemoteFunction:InvokeServer()`, server `.OnServerInvoke = function() return data end`
    - **Error umum**: RemoteFunction membuat game "freeze" jika server lambat merespons → solusi: gunakan untuk request ringan saja, hindari loop berat
    - _Langkah konkret_: GUI menampilkan saldo coin terkini via RemoteFunction
35. `[[35. Membuat Shop GUI Sederhana (Beli Item dengan Coin)]]`
    
    - Menggabungkan UI + RemoteEvent + validasi server
    - **Cheatsheet**: Client kirim itemId → server cek saldo → kurangi coin → berikan item
    - **Error umum**: Pemain bisa beli item dua kali dengan spam klik → solusi: debounce + validasi ulang saldo di server
    - _Langkah konkret_: Uji beli 1 item: saldo berkurang, item masuk ke inventory/karakter

### C. Monetisasi

36. `[[36. Game Pass — Akses Fitur Premium]]`
    
    - Item sekali beli permanen (misal: akses area VIP)
    - **Cheatsheet**: Buat Game Pass di Creator Dashboard, cek kepemilikan dengan `MarketplaceService:UserOwnsGamePassAsync()`
    - **Error umum**: Cek kepemilikan dilakukan di client → bisa dimanipulasi → solusi: selalu cek di server
    - _Langkah konkret_: Buat 1 Game Pass "Double Jump" dan validasi di server
37. `[[37. Developer Product — Pembelian Berulang (Coin Pack)]]`
    
    - Item yang bisa dibeli berkali-kali (misal: paket coin)
    - **Cheatsheet**: Buat Developer Product → `MarketplaceService:PromptProductPurchase()`
    - **Error umum**: Pemain membeli tapi item tidak diberikan (karena server restart) → solusi: gunakan `ProcessReceipt` dengan penyimpanan status transaksi
    - _Langkah konkret_: Buat Developer Product "100 Coin" dan uji pembeliannya
38. `[[38. MarketplaceService — Memproses Pembelian]]`
    
    - Menangani callback `ProcessReceipt` dengan benar agar transaksi aman
    - **Cheatsheet**: `MarketplaceService.ProcessReceipt = function(receiptInfo) ... return Enum.ProductPurchaseDecision.PurchaseGranted end`
    - **Error umum**: Lupa return `PurchaseGranted` → Roblox akan retry terus-menerus → solusi: selalu return status yang sesuai
    - _Langkah konkret_: Tes pembelian Developer Product di mode Play (Test Mode) dan verifikasi coin bertambah

---

### 🏗 Checkpoint Level 5

✅ Checklist sebelum lanjut ke Level 6:

text

```
PEMAHAMAN:
├── Bisa jelaskan kenapa validasi transaksi harus di server
└── Bisa jelaskan beda Game Pass vs Developer Product

PRAKTIK:
├── Shop GUI berfungsi end-to-end (beli → saldo berubah → item diberikan)
├── Minimal 1 Game Pass dan 1 Developer Product berjalan
└── RemoteEvent/RemoteFunction tidak error saat dipakai bersamaan banyak pemain

TROUBLESHOOTING:
├── Bisa mengatasi ProcessReceipt yang tidak mengembalikan status
└── Bisa mengatasi exploit sederhana (klik beli berkali-kali/spam)
```

---

## 🟢 LEVEL 6: Optimasi, Publish & Analytics (Minggu 14-15)

> **Tema**: _Menyiapkan game untuk dimainkan publik secara stabil_  
> **Benang Merah**: Game yang berfungsi di Studio → dioptimasi → dipublikasikan → dipantau → terus diperbarui  
> **Output**: Game live di Roblox, bisa dimainkan publik, dengan monitoring dasar  
> **Praktik Nyata**: Publish Tower Obby dan memantau performanya  
> **Perintah Kunci**: `Publish to Roblox`, `Game Settings`, `MicroProfiler`

---

### A. Optimasi

> 💡 **Mengapa dimulai di sini?** Sebelum dilempar ke publik, game harus stabil dan tidak lag di berbagai perangkat.

39. `[[39. Optimasi Part Count & Streaming]]`
    
    - Mengurangi beban render dengan membatasi jumlah part & mengaktifkan StreamingEnabled
    - **Cheatsheet**: Game Settings → World → aktifkan `StreamingEnabled` untuk map besar
    - **Error umum**: Part jauh tidak muncul saat StreamingEnabled aktif → solusi: atur `StreamingMinRadius`/`StreamingTargetRadius` sesuai kebutuhan
    - _Langkah konkret_: Gabungkan part dekoratif yang tidak perlu collision menjadi Union/Mesh untuk kurangi jumlah part
40. `[[40. Script Performance (task.wait, Event-driven vs Loop)]]`
    
    - Menghindari loop yang membebani server
    - **Cheatsheet**: Gunakan event (`Touched`, `Changed`) dibanding `while true do task.wait() end` jika memungkinkan
    - **Error umum**: Server lag karena banyak loop tak perlu → solusi: ganti polling loop dengan event-driven, cek dengan MicroProfiler (`Ctrl+Shift+F6`)
    - _Langkah konkret_: Audit semua script, ganti loop berat jadi event-driven bila ada

### B. Publish & Konfigurasi

41. `[[41. Publish ke Roblox — Game Settings, Thumbnail, Icon]]`
    
    - Mempublikasikan game agar bisa diakses publik
    - **Cheatsheet**: File → Publish to Roblox; atur nama, deskripsi, thumbnail, genre di Game Settings
    - **Error umum**: Game tetap "Private" setelah publish → solusi: ubah Access Permission jadi "Public" di Creator Dashboard
    - _Langkah konkret_: Publish Tower Obby, isi thumbnail & deskripsi, set akses Public
42. `[[42. Access & Permission (Team Create, Collaborators)]]`
    
    - Mengatur siapa yang bisa mengedit game bersama (kolaborasi tim)
    - **Cheatsheet**: File → Collaborate / Team Create untuk edit bersama real-time
    - **Error umum**: Perubahan hilang karena dua orang edit bersamaan tanpa Team Create → solusi: selalu pakai Team Create untuk kerja tim
    - _Langkah konkret_: Undang 1 kolaborator (atau akun kedua) untuk mencoba Team Create

### C. Monitoring & Update

43. `[[43. Roblox Analytics Dashboard Dasar]]`
    
    - Memantau jumlah pemain, retensi, dan pendapatan dari dashboard Creator
    - **Cheatsheet**: create.roblox.com → pilih Experience → tab Analytics
    - **Error umum**: Data analytics tidak muncul langsung → solusi: tunggu beberapa jam, data terupdate berkala
    - _Langkah konkret_: Cek metrik dasar: Visits, Active Players, Average Session Time
44. `[[44. Update Game (Publish Ulang, Versioning Sederhana)]]`
    
    - Mempublikasikan perubahan tanpa mengganggu pemain aktif
    - **Cheatsheet**: Publish ulang otomatis mengganti versi live; pakai nama file lokal berversi sebagai backup manual
    - **Error umum**: Fitur baru bug dan merusak game live → solusi: uji dulu di tempat terpisah (Experience uji coba) sebelum publish ke game utama
    - _Langkah konkret_: Tambahkan 1 stage baru, uji di Studio, lalu publish update
45. `[[45. Troubleshooting Umum Game Live (Lag, Error Player Report)]]`
    
    - Menangani masalah yang hanya muncul saat game sudah live
    - **Cheatsheet**: Developer Console (`Shift+F9`) saat live untuk cek error real-time
    - **Error umum**: Error DataStore muncul hanya di live server (tidak di Studio) → solusi: tambahkan logging (print ke Output/DataStore log) untuk investigasi
    - _Langkah konkret_: Simulasikan error (misal matikan internet sesaat) dan cek bagaimana game menangani kegagalan

---

### 🏗 Checkpoint Level 6

✅ Checklist akhir (Skenario Tuntas):

text

```
PEMAHAMAN:
├── Bisa jelaskan pentingnya optimasi sebelum publish
└── Bisa jelaskan alur publish-update yang aman

PRAKTIK:
├── Game Tower Obby berhasil dipublikasikan dan bisa diakses publik
├── Minimal 1 update berhasil dipublikasikan ulang tanpa merusak game
└── Analytics dashboard bisa dibaca dan dipahami

TROUBLESHOOTING:
├── Bisa mengatasi game yang lag akibat part/script berlebihan
└── Bisa mengatasi error yang hanya muncul di server live (bukan Studio)
```

---

## ✅ Ringkasan Skenario Akhir

Setelah 6 level, kamu telah membangun **Tower Obby** secara utuh:

text

```
Part kosong (Level 1)
   → Map obby lengkap dengan terrain & lighting (Level 2)
   → Obstacle hidup dengan Luau script (Level 3)
   → Sistem checkpoint, leaderboard, DataStore (Level 4)
   → Shop GUI & monetisasi (Game Pass/Dev Product) (Level 5)
   → Game live, dioptimasi, dipantau, dan ter-update (Level 6)
```

Hasil akhir: **game obby fungsional di Roblox**, bisa dimainkan multiplayer, punya progres tersimpan, dan punya mekanisme monetisasi dasar — siap dikembangkan lebih lanjut (lebih banyak stage, sistem baru, atau genre lain).

[Format Roadmap Tool & Teknologi.pdfPDF](https://messages-prod.27c852f3500f38c1e7786e2c9ff9e48f.r2.cloudflarestorage.com/019b2248-2ae6-7b1e-b795-0525a153f6b6/1792827980130-Format%20Roadmap%20Tool%20%26%20Teknologi.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=b33de61d4f22a31b59b25364ab5037c5%2F20261024%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20261024T074622Z&X-Amz-Expires=3600&X-Amz-Signature=f2f32e51728166d9cc54a8ca68c6dc438da077528767b77268977f56badd31d8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

buatkan aku roadmap untuk belajar roblox studio, buatkan sesuai format roadmap di atas