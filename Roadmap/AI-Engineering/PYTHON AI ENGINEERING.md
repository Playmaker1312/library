
# 🗺 Roadmap Python AI Engineering: Dari Skrip Pertama ke Asisten AI Siap Produksi

## Filosofi Roadmap Ini

> **"Sistem AI yang baik tidak dimulai dari model paling canggih, melainkan dari data yang rapi, kode yang bisa diuji, dan layanan yang bisa dijalankan orang lain."** — Banyak pemula langsung loncat ke deep learning atau LLM tanpa fondasi Python yang kuat, sehingga sulit men-debug, sulit membaca error, dan sulit menjelaskan hasil. Roadmap ini menyusun Python sebagai fondasi yang mengantar ke AI engineering, bukan sebagai daftar sintaks lepas.

### Prinsip Desain

- **Satu Project, Tumbuh Bersama**: membangun **Pustaka AI** (asisten perpustakaan cerdas) dari CLI sederhana → katalog tersimpan → kode modular → klasifikasi genre → chatbot RAG dan agent → layanan API yang siap produksi.
- **Python Dulu, AI Kemudian**: Level 1–3 murni Python tanpa library AI, supaya model dan LLM tidak terasa seperti sihir.
- **Data Sebelum Model**: pembersihan dan analisis data (NumPy, Pandas) diajarkan sebelum machine learning.
- **Evaluasi di Setiap Tahap**: setiap level punya cara mengukur hasil, baik lewat test, metrik, maupun evaluasi LLM.
- **Benang Merah Eksplisit**: setiap langkah terhubung ke langkah sebelum dan sesudahnya.
- **Produksi Bukan Akhir Terpisah**: kebiasaan test, linting, dan logging ditanamkan sejak awal, lalu dibawa ke deployment di Level 7.

### Prasyarat Sebelum Memulai

Sebelum roadmap ini, pastikan sudah memahami:
├── Penggunaan terminal dasar (pindah folder, membuat folder, menjalankan perintah)
├── Logika dasar: urutan, percabangan, dan perulangan (level pseudocode)
├── Matematika SMA: aljabar dasar, persentase, rata-rata
└── Git dasar (init, add, commit); kebiasaan commit dibangun dari Level 1

---

## 📋 Gambaran Besar — Apa yang Akan Dibangun

Level 1: "Fondasi Python" — sintaks, kontrol alur, fungsi → CLI pencatat buku sederhana
↓ (enhance)
Level 2: "Struktur Data & Persistensi" — koleksi, teks, file, error → katalog tersimpan di JSON
↓ (enhance)
Level 3: "Python Idiomatik & OOP" — class, decorator, generator, comprehension → modul Book & Library yang rapi
↓ (enhance)
Level 4: "Data Engineering untuk AI" — API, NumPy, Pandas, async, testing → pipeline data buku yang teruji
↓ (enhance)
Level 5: "Machine Learning Dasar" — scikit-learn, evaluasi, PyTorch pengantar → prediksi genre buku
↓ (enhance)
Level 6: "LLM Engineering" — API LLM, prompt, embedding, RAG, agent → "Tanya Pustaka" dan agent peminjaman
↓ (enhance)
Level 7: "Serving & Produksi" — FastAPI, Docker, CI/CD, evaluasi, observabilitas, keamanan → Pustaka AI siap dipakai

> **Catatan**: semua link `[[...]]` pada roadmap ini berstatus **belum dibuat**. Buat file materinya dengan **Format Penjelasan Materi.md** sesuai urutan nomor.

---

## 🟢 LEVEL 1: FONDASI PYTHON (Minggu 1-3)

> **Tema**: _Menulis dan menjalankan program Python yang menerima input, mengambil keputusan, dan mengulang proses._
> **Benang Merah**: Awal roadmap → Level 1 → Level 2 (fungsi dan menu di sini menjadi wadah data katalog di Level 2)
> **Output**: CLI `pustaka.py` yang bisa menambah, melihat, dan mencari buku dari terminal (data masih di memori).

---

### A. Menyiapkan Mesin dan Sintaks Pertama

> 💡 **Mengapa dimulai di sini?** Sebelum belajar logika, kamu perlu tahu di mana kode dijalankan dan bagaimana menjaga proyek tetap terisolasi. Proyek AI hampir selalu punya banyak dependensi, jadi kebiasaan ini wajib sejak hari pertama.

1. [[1. Python Pertama — Interpreter, REPL, dan Script]]
   - Python adalah bahasa interpreter: kode dijalankan baris demi baris. Coba REPL dan file `.py`.
   - Sintaks dasar: `print("Halo, Pustaka AI")` dan komentar dengan `#`.
   - _Langkah konkret_: buat `pustaka.py` dan jalankan dengan `python pustaka.py`.

2. [[2. Virtual Environment & pip — Mengisolasi Setiap Proyek]]
   - `python -m venv .venv`, aktivasi, lalu `pip install`.
   - Versi library yang berbeda bisa merusak proyek, sehingga dependensi dicatat di `requirements.txt`.
   - _Langkah konkret_: buat venv untuk Pustaka AI dan jalankan `pip freeze > requirements.txt`.

---

### B. Variabel, Tipe Data, dan Operator

> 💡 **Mengapa?** Setiap program berputar pada data yang disimpan dalam variabel. Python menentukan tipe dari nilai (dynamic typing), dan pemahaman ini membantu saat membaca error di proyek ML maupun LLM.

Benang Merah Bagian B: Python Pertama → Variabel & Tipe → Operator untuk mengolah data buku.

3. [[3. Variabel — Wadah Data dengan Nama]]
   - Assignment, penamaan `snake_case`, dan konstanta (konvensi huruf besar seperti `MAX_BUKU = 100`).
   - _Langkah konkret_: simpan judul, penulis, dan tahun terbit sebuah buku ke variabel.

4. [[4. Tipe Data — Jenis Nilai di Python]]
   - `int`, `float`, `str`, `bool`, dan `None`. Tipe ditentukan saat runtime (dynamic typing).
   - Type hint pertama: `tahun: int = 2020`. Hint ini tidak dipaksa saat runtime, tetapi berguna untuk membaca kode.
   - _Langkah konkret_: cetak `type()` dari lima nilai berbeda.

5. [[5. Operator — Aritmetika, Logika, dan Perbandingan]]
   - `+ - * / // % **`, `and`, `or`, `not`, `== != < >`, `in`, dan perbedaan `is` dengan `==`.
   - _Langkah konkret_: hitung rata-rata rating buku dari tiga nilai.

---

### C. Keputusan dan Pengulangan

> 💡 **Mengapa?** Program CLI butuh menu, validasi, dan perulangan sampai pengguna memilih keluar. Di sinilah indentasi, fitur khas Python, pertama kali dipakai.

Benang Merah Bagian C: Operator → Condition & Looping → Input/Output untuk menu interaktif.

6. [[6. Condition — Mengambil Keputusan dengan if, elif, dan match]]
   - Indentasi sebagai blok (Python memakai indentasi, bukan kurung kurawal).
   - Nilai truthy/falsy: `""`, `0`, `[]`, dan `None` dianggap `False`. `match-case` tersedia sejak Python 3.10.
   - _Langkah konkret_: buat menu "Tambah / Lihat / Keluar" dengan `match`.

7. [[7. Looping — Pengulangan dengan for, while, dan Kontrol Loop]]
   - `for x in iterable`, `range()`, `while`, `break`, `continue`, dan `else` pada loop.
   - _Langkah konkret_: jalankan menu berulang sampai pengguna memilih keluar.

8. [[8. Input/Output — Berinteraksi lewat Terminal]]
   - `input()` selalu mengembalikan `str`. Gunakan `print()` dan f-string seperti `f"{harga:.2f}"`.
   - _Langkah konkret_: lengkapi menu CLI dengan input dan output yang rapi.

---

### D. Fungsi dan Membaca Error Pertama

> 💡 **Mengapa?** Program di atas 50 baris perlu dipecah. Fungsi adalah unit pertama modularitas. Membaca traceback adalah keterampilan debugging yang dipakai di setiap level.

Benang Merah Bagian D: Menu & loop → Fungsi (`tambah_buku()`, `cari_buku()`) → Traceback sebagai peta kesalahan.

9. [[9. Function — Membungkus Logika agar Bisa Dipakai Ulang]]
   - `def`, parameter posisional dan keyword, default value, `return`, dan type hint `-> str`.
   - _Langkah konkret_: pisahkan menu menjadi fungsi `tampilkan_menu()`, `tambah_buku()`, dan `cari_buku()`.

10. [[10. Debugging Dasar — Membaca Traceback dan Print Debugging]]
    - Baca traceback dari bawah ke atas. Kenali `NameError`, `TypeError`, `IndexError`, dan `KeyError`.
    - Gunakan `print` untuk debugging sementara.
    - _Langkah konkret_: sengaja buat lima error, lalu catat pesan dan penyebabnya di `CATATAN_ERROR.md`.

---

### 🏁 Checkpoint Level 1

✅ Checklist sebelum lanjut ke Level 2:

PEMAHAMAN:
├── Bisa menjelaskan perbedaan tipe data dan dynamic typing
├── Bisa menjelaskan mengapa Python memakai indentasi sebagai blok
└── Bisa membaca traceback sederhana tanpa panik

PROYEK:
├── `pustaka.py` dengan menu CLI: tambah, lihat, cari, keluar
├── Logika utama dibagi minimal ke 3 fungsi
└── Data masih di memori (belum disimpan)

KEBIASAAN (HABIT):
├── Selalu bekerja di dalam venv
└── Perbarui `requirements.txt` setiap kali install library

Commit: `feat: cli pustaka dasar dengan menu dan fungsi`

---

## 🟢 LEVEL 2: STRUKTUR DATA & PERSISTENSI (Minggu 4-6)

> **Tema**: _Menyimpan dan mengolah banyak data secara terstruktur, serta memastikan data tidak hilang dan program tidak mudah crash._
> **Benang Merah**: Level 1 (fungsi & menu) → Level 2 (koleksi, teks, file, error) → Level 3 (class untuk merapikan struktur data)
> **Output**: Katalog buku tersimpan di `data/buku.json`, input dibersihkan, kode dipecah ke modul, dan error file ditangani.

---

### A. Koleksi Data

> 💡 **Mengapa?** Katalog berisi banyak item. List dan dict menjadi tulang punggung hampir semua pipeline AI, misalnya JSON dari API, batch data, atau daftar dokumen untuk RAG.

Benang Merah Bagian A: Fungsi & menu (L1) → list dan dict menyimpan katalog → stack dan queue untuk kasus khusus.

11. [[11. List & Tuple — Array Indexed dan Operasi Dasarnya]]
    - Indexing, index negatif, slicing `[1:3]`, method `append`, `remove`, dan `sort`. Tuple bersifat immutable.
    - List of lists sebagai matriks sederhana (persiapan untuk NumPy).
    - _Langkah konkret_: simpan katalog dalam list lalu tampilkan buku ke-2 dengan indexing.

12. [[12. Dictionary & Set — Data Berpasangan dan Koleksi Unik]]
    - `dict` sebagai hash map: `get`, `items()`, `setdefault`. `set` menolak duplikat dan mendukung union serta intersection.
    - _Langkah konkret_: ubah katalog menjadi dict dengan ISBN sebagai key, dan simpan kategori unik dalam set.

13. [[13. Stack & Queue — Struktur Data di Luar Array]]
    - Stack (LIFO) untuk riwayat undo. Queue (FIFO) untuk antrean peminjaman dengan `collections.deque`.
    - Mengapa `deque`: `pop(0)` pada list lambat karena harus menggeser elemen.
    - _Langkah konkret_: buat fitur undo tambah buku dengan stack dan antrean peminjaman dengan `deque`.

---

### B. Teks dan Konversi Tipe

> 💡 **Mengapa?** Data dunia nyata datang sebagai teks kotor: spasi berlebih, angka berupa string, dan format tanggal yang tidak konsisten. Membersihkan data adalah kebiasaan utama AI engineer.

Benang Merah Bagian B: Struktur data (A) → manipulasi teks membersihkan input pengguna → konversi tipe memastikan data valid sebelum disimpan.

14. [[14. String Manipulation — Slicing, Split, Join, dan Format]]
    - String bersifat immutable. Slicing `s[::-1]`, `strip`, `split`, `join`, `replace`, `lower`, `startswith`, serta f-string dan `format`.
    - _Langkah konkret_: normalisasi judul buku (strip dan title case) saat input diterima.

15. [[15. Type Casting — Konversi Tipe Eksplisit dan Implisit]]
    - `int("12")`, `float()`, `str()`, `bool()`. Konversi gagal memicu `ValueError`. Konversi implisit terjadi pada `1 + 2.0`.
    - _Langkah konkret_: parse tahun terbit dari input string dengan validasi.

---

### C. Modularitas, Persistensi, dan Error

> 💡 **Mengapa?** Data yang hilang saat program ditutup tidak berguna untuk sistem nyata. Di bagian ini katalog disimpan ke file dan kode dipecah menjadi modul.

Benang Merah Bagian C: Type casting → modularitas (memecah kode) → file handling (menyimpan data) → error handling (menangani file rusak).

16. [[16. Modularitas — Import, Package, dan Struktur Proyek]]
    - `import`, `from x import y`, `if __name__ == "__main__":`, dan package dengan `__init__.py`.
    - _Langkah konkret_: pecah `pustaka.py` menjadi minimal tiga modul: `models.py`, `storage.py`, dan `cli.py`.

17. [[17. File Handling — Membaca dan Menulis CSV & JSON]]
    - `open()` dengan `encoding="utf-8"`, modul `json` dan `csv`, serta `pathlib`. Pola `with` diperdalam di Level 3.
    - _Langkah konkret_: simpan dan muat katalog dari `data/buku.json`.

18. [[18. Error Handling — try, except, dan finally]]
    - Tangkap exception spesifik seperti `FileNotFoundError` dan `json.JSONDecodeError`. Hindari `except:` kosong. Gunakan `raise` untuk meneruskan error.
    - _Langkah konkret_: aplikasi tidak crash ketika file JSON rusak dan menampilkan pesan yang ramah.

---

### 🏁 Checkpoint Level 2

✅ Checklist sebelum lanjut ke Level 3:

PEMAHAMAN:
├── Bisa menjelaskan perbedaan list, dict, dan set beserta kapan memakai masing-masing
├── Bisa menjelaskan kapan `deque` lebih cocok daripada list
└── Bisa menjelaskan mengapa exception harus ditangkap secara spesifik

PROYEK:
├── Katalog tersimpan dan termuat dari `data/buku.json`
├── Input pengguna dibersihkan sebelum disimpan
├── Kode dipecah menjadi modul yang jelas
└── Error file ditangani tanpa membuat program berhenti mendadak

KEBIASAAN (HABIT):
├── Tulis `assert` sederhana untuk fungsi normalisasi teks
└── Commit setiap fitur selesai, bukan menumpuk perubahan besar

Commit: `feat: simpan katalog ke json dengan error handling`

---

## 🔵 LEVEL 3: PYTHON IDIOMATIK & OOP (Minggu 7-9)

> **Tema**: _Menulis kode Python yang ringkas, idiomatik, dan berorientasi objek, sehingga sistem mudah dikembangkan._
> **Benang Merah**: Level 2 (modul dan struktur data) → Level 3 (class dan idiom Python) → Level 4 (data eksternal dan library data)
> **Output**: Modul `Book` dan `Library` berbasis class, dengan decorator logging, generator paginasi, dan type hints yang lolos `mypy`.

---

### A. Scope, Rekursi, dan Perilaku Data

> 💡 **Mengapa dimulai di sini?** Sebelum masuk OOP, kamu harus memahami di mana variabel hidup dan kapan data ikut berubah. Bug tersembunyi di AI engineering sering berasal dari variabel global atau data yang dibagi tanpa disadari.

Benang Merah Bagian A: Fungsi (L1) → scope dan closure → rekursi → reference vs value (kunci memahami mutasi data).

19. [[19. Scope & Lifetime — LEGB, global, nonlocal, dan Closure]]
    - Aturan LEGB (Local, Enclosing, Global, Built-in). Kata kunci `global` dan `nonlocal`. Closure menangkap variabel dari fungsi luar.
    - _Langkah konkret_: buat fungsi pembuat penghitung peminjaman dengan closure.

20. [[20. Recursion — Fungsi yang Memanggil Dirinya Sendiri]]
    - Base case, recursive case, tracing call stack, dan `RecursionError`. Kapan memakai rekursi dan kapan loop.
    - _Langkah konkret_: hitung total buku dalam struktur kategori bersarang (nested dict) secara rekursif.

21. [[21. Reference vs Value — Mutable, Immutable, dan Copy]]
    - Variabel adalah referensi ke objek. List dan dict bersifat mutable. Gunakan `copy()` atau `deepcopy()`. Jebakan default argument mutable.
    - _Langkah konkret_: buktikan bug "list yang ikut berubah", lalu perbaiki dengan copy.

---

### B. Object-Oriented Programming

> 💡 **Mengapa?** Buku, anggota, dan peminjaman adalah entitas dengan aturannya sendiri. Class memisahkan data dan perilaku sehingga sistem lebih mudah diubah dan diuji.

Benang Merah Bagian B: Reference (A) → class sebagai wadah state dan perilaku → dataclass dan type hints sebagai kontrak data.

22. [[22. OOP — Class, Inheritance, Encapsulation, Polymorphism, dan Abstraksi]]
    - `class`, `__init__`, `self`, method, `super()`, konvensi `_protected` dan `__private`, polymorphism, serta abstraksi dengan `abc.ABC` dan `@abstractmethod`.
    - Duck typing: objek cukup memiliki method yang dibutuhkan, tanpa harus mewarisi class tertentu.
    - _Langkah konkret_: buat class abstrak `Item` dengan turunan `Buku` dan `Majalah`.

23. [[23. Type Hints & Dataclass — Kontrak Data yang Jelas]]
    - `list[str]`, `Optional`, `Protocol`, `TypedDict`, dan `@dataclass`. Type hint diperiksa oleh alat seperti `mypy`, bukan oleh interpreter.
    - _Langkah konkret_: ubah model `Buku` menjadi dataclass, lalu jalankan `mypy` tanpa error.

---

### C. Fitur Khas Python

> 💡 **Mengapa?** Inilah pembeda antara kode Python yang "bisa jalan" dan kode Python yang idiomatik. Hampir semua library AI (PyTorch, Pandas, LangChain) memakai pola ini: comprehension, decorator, generator, context manager, dan `*args`/`**kwargs`.

Benang Merah Bagian C: Class dan dataclass (B) → idiom Python → functional programming untuk memproses koleksi.

24. [[24. Comprehension — List, Dict, dan Set yang Ringkas]]
    - `[x * 2 for x in data if x > 0]`, `{k: v for ...}`, dan `{x for ...}`. Hindari comprehension yang terlalu panjang.
    - _Langkah konkret_: ubah tiga loop katalog menjadi comprehension yang tetap mudah dibaca.

25. [[25. Decorator — Menambah Perilaku tanpa Mengubah Fungsi]]
    - Fungsi sebagai objek, closure, sintaks `@decorator`, dan `functools.wraps`. Contoh: `@functools.lru_cache`.
    - _Langkah konkret_: buat decorator `@catat_aktivitas` yang mencetak nama fungsi dan durasi eksekusinya.

26. [[26. Generator — Iterasi Malas dengan yield]]
    - `yield`, generator expression, dan penghematan memori. Pola ini dipakai untuk memproses dataset besar dan streaming token LLM.
    - _Langkah konkret_: buat generator paginasi katalog dengan 10 buku per halaman.

27. [[27. Context Manager — Mengelola Sumber Daya dengan with]]
    - `with open(...)`, method `__enter__` dan `__exit__`, serta `contextlib.contextmanager`. Menjamin pembersihan sumber daya seperti file, koneksi, atau lock.
    - _Langkah konkret_: buat context manager `waktu_proses()` yang mengukur durasi sebuah blok kode.

28. [[28. *args & **kwargs — Fungsi yang Fleksibel]]
    - Unpacking dengan `*` dan `**`, keyword-only (`*`), positional-only (`/`), dan meneruskan argumen ke fungsi lain.
    - _Langkah konkret_: buat fungsi `cari_buku(*kata, **filter)`.

29. [[29. Functional Programming — map, filter, reduce, dan Pure Function]]
    - `lambda`, `map`, `filter`, `functools.reduce`, pure function vs side effect, dan `sorted(key=...)`.
    - _Langkah konkret_: hitung rata-rata tahun terbit dengan `filter` dan `reduce`, lalu bandingkan dengan comprehension.

---

### 🏁 Checkpoint Level 3

✅ Checklist sebelum lanjut ke Level 4:

PEMAHAMAN:
├── Bisa menjelaskan aturan LEGB dan cara kerja closure
├── Bisa membedakan mutable dan immutable serta dampaknya pada fungsi
├── Bisa menjelaskan kapan memakai class dan kapan cukup memakai fungsi
└── Bisa menjelaskan cara kerja decorator dan generator

PROYEK:
├── Class `Book` dan `Library` berjalan dengan benar
├── Decorator logging diterapkan pada operasi utama
├── Generator paginasi dipakai di tampilan katalog
└── `mypy` lolos tanpa error

KEBIASAAN (HABIT):
├── Jalankan `mypy` dan `ruff` (linter) sebelum commit
└── Tulis docstring singkat untuk setiap class

Commit: `refactor: model buku berbasis class dengan decorator dan generator`

---

## 🔵 LEVEL 4: DATA ENGINEERING UNTUK AI (Minggu 10-13)

> **Tema**: _Mengambil, membersihkan, dan menguji data dari dunia nyata sebelum data itu masuk ke model AI._
> **Benang Merah**: Level 3 (class dan idiom) → Level 4 (API, NumPy, Pandas, testing) → Level 5 (data bersih untuk machine learning)
> **Output**: Pipeline yang mengambil data buku dari Open Library API, membersihkannya dengan Pandas, menyimpannya ke CSV, dan memiliki test pytest yang lolos.

---

### A. Konkurensi dan Akses Data Eksternal

> 💡 **Mengapa?** AI modern bergantung pada API, baik LLM, layanan data, maupun model eksternal. Menunggu respons satu per satu membuang waktu. Memahami async dan GIL menentukan kapan kode perlu concurrency dan jenis concurrency apa yang tepat.

Benang Merah Bagian A: Generator dan iterasi (L3) → HTTP request (operasi I/O) → asyncio → GIL (operasi CPU).

30. [[30. Asynchronous Programming — async, await, dan asyncio]]
    - Event loop, coroutine (`async def`), `await`, dan `asyncio.gather`. Cocok untuk pekerjaan yang banyak menunggu I/O.
    - Jika kamu sudah pernah memakai async/await di JavaScript, konsepnya serupa.
    - _Langkah konkret_: ambil data 10 buku secara paralel dengan `asyncio.gather` dan bandingkan waktunya dengan versi sinkron.

31. [[31. GIL & Concurrency — Kapan Memakai Thread, Process, atau Async]]
    - GIL membuat hanya satu thread yang menjalankan bytecode Python dalam satu waktu. Untuk I/O-bound gunakan thread atau async. Untuk CPU-bound gunakan `multiprocessing`.
    - _Langkah konkret_: ukur fungsi CPU-bound dengan `threading` dan dengan `multiprocessing.Pool`.

32. [[32. HTTP & API — Mengambil dan Mengirim Data JSON]]
    - `httpx` atau `requests`, status code, headers, timeout, dan retry. Gunakan `response.json()`.
    - _Langkah konkret_: script yang mengambil 50 buku dari Open Library Search API dan menyimpan JSON mentahnya.

---

### B. Numerik dan Data Tabular

> 💡 **Mengapa?** Model AI bekerja pada array angka, bukan list Python biasa. NumPy memberi kecepatan, sedangkan Pandas memberi tabel untuk membersihkan data kotor. Sebagian besar pekerjaan AI engineer ada di tahap ini.

Benang Merah Bagian B: Data JSON mentah (A) → NumPy array → Pandas DataFrame untuk pembersihan → dataset siap dipakai model.

33. [[33. NumPy — Array Vektor untuk Komputasi Cepat]]
    - `np.array`, `shape`, `dtype`, broadcasting, vectorization, dan indexing boolean.
    - Embedding nantinya adalah vektor yang juga direpresentasikan sebagai array NumPy.
    - _Langkah konkret_: hitung rata-rata panjang judul dengan NumPy, lalu bandingkan kecepatannya dengan loop biasa.

34. [[34. Pandas — DataFrame untuk Membersihkan Data Dunia Nyata]]
    - `read_json`, `read_csv`, `dropna`, `fillna`, `astype`, `groupby`, dan `value_counts`. Penanganan missing values dan duplikat.
    - _Langkah konkret_: bersihkan dataset buku dengan menghapus duplikat ISBN, mengisi nilai kosong, dan menyimpan `buku_bersih.csv`.

---

### C. Kualitas Kode: Testing dan Logging

> 💡 **Mengapa?** Pipeline data yang tidak diuji bisa menghasilkan data salah tanpa ada error yang terlihat. Testing dan logging membuat sistem bisa dipercaya dan mudah diperbaiki.

Benang Merah Bagian C: Pipeline (A dan B) → unit test memastikan fungsi bekerja → logging dan debugger membantu menemukan masalah saat pipeline gagal.

35. [[35. Testing — Unit Test dengan pytest]]
    - `assert`, fixture, `parametrize`, dan mock untuk API (`unittest.mock` atau `pytest-mock`). Struktur folder `tests/`.
    - _Langkah konkret_: tulis lima test untuk fungsi normalisasi dan parsing tahun. Test pemanggilan API menggunakan mock.

36. [[36. Logging & Debugger — Mencatat dan Menelusuri Masalah]]
    - Modul `logging` dengan level DEBUG hingga CRITICAL. Pengganti `print` untuk kode produksi. `breakpoint()`, `pdb`, dan debugger di VS Code.
    - _Langkah konkret_: ganti seluruh `print` di pipeline dengan logger, lalu telusuri satu bug menggunakan breakpoint.

---

### 🏁 Checkpoint Level 4

✅ Checklist sebelum lanjut ke Level 5:

PEMAHAMAN:
├── Bisa menjelaskan perbedaan I/O-bound dan CPU-bound
├── Bisa memilih antara async, thread, dan multiprocessing untuk sebuah kasus
├── Bisa menjelaskan manfaat vectorization NumPy
└── Bisa menjelaskan mengapa test pemanggilan API memakai mock

PROYEK:
├── Fungsi `fetch_buku` bersifat async
├── Fungsi `bersihkan_data` berbasis Pandas
├── Output `buku_bersih.csv` tersedia
└── Minimal 8 test pytest lolos dan logging sudah dipakai

KEBIASAAN (HABIT):
├── Pastikan `requirements.txt` selalu sesuai dengan venv
└── Jangan pernah menyimpan API key di dalam kode

Commit: `feat: pipeline data buku dari api dengan pandas dan pytest`

---

## 🟡 LEVEL 5: MACHINE LEARNING DASAR (Minggu 14-17)

> **Tema**: _Memahami alur machine learning end-to-end: data, fitur, model, dan evaluasi, menggunakan library scikit-learn._
> **Benang Merah**: Level 4 (data bersih) → Level 5 (model dan evaluasi) → Level 6 (LLM dan embedding sebagai pendekatan modern)
> **Output**: Model klasifikasi genre buku dari judul dan sinopsis, dengan evaluasi terhadap baseline yang didokumentasikan dalam notebook dan script.

---

### A. Eksplorasi dan Persiapan Data

> 💡 **Mengapa?** Model yang hebat pun tetap salah jika dilatih dengan data yang keliru. Eksplorasi data (EDA) mencegah kamu melatih model di atas asumsi yang salah.

Benang Merah Bagian A: Pandas bersih (L4) → Jupyter untuk eksplorasi → pembagian data untuk melatih dan menguji model.

37. [[37. Jupyter Notebook & EDA — Eksplorasi Data Interaktif]]
    - Sel kode, `df.info()`, `df.describe()`, dan visualisasi distribusi dengan matplotlib atau seaborn.
    - Notebook dipakai untuk eksplorasi, sedangkan kode produksi tetap ditulis sebagai script atau modul.
    - _Langkah konkret_: buat `eksplorasi_buku.ipynb` yang berisi lima insight tentang distribusi genre.

38. [[38. Konsep ML — Supervised Learning, Train/Test Split, dan Overfitting]]
    - Supervised vs unsupervised, fitur dan label, bias-variance, dan overfitting. `train_test_split` dengan `stratify`.
    - _Langkah konkret_: pisahkan data 80/20 dan tunjukkan perbedaan skor antara data latih dan data uji.

---

### B. Model dan Evaluasi

> 💡 **Mengapa?** Inti AI engineering bukan sekadar memanggil `model.fit()`. Kamu harus memahami arti sebuah skor dan kapan model tidak layak dipakai.

Benang Merah Bagian B: Fitur dan split (A) → pipeline scikit-learn → metrik dan cross-validation → pengecekan overfitting.

39. [[39. Scikit-learn — Pipeline untuk Preprocessing dan Model]]
    - `TfidfVectorizer` untuk teks, `LogisticRegression`, `Pipeline`, dan method `fit`, `predict`, serta `transform`. Simpan model dengan `joblib`.
    - _Langkah konkret_: latih klasifikasi genre dari sinopsis, lalu simpan sebagai `model_genre.joblib`.

40. [[40. Evaluasi Model — Accuracy, Precision, Recall, F1, dan Cross-Validation]]
    - Confusion matrix, trade-off precision dan recall, `cross_val_score`, dan pentingnya baseline.
    - _Langkah konkret_: bandingkan model dengan baseline "selalu tebak genre terbanyak", lalu laporkan skor F1.

---

### C. Deep Learning Pengantar

> 💡 **Mengapa?** Kamu tidak perlu menulis backpropagation dari nol. Namun, memahami tensor, autograd, dan training loop membantu saat membaca dokumentasi model dan men-debug fine-tuning.

Benang Merah Bagian C: Model scikit-learn (B) → tensor dan training loop PyTorch → konsep dasar neural network sebagai fondasi LLM (L6).

41. [[41. PyTorch — Tensor, Autograd, dan Training Loop]]
    - `torch.tensor`, `requires_grad`, `backward()`, `optimizer.step()`, `nn.Module`, dan perpindahan antara CPU dan GPU.
    - _Langkah konkret_: latih jaringan saraf kecil dengan dua layer sampai nilai loss turun.

---

### 🏁 Checkpoint Level 5

✅ Checklist sebelum lanjut ke Level 6:

PEMAHAMAN:
├── Bisa menjelaskan overfitting dan cara mendeteksinya
├── Bisa menjelaskan mengapa accuracy saja tidak cukup
├── Bisa menjelaskan fungsi `Pipeline` pada scikit-learn
└── Bisa menjelaskan tensor dan backpropagation secara intuitif

PROYEK:
├── Notebook eksplorasi data tersedia
├── Model genre tersimpan dan dapat dimuat ulang
├── Laporan metrik dibandingkan dengan baseline
└── Script training PyTorch sederhana berjalan

KEBIASAAN (HABIT):
├── Gunakan `random_state` agar hasil dapat direproduksi
└── Catat setiap eksperimen (parameter dan skor) dalam tabel sederhana

Commit: `feat: klasifikasi genre buku dengan scikit-learn dan evaluasi`

---

## 🟠 LEVEL 6: LLM ENGINEERING (Minggu 18-23)

> **Tema**: _Membangun aplikasi berbasis LLM yang andal: prompt terstruktur, retrieval yang relevan, dan agent yang dapat memakai tool._
> **Benang Merah**: Level 5 (evaluasi dan pemikiran berbasis data) → Level 6 (LLM, RAG, agent) → Level 7 (layanan API dan produksi)
> **Output**: "Tanya Pustaka", yaitu chatbot RAG yang menjawab berdasarkan sinopsis buku dan menyebutkan sumbernya, serta agent yang dapat mencari buku dan mengecek stok lewat tool.

---

### A. Memanggil LLM dengan Benar

> 💡 **Mengapa?** LLM adalah fungsi probabilistik yang menghasilkan teks. Agar bisa dipakai dalam aplikasi, kamu perlu mengelola kunci API, menyusun prompt yang jelas, dan memvalidasi output agar bisa diproses program.

Benang Merah Bagian A: HTTP dan API (L4) → pemanggilan LLM → prompt engineering → output terstruktur dengan Pydantic.

42. [[42. Pemanggilan LLM API — Kunci, Environment, dan Streaming]]
    - Simpan API key di `.env` dengan `python-dotenv`, lalu tambahkan `.env` ke `.gitignore`. Parameter `temperature` dan `max_tokens`. Streaming memakai generator (L3).
    - _Langkah konkret_: panggil LLM untuk meringkas satu sinopsis buku dan tampilkan hasilnya secara streaming.

43. [[43. Prompt Engineering — System Prompt, Few-Shot, dan Template]]
    - System message dan user message, instruksi yang jelas, few-shot examples, dan prompt template. Simpan prompt sebagai versi agar perubahan bisa dilacak.
    - _Langkah konkret_: buat prompt ekstraksi genre, lalu bandingkan hasil dari dua versi prompt.

44. [[44. Structured Output — Validasi JSON dengan Pydantic]]
    - `BaseModel` dari Pydantic memvalidasi tipe data saat runtime, berbeda dengan type hint biasa. Retry jika output tidak valid.
    - _Langkah konkret_: minta LLM mengembalikan `{judul, genre, rating_estimasi}`, lalu validasi hasilnya dengan Pydantic.

---

### B. Retrieval-Augmented Generation (RAG)

> 💡 **Mengapa?** LLM tidak mengetahui katalog perpustakaanmu. RAG memberi LLM konteks yang relevan tanpa perlu melatih ulang model.

Benang Merah Bagian B: Structured output (A) → embedding mengubah teks menjadi vektor → vector store mencari hasil yang mirip → RAG menggabungkan konteks ke dalam prompt.

45. [[45. Embeddings & Vector Database — Pencarian Berdasarkan Makna]]
    - Embedding sebagai vektor NumPy, cosine similarity, dan vector database seperti ChromaDB atau FAISS untuk pencarian cepat.
    - _Langkah konkret_: buat embedding untuk 100 sinopsis buku, lalu cari tiga buku yang paling mirip dengan sebuah query.

46. [[46. RAG Pipeline — Chunking, Retrieval, dan Generasi]]
    - Chunking teks (ukuran dan overlap), retrieval top-k, penyusunan prompt dengan konteks, instruksi "jawab hanya dari konteks", dan menampilkan sumber.
    - _Langkah konkret_: bangun chatbot "Tanya Pustaka" yang menjawab pertanyaan tentang isi katalog dan menyebutkan judul sumbernya.
    - Framework seperti LangChain atau LlamaIndex baru dipakai setelah kamu memahami versi manual ini.

---

### C. Agent dan Tool Calling

> 💡 **Mengapa?** Agent memungkinkan LLM melakukan tindakan, seperti mencari buku, mengecek stok, atau mencatat peminjaman. Ini juga bagian paling rawan secara keamanan, sehingga batas dan validasi tindakan harus jelas sejak awal.

Benang Merah Bagian C: RAG (B) → LLM memilih tool → fungsi Python dijalankan → hasil dikembalikan ke LLM → layanan API (L7).

47. [[47. Tool Calling & Agent Loop — LLM yang Dapat Bertindak]]
    - Tool didefinisikan sebagai fungsi Python beserta schema-nya. Loop: LLM meminta tool, kode menjalankannya, hasil dikirim kembali, lalu LLM memberi jawaban akhir. Batasi jumlah iterasi dan validasi argumen.
    - _Langkah konkret_: tambahkan tool `cari_buku(judul)` dan `cek_stok(isbn)`, lalu uji agent dengan pertanyaan "Apakah ada buku Laskar Pelangi?".

---

### 🏁 Checkpoint Level 6

✅ Checklist sebelum lanjut ke Level 7:

PEMAHAMAN:
├── Bisa menjelaskan mengapa RAG membantu mengurangi jawaban yang mengarang
├── Bisa menjelaskan alur embedding, pencarian vektor, dan generasi
├── Bisa menjelaskan alur kerja tool calling dan agent loop
└── Bisa menjelaskan mengapa API key tidak boleh masuk ke repository

PROYEK:
├── Chatbot "Tanya Pustaka" menjawab dengan menyebut sumber
├── Output LLM tervalidasi dengan Pydantic
├── Agent memiliki minimal dua tool yang berfungsi
└── Batas iterasi agent diterapkan

KEBIASAAN (HABIT):
├── Simpan setiap versi prompt beserta hasilnya
└── Gunakan `.env` dan pastikan `.gitignore` sudah benar

Commit: `feat: rag chatbot dan agent tool calling untuk katalog buku`

---

## 🔴 LEVEL 7: SERVING & PRODUKSI (Minggu 24-28)

> **Tema**: _Mengubah prototipe menjadi layanan yang dapat diakses, diuji, dipantau, dan dijalankan di mana saja._
> **Benang Merah**: Level 6 (RAG dan agent) → Level 7 (API, container, CI/CD, evaluasi, observabilitas, keamanan) → Pustaka AI siap dipakai
> **Output**: API Pustaka AI dengan endpoint `/tanya` dan `/buku`, berjalan di Docker, memiliki CI yang hijau, hasil evaluasi tercatat, serta logging dan monitoring dasar.

---

### A. Web API dengan FastAPI

> 💡 **Mengapa?** Model dan agent tidak berguna jika hanya bisa dijalankan di notebook. FastAPI menyediakan API yang cepat, validasi otomatis, dan dokumentasi interaktif.

Benang Merah Bagian A: Logika RAG dan agent (L6) → endpoint FastAPI → validasi request dengan Pydantic → endpoint async.

48. [[48. FastAPI — Endpoint, Validasi, dan Dokumentasi Otomatis]]
    - `@app.get` dan `@app.post`, path dan query parameter, request body dengan Pydantic, dependency injection dengan `Depends`, serta Swagger UI di `/docs`.
    - _Langkah konkret_: buat endpoint `POST /tanya` yang memanggil RAG dan `GET /buku?q=` untuk pencarian.

49. [[49. Streaming & Async API — Respons Real-Time]]
    - `async def`, `StreamingResponse` untuk token LLM, timeout, dan penanganan error dengan `HTTPException`.
    - _Langkah konkret_: buat endpoint `/tanya/stream` yang meneruskan token dari LLM ke client.

---

### B. Kontainerisasi, Konfigurasi, dan CI

> 💡 **Mengapa?** "Di laptop saya jalan" bukan standar kerja. Docker dan CI membuat hasil yang sama di mana pun, sedangkan konfigurasi dipisahkan dari kode.

Benang Merah Bagian B: API (A) → Docker membungkus environment → konfigurasi lewat environment variable → CI menjalankan test secara otomatis.

50. [[50. Docker untuk Python — Dockerfile dan Image yang Ringkas]]
    - Base image `python:3.12-slim`, layering cache dengan `requirements.txt`, `.dockerignore`, dan `uvicorn` sebagai server.
    - _Langkah konkret_: jalankan `docker build` dan `docker run`, lalu buka `/docs` dari browser.

51. [[51. Konfigurasi, Secret, dan CI/CD — Otomatis di Setiap Commit]]
    - Konfigurasi per environment dengan environment variable dan Pydantic Settings. GitHub Actions dengan urutan install, ruff, mypy, dan pytest.
    - _Langkah konkret_: buat workflow CI yang gagal jika test gagal.

---

### C. Evaluasi, Observabilitas, dan Keamanan

> 💡 **Mengapa?** Sistem LLM bisa salah tanpa menampilkan error. Kamu perlu cara mengukur kualitas jawaban, memantau latensi dan biaya token, serta melindungi sistem dari input berbahaya.

Benang Merah Bagian C: Layanan berjalan (A dan B) → evaluasi kualitas jawaban → monitoring dan logging produksi → keamanan input dan prompt injection.

52. [[52. Evaluasi LLM & RAG — Golden Dataset dan Metrik]]
    - Golden dataset berisi pertanyaan dan jawaban acuan. Metrik seperti relevansi konteks dan faithfulness. Pemakaian LLM sebagai penilai harus dilakukan dengan hati-hati.
    - _Langkah konkret_: buat 30 pertanyaan golden dan skrip evaluasi yang menghasilkan skor setiap perubahan prompt.

53. [[53. Observabilitas — Logging, Latensi, dan Biaya Token]]
    - Logging terstruktur dalam format JSON, pencatatan latensi, jumlah token, dan error rate. Middleware FastAPI. Alat opsional seperti Langfuse atau Prometheus/Grafana.
    - _Langkah konkret_: catat latensi dan jumlah token pada setiap request ke log JSON.

54. [[54. Keamanan Aplikasi AI — Validasi Input, Prompt Injection, dan Rate Limit]]
    - Prompt injection, validasi dan sanitasi input, pembatasan tool yang boleh dipanggil agent, rate limit, serta larangan memasukkan data sensitif ke log atau prompt.
    - _Langkah konkret_: uji lima contoh prompt injection, lalu perbaiki agent agar menolak tindakan di luar izinnya.

55. [[55. Arsitektur & Kualitas Kode — Struktur Berlapis, Linting, dan Typing]]
    - Pemisahan layer (router, service, repository), arah dependensi, `ruff` untuk linting dan formatting, `mypy` yang diperketat secara bertahap, serta README yang jelas.
    - _Langkah konkret_: rapikan struktur menjadi `app/api`, `app/services`, dan `app/core`, lalu jalankan ruff dan mypy.

---

### 🏁 Checkpoint Level 7

✅ Checklist sebelum menyelesaikan roadmap:

PEMAHAMAN:
├── Bisa menjelaskan perbedaan endpoint sinkron dan streaming
├── Bisa menjelaskan fungsi Docker dan CI dalam alur deployment
├── Bisa menjelaskan cara mengukur kualitas jawaban RAG
└── Bisa menjelaskan risiko prompt injection beserta mitigasinya

PROYEK:
├── API berjalan di Docker dan dapat diakses melalui `/docs`
├── Pipeline CI berjalan dan lolos di setiap commit
├── Golden dataset dan skrip evaluasi tersedia
└── Log latensi dan token tercatat untuk setiap request

KEBIASAAN (HABIT):
├── Setiap perubahan prompt diuji ulang dengan golden dataset
└── README diperbarui setiap kali cara menjalankan proyek berubah

Commit: `feat: api pustaka ai dengan docker, ci, dan evaluasi`

---

## 🧭 Pemetaan 21 Materi Fundamental

| No | Materi | Level | Nomor di Roadmap |
|----|--------|-------|------------------|
| 1 | Variabel | 1 | 3 |
| 2 | Tipe Data | 1 | 4, 23 |
| 3 | Operator | 1 | 5 |
| 4 | Condition | 1 | 6 |
| 5 | Looping | 1 | 7, 24, 26 |
| 6 | Array | 2 | 11 |
| 7 | Function | 1 | 9, 28 |
| 8 | OOP | 3 | 22 |
| 9 | Input/Output | 1 | 8 |
| 10 | String Manipulation | 2 | 14 |
| 11 | Type Casting | 2 | 15 |
| 12 | Scope & Lifetime | 3 | 19 |
| 13 | Error Handling | 2 | 18, 27 |
| 14 | Data Structures Dasar | 2 | 12, 13 |
| 15 | Recursion | 3 | 20 |
| 16 | Reference vs Value | 3 | 21 |
| 17 | Modularitas | 2 | 16 |
| 18 | File Handling | 2 | 17 |
| 19 | Asynchronous Programming | 4 | 30, 31 |
| 20 | Functional Programming | 3 | 29 |
| 21 | Debugging | 1 dan 4 | 10, 36 |

---

## 🧩 Fitur Khas Python yang Tercakup

| Fitur | Nomor di Roadmap |
|-------|------------------|
| Indentasi sebagai blok | 6 |
| Dynamic typing dan type hints | 4, 23 |
| Slicing | 11, 14 |
| Virtualenv dan pip | 2 |
| List/dict/set comprehension | 24 |
| Decorator | 25 |
| Generator dan yield | 26 |
| Context manager (`with`) | 27 |
| `*args` dan `**kwargs` | 28 |
| Duck typing | 22 |
| GIL | 31 |
| Pydantic dan validasi runtime | 44 |
```